# nft-helper

Automação Ansible modular para configurar o firewall nativo **nftables** e aplicar uma pilha completa de **hardening** em servidores Linux já na largada — de forma leve, transparente, atômica e idempotente, com suporte nativo a **Docker Compose**, **K3s Single-Node** e **Kubernetes Multi-Node HA**.

## Arquitetura em 9 Camadas (Ordem Segura de Execução)

1. **`kernel_hardening`**: endurece a pilha de rede e o kernel em `/etc/sysctl.d/90-security-hardening.conf` (SYN cookies, RFC 1337, `rp_filter` automático `2` para WireGuard/K3s/K8s ou `1` para host puro, buffers UDP QUIC/HTTP3 de `7.5 MB` para túneis/proxies HTTP/3, bloqueio de ICMP redirects/source route, `kptr_restrict`, `dmesg_restrict`, `yama.ptrace_scope`, `unprivileged_bpf_disabled=2`, `bpf_jit_harden=2`, proteção de symlinks/hardlinks/FIFOs) e bloqueia core dumps (`/etc/security/limits.d/90-nocoredump.conf`). Preserva `accept_ra` IPv6 de provedores cloud e não conflita com `99-nft-helper-forwarding.conf`.
2. **`system_hardening`**: reduz a superfície de ataque com **0 MB de RAM**:
   - Blacklist de módulos de kernel raros/legados em `/etc/modprobe.d/90-blacklist-rare-modules.conf` (`dccp`, `sctp`, `rds`, `tipc`, `cramfs`, `freevxfs`, `jffs2`, `hfs`, `hfsplus`, `udf`, `firewire-core`, `thunderbolt` — zero conflito com `overlay`, `br_netfilter`, `veth`, `vxlan`, `nf_tables`, `nvidia` ou `amdgpu`).
   - `/dev/shm` montado com `nodev,nosuid,noexec,mode=1777` (`noexec` desativável via `system_dev_shm_noexec: false` para workloads que precisem de `exec` em memória compartilhada).
   - `/proc` montado com `hidepid=2` vinculado ao grupo de sistema `proc` (com drop-ins `SupplementaryGroups=proc` automáticos para `systemd-logind` e `polkit`, além de suporte a `system_hidepid_extra_users`).
   - `umask 027` padrão em `/etc/profile.d/90-umask.sh` e `/etc/login.defs`.
3. **`mac_security`**:
   - **Debian/Ubuntu**: instala `apparmor` e `apparmor-utils` e garante `apparmor.service` ativo quando o módulo LSM estiver habilitado no kernel.
   - **Red Hat/AlmaLinux/Rocky/Fedora**: garante SELinux `targeted` em `enforcing` (ou transição segura via `permissive` + `/.autorelabel` se a imagem VPS vier `disabled`) e registra a porta customizada do SSH em `ssh_port_t`.
   - **Arch Linux**: ignorado automaticamente.
4. **`base_firewall`**: desativa, para e mascara `UFW` e `FirewallD` automaticamente e assume o `nftables` nativo com substituição atômica apenas de `inet filter` e `inet nat` (preservando tabelas `ip`/`ip6` de Docker/K3s/K8s/Podman/Libvirt e `inet f2b-table` do Fail2ban):
   - **SSH**: porta customizável com *rate limit* dinâmico por IP (IPv4/IPv6; padrão `10/minute` burst `15` compatível com pipelines CI/CD).
   - **WebServer (`chain web_inbound`)**: HTTPS/QUIC (`web_https_port`, padrão `443` TCP/UDP) + HTTP opcional (`web_enable_http`, `web_http_port`, padrão `80` TCP) para ACME HTTP-01 e redirect. Filtra via `ct original proto-dst` tanto na `input` quanto na `forward` (`ct status dnat`) — impedindo bypass de `web_cloudflare_only` e `web_allowed_cidrs_v4/v6` em portas publicadas por Docker/K3s/K8s.
   - **Docker Compose / Podman / Libvirt**: libera `virbr*`, `docker*`, `br-*` e `podman*` na `forward`, ativa `net.ipv4.ip_forward = 1` em `/etc/sysctl.d/99-nft-helper-forwarding.conf` e ordena o boot do `nftables.service` antes de `docker.service`/`containerd.service`.
   - **K3s Single-Node & Kubernetes Multi-Node HA (`enable_k3s` / `enable_k8s`)**: carrega `overlay` + `br_netfilter` (`/etc/modules-load.d/90-kubernetes.conf`), ativa `bridge-nf-call-iptables`/`ip6tables` (`/etc/sysctl.d/99-nft-helper-k8s.conf`), libera interfaces CNI (`cni0`, `flannel*`, `cali*`, `cilium_*`, `lxc*`, `weave`, `kube-ipvs0`, `veth*`) e pod-to-pod na `forward`. Em `single-node`, todas as portas de cluster ficam fechadas para fora; em multi-node (`k8s_role: control-plane | worker`), portas de controle/kubelet/overlay só abrem para `k8s_cluster_cidrs_v4/v6`, `6443` admin para `k8s_api_allowed_cidrs_v4/v6`, e `NodePorts` (opcional) passam por `chain k8s_nodeports`.
   - **WireGuard VPN**: porta UDP customizável, regras de `forward` + `masquerade` (`inet nat`) e `net.ipv6.conf.all.forwarding = 1`.
5. **`ssh_hardening`**: instala o drop-in `/etc/ssh/sshd_config.d/00-hardening.conf` (precedência *first-match-wins* sobre `50-cloud-init.conf` e `50-redhat.conf`), aplica `Port {{ ssh_port }}` (inclusive com `ssh.socket`), autoriza a porta no SELinux (`ssh_port_t`), aplica criptografia moderna OpenSSH 8.x–10.x (preservando PQC), suporta `AllowUsers` opcional (`ssh_allow_users`, garantindo sempre inclusão do usuário conectado), valida `sshd -t` com rollback automático e mantém **dupla trava anti-lockout** (checa `~/.ssh/authorized_keys`, ajusta `PermitRootLogin`, testa nova porta antes de fechar a sessão antiga e atualiza `ansible_port` no `inventory.ini`).
6. **`fail2ban`**: instala o Fail2ban integrado ao `journald` (`backend = systemd`) e ao `nftables` (`banaction = nftables-multiport`) em sua própria tabela `inet f2b-table` (sobrevivendo aos reloads do firewall), com banimento progressivo (`bantime.increment = true`) e jail `[sshd]` acompanhando `ssh_port`.
7. **`auditd`**: auditoria enxuta do kernel em `/etc/audit/rules.d/90-nft-helper.rules` monitorando carregamento de programas **eBPF** (`BPF_PROG_LOAD`, desativável via `auditd_monitor_ebpf`), módulos de kernel (`init_module`/`finit_module`/`delete_module`), alterações de identidade/sudoers, SSH, `nftables`, `sysctl.d`, `modprobe.d`, persistência `systemd` e caminhos extras (`auditd_extra_watches`, ignorando com aviso caminhos que ainda não existem) — carregada via `augenrules --load`.
8. **`auto_updates`**: patches automáticos **apenas de segurança** sem reboot automático (`auto_updates_reboot: false` por padrão em Debian/Ubuntu e Red Hat/Fedora). Ignorado automaticamente no Arch Linux.
9. **`security_audit`**: executada por último (após `flush_handlers`):
   - Instala **Lynis** (0 MB em background) nas 3 famílias (`sudo lynis audit system`).
   - Instala e inicializa o baseline SHA-512 do **AIDE** + verificação diária em **Debian/Ubuntu** (`dailyaidecheck.timer`) e **Red Hat/Fedora** (`aide-check.timer`). Ignorado automaticamente no **Arch Linux**.

## Perfis Genéricos (`profiles/`)

Presets reutilizáveis para execução não-interativa via `-e @profiles/<perfil>.yml` (todas as variáveis de `vars_prompt` já preenchidas). Projetos consumidores também podem manter seus próprios arquivos de perfil fora deste repositório e passá-los via `-e @/caminho/do/perfil.yml`.

| Perfil | Cenário | Principais Ajustes |
| :--- | :--- | :--- |
| `profiles/docker-tunnel.yml` | Docker Compose + túnel outbound zero-ports (ex.: Cloudflare Tunnel) | `enable_docker=true`, `enable_web=false`, `ssh_rate_limit=10/minute`, `ssh_allow_tcp_forwarding=no`, buffer `auditd` `16384` |
| `profiles/docker-web.yml` | Docker Compose + proxy reverso HTTP/HTTPS/QUIC (`80`/`443`) | `enable_docker=true`, `enable_web=true`, `web_enable_http=true`, DNAT filtrado via `web_inbound` |
| `profiles/k3s-single.yml` | K3s Single-Node (proxy/ServiceLB em `80`/`443`) | `enable_k3s=true`, `k8s_role=single`, `enable_web=true`, `web_enable_http=true`, portas de cluster 100% fechadas |
| `profiles/k8s-control-plane.yml` | Kubernetes Multi-Node HA — nó Control-Plane | `enable_k8s=true`, `k8s_role=control-plane`, `6443/2379/2380/10250/10257/10259` + overlay apenas de `k8s_cluster_cidrs_v4` |
| `profiles/k8s-worker.yml` | Kubernetes Multi-Node HA — nó Worker / Ingress | `enable_k8s=true`, `k8s_role=worker`, `10250` + overlay apenas de `k8s_cluster_cidrs_v4`, web `80/443` via DNAT seguro |

```bash
# Execução remota (via máquina de controle + inventory.ini):
ansible-playbook setup.yml -i inventory.ini -e @profiles/docker-tunnel.yml
ansible-playbook setup.yml -i inventory.ini -e @profiles/k3s-single.yml
ansible-playbook setup.yml -i inventory.ini -e @profiles/k8s-control-plane.yml -e '{"k8s_cluster_cidrs_v4":["10.10.0.0/24"]}'
ansible-playbook setup.yml -i inventory.ini -e @profiles/k8s-worker.yml -e '{"k8s_cluster_cidrs_v4":["10.10.0.0/24"]}'

# Execução local (direto no próprio servidor, sem inventário):
sudo ansible-playbook setup.yml -i 'localhost,' -c local -e target_hosts=localhost -e @profiles/k3s-single.yml
```

## Matriz de Suporte por Família

| Camada | Debian / Ubuntu | Red Hat / AlmaLinux / Rocky / Fedora | Arch Linux |
| :--- | :---: | :---: | :---: |
| `kernel_hardening` (`sysctl` + core dumps) | Sim | Sim | Sim |
| `system_hardening` (módulos, `/dev/shm`, `/proc`, `umask`) | Sim | Sim | Sim |
| `mac_security` | AppArmor | SELinux Enforcing + `seport` | Ignorado |
| `base_firewall` (`nftables` nativo) | `/etc/nftables.conf` | `/etc/sysconfig/nftables.conf` | `/etc/nftables.conf` + drop-in `systemd` |
| `ssh_hardening` (`00-hardening.conf`) | Sim (`ssh.service`) | Sim (`sshd.service`) | Sim (`sshd.service`) |
| `fail2ban` (`systemd` + `nftables`) | Sim (`+ python3-systemd`) | Sim (`fail2ban-server`, sem `firewalld`) | Sim (`extra/fail2ban`) |
| `auditd` (eBPF, módulos e arquivos críticos) | Sim (`auditd`) | Sim (`audit`) | Sim (`core/audit`) |
| `auto_updates` (apenas segurança) | `unattended-upgrades` | `dnf-automatic` / `dnf5-plugin-automatic` | Ignorado |
| `security_audit` (`Lynis` + `AIDE`) | Lynis + AIDE | Lynis + AIDE | Apenas Lynis |

> **Notas operacionais importantes:**
> - **Usuários de aplicação / deploy:** o `nft-helper` **não** cria nem gerencia usuários de deploy/CI/CD (responsabilidade do projeto consumidor). Após criar o usuário desejado, é possível restringir o SSH via `ssh_allow_users: ["deploy"]` (com trava anti-lockout para o usuário conectado).
> - **Execução local (`-c local`) e troca de porta SSH:** no modo local, a verificação anti-lockout da nova porta testa `127.0.0.1` e não detecta bloqueio em Cloud Firewall / Security Group externo — libere a nova porta TCP no painel do provedor antes de executar.
> - **Coexistência `nftables` × Docker / K3s / K8s:** o template substitui atomicamente apenas `inet filter` e `inet nat` (sem `flush ruleset`), preservando tabelas gerenciadas por `dockerd`/`containerd`/`k3s`/`kubelet` (`ip filter`, `ip nat`, `ip6 filter`, `ip6 nat`) e pelo `fail2ban` (`inet f2b-table`). O drop-in `/etc/systemd/system/nftables.service.d/10-container-ordering.conf` garante ordem determinística no boot.
> - **SELinux `:z` e AppArmor:** bind mounts com `:z` e containers com `read_only: true` + `tmpfs` + `cap_drop: ALL` funcionam com SELinux Enforcing e AppArmor padrão; valide permissões ao adicionar novos bind mounts sob `umask 027`.
> - **Agentes de monitoramento com `/proc` `hidepid=2`:** liste usuários não-root (ex.: `node_exporter`, `zabbix`) em `system_hidepid_extra_users` (ou execute `usermod -aG proc <usuario>`).
> - **Atualização manual do AIDE:** após instalar novos pacotes ou alterar configurações manualmente em Debian/Red Hat, atualize a baseline do AIDE (`sudo aideinit -y -f` no Debian, ou `sudo aide --update && sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz` no Red Hat).

## Pré-requisitos

1. Ansible instalado na máquina de controle (ou no próprio servidor, no modo `-c local`).
2. Instalar as collections necessárias:

```bash
ansible-galaxy collection install -r requirements.yml
```

3. Copiar o inventário de exemplo e configurar seus servidores (apenas para execução remota):

```bash
cp inventory.ini.example inventory.ini
```

## Como usar

### Execução interativa (padrão)

```bash
ansible-playbook setup.yml
```

Se algum servidor utilizar um usuário não-`root` **sem** `NOPASSWD:` configurado no `sudo`, o playbook detecta automaticamente após as perguntas iniciais e solicita a **senha `sudo` individual de cada servidor** em entrada oculta (em memória, sem Vault). `-K` (`--ask-become-pass`) continua compatível.

### Execução não-interativa com perfil ou `-e`

```bash
# Com perfil embutido ou externo
ansible-playbook setup.yml -i inventory.ini -e @profiles/k3s-single.yml
ansible-playbook setup.yml -i inventory.ini -e @/caminho/para/seu-perfil.yml

# Ou passando flags individuais
ansible-playbook setup.yml \
  -e "enable_ssh=true ssh_port=2222 enable_web=true web_cloudflare_only=true web_enable_http=false \
      enable_docker=false enable_k3s=true enable_wireguard=false wireguard_port=51820 \
      enable_kernel_hardening=true enable_system_hardening=true enable_mac_security=true enable_ssh_hardening=true \
      enable_fail2ban=true enable_auditd=true enable_auto_updates=true enable_security_audit=true"
```

### Auditoria sob demanda com Lynis e consulta ao `auditd`

```bash
# Relatório de hardening (índice 0-100)
sudo lynis audit system

# Consultar eventos de carregamento de programas eBPF ou módulos de kernel
sudo ausearch -k ebpf_prog_load
sudo ausearch -k kernel_modules
```

## Variáveis avançadas (`defaults/main.yml` de cada role)

- **`setup.yml`**: `target_hosts` (`"servers"` — use `localhost` com `-i 'localhost,' -c local`).
- **`base_firewall`**:
  - SSH: `ssh_rate_limit` (`"10/minute"`), `ssh_rate_burst` (`15`).
  - Web: `web_enable_http` (`false`), `web_http_port` (`80`), `web_https_port` (`443`), `web_allowed_cidrs_v4` (`[]`), `web_allowed_cidrs_v6` (`[]`).
  - WireGuard: `wireguard_interface` (`"wg0"`).
  - Containers/K8s: `enable_docker` (`false`), `enable_k3s` (`false`), `enable_k8s` (`false`), `k8s_role` (`"single"`), `k8s_cni_interfaces`, `k8s_pod_cidrs_v4/v6`, `k8s_service_cidrs_v4/v6`, `k8s_cluster_cidrs_v4/v6`, `k8s_api_allowed_cidrs_v4/v6`, `k8s_cni_overlay_ports_udp` (`[8472]`), `k8s_cni_overlay_ports_tcp` (`[]`), `k8s_extra_cluster_ports_tcp/udp`, `k8s_enable_nodeports` (`false`), `k8s_nodeport_range` (`"30000-32767"`), `k8s_nodeport_allowed_cidrs_v4/v6`.
- **`kernel_hardening`**: `kernel_rp_filter` (`"auto"` — `2` com WireGuard/K3s/K8s, `1` caso contrário; aceita `0`/`1`/`2`), `kernel_udp_rmem_max` (`7500000`), `kernel_udp_wmem_max` (`7500000`).
- **`system_hardening`**: `system_enable_hidepid` (`true`), `system_hidepid_extra_users` (`[]`), `system_dev_shm_noexec` (`true`), `system_default_umask` (`"027"`), `system_blacklisted_modules`.
- **`ssh_hardening`**: `ssh_max_auth_tries` (`3`), `ssh_max_sessions` (`4`), `ssh_login_grace_time` (`30`), `ssh_client_alive_interval` (`300`), `ssh_client_alive_count_max` (`2`), `ssh_allow_tcp_forwarding` (`"local"`), `ssh_allow_users` (`[]`).
- **`fail2ban`**: `fail2ban_bantime` (`"1h"`), `fail2ban_findtime` (`"10m"`), `fail2ban_maxretry` (`5`), `fail2ban_maxtime` (`"1w"`), `fail2ban_ignoreip` (`"127.0.0.1/8 ::1"`), `fail2ban_sshd_mode` (`"normal"`).
- **`auditd`**: `auditd_buffer_size` (`8192`), `auditd_monitor_ebpf` (`true`), `auditd_extra_watches` (`[]`).
- **`auto_updates`**: `auto_updates_reboot` (`false`).
- **`security_audit`**: `enable_aide` (`true`).
