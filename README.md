# nft-helper

Automação Ansible modular para configurar o firewall nativo **nftables** e aplicar uma pilha completa de **hardening** em servidores Linux já na largada — de forma leve, transparente, atômica e idempotente.

## Arquitetura em 9 Camadas (Ordem Segura de Execução)

1. **`kernel_hardening`**: endurece a pilha de rede e o kernel em `/etc/sysctl.d/90-security-hardening.conf` (SYN cookies, RFC 1337, `rp_filter`, bloqueio de ICMP redirects/source route, `kptr_restrict`, `dmesg_restrict`, `yama.ptrace_scope`, `unprivileged_bpf_disabled=2`, `bpf_jit_harden=2`, proteção de symlinks/hardlinks/FIFOs) e bloqueia core dumps (`/etc/security/limits.d/90-nocoredump.conf`). Preserva `accept_ra` IPv6 de provedores cloud e não conflita com `99-wireguard.conf`.
2. **`system_hardening`**: reduz a superfície de ataque com **0 MB de RAM**:
   - Blacklist de módulos de kernel raros/legados em `/etc/modprobe.d/90-blacklist-rare-modules.conf` (`dccp`, `sctp`, `rds`, `tipc`, `cramfs`, `freevxfs`, `jffs2`, `hfs`, `hfsplus`, `udf`, `firewire-core`, `thunderbolt`).
   - `/dev/shm` montado com `nodev,nosuid,noexec,mode=1777`.
   - `/proc` montado com `hidepid=2` vinculado ao grupo de sistema `proc` (com drop-ins `SupplementaryGroups=proc` automáticos para `systemd-logind` e `polkit`).
   - `umask 027` padrão em `/etc/profile.d/90-umask.sh` e `/etc/login.defs`.
3. **`mac_security`**:
   - **Debian/Ubuntu**: instala `apparmor` e `apparmor-utils` e garante `apparmor.service` ativo quando o módulo LSM estiver habilitado no kernel.
   - **Red Hat/AlmaLinux/Rocky/Fedora**: garante SELinux `targeted` em `enforcing` (ou transição segura via `permissive` + `/.autorelabel` se a imagem VPS vier `disabled`) e registra a porta customizada do SSH em `ssh_port_t`.
   - **Arch Linux**: ignorado automaticamente.
4. **`base_firewall`**: desativa, para e mascara `UFW` e `FirewallD` automaticamente e assume o `nftables` nativo com substituição atômica apenas de `inet filter` e `inet nat` (preservando Docker, Podman, Libvirt e Fail2ban):
   - **SSH**: porta customizável com *rate limit* dinâmico por IP (IPv4/IPv6).
   - **WebServer (443 TCP/HTTPS + UDP/QUIC IPv4/IPv6)**: aberto ao público ou restrito aos **2 IP sets da Cloudflare** (`cloudflare4` e `cloudflare6`) com atualização diária via `systemd.timer`.
   - **WireGuard VPN**: porta UDP customizável, regras de `forward` + `masquerade` (`inet nat`) e `sysctl` em `/etc/sysctl.d/99-wireguard.conf`.
5. **`ssh_hardening`**: instala o drop-in `/etc/ssh/sshd_config.d/00-hardening.conf` (precedência *first-match-wins* sobre `50-cloud-init.conf` e `50-redhat.conf`), aplica `Port {{ ssh_port }}` (inclusive em sistemas com `ssh.socket`, como Ubuntu 24.04+, e comentando eventuais `Port` duplicadas em `/etc/ssh/sshd_config`), autoriza a porta customizada no SELinux (`ssh_port_t`) antes do reload na família Red Hat (mesmo com `enable_mac_security=false`), aplica criptografia moderna compatível com OpenSSH 8.x–10.x (preservando algoritmos pós-quânticos), valida `sshd -t` com rollback automático e inclui **dupla trava anti-lockout**:
   - Verifica se há chave pública válida em `~/.ssh/authorized_keys` do usuário conectado antes de definir `PasswordAuthentication no` (sem chave, mantém `yes` e exibe alerta).
   - Ajusta `PermitRootLogin` automaticamente (`prohibit-password` quando conectado como `root`, ou `no` quando conectado com usuário `sudo`).
   - Ao trocar a porta SSH, testa conectividade externa na nova porta antes de encerrar a sessão antiga, faz rollback automático se um firewall externo de nuvem bloquear a porta e atualiza `ansible_port` automaticamente no `inventory.ini` local.
6. **`fail2ban`**: instala o Fail2ban integrado ao `journald` (`backend = systemd`) e ao `nftables` (`banaction = nftables-multiport`) em sua própria tabela `inet f2b-table` (sobrevivendo aos reloads do firewall), com banimento progressivo (`bantime.increment = true`) e jail `[sshd]` acompanhando `ssh_port`.
7. **`auditd`**: auditoria enxuta do kernel (~5 MB RAM) em `/etc/audit/rules.d/90-nft-helper.rules` monitorando carregamento de programas **eBPF** (`BPF_PROG_LOAD`), módulos de kernel (`init_module`/`finit_module`/`delete_module`), alterações de identidade/sudoers, SSH, `nftables`, `sysctl.d`, `modprobe.d` e persistência `systemd` — carregada via `augenrules --load` sem disparar restart manual bloqueado por `RefuseManualStop`.
8. **`auto_updates`**: patches automáticos **apenas de segurança** sem reboot inesperado (`unattended-upgrades` no Debian/Ubuntu e `dnf-automatic` / `dnf5-plugin-automatic` no Red Hat/Fedora). Ignorado automaticamente no Arch Linux.
9. **`security_audit`**: executada por último (após `flush_handlers`):
   - Instala **Lynis** (0 MB em background) nas 3 famílias para auditorias sob demanda (`sudo lynis audit system`).
   - Instala e inicializa o baseline SHA-512 do **AIDE** + verificação diária em **Debian/Ubuntu** (`dailyaidecheck.timer`) e **Red Hat/Fedora** (`aide-check.timer`). O AIDE é ignorado automaticamente no **Arch Linux**.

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
> - **Porta do SSH e WireGuard**: ao informar uma nova `ssh_port`, o playbook libera a porta no `nftables`, autoriza em `ssh_port_t` no SELinux (família Red Hat), aplica no `sshd`/`ssh.socket`, valida a resposta externa na nova porta (com rollback automático caso um Cloud Firewall / Security Group externo bloqueie o acesso) e atualiza automaticamente o `ansible_port` daquele servidor no `inventory.ini`. Apenas libere antes a nova porta TCP no painel de firewall do seu provedor de nuvem, se houver. A interface `wg0` do WireGuard continua gerenciada à parte.
> - **Agentes de monitoramento com `/proc` `hidepid=2`**: caso utilize agentes não-root (ex.: `node_exporter`, `zabbix-agent`) que precisem listar processos de outros usuários, adicione o usuário do agente ao grupo `proc` (`usermod -aG proc <usuario>`).
> - **Atualização manual do AIDE**: após instalar novos pacotes ou alterar configurações manualmente em Debian/Red Hat, atualize a baseline do AIDE (`sudo aideinit -y -f` no Debian, ou `sudo aide --update && sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz` no Red Hat).

## Pré-requisitos

1. Ansible instalado na máquina de controle.
2. Instalar as collections necessárias:

```bash
ansible-galaxy collection install -r requirements.yml
```

3. Copiar o inventário de exemplo e configurar seus servidores:

```bash
cp inventory.ini.example inventory.ini
```

## Como usar

### Execução interativa (padrão)

```bash
ansible-playbook setup.yml
```

Se algum servidor utilizar um usuário não-`root` **sem** `NOPASSWD:` configurado no `sudo`, o próprio playbook detecta automaticamente após as perguntas iniciais e solicita a **senha `sudo` individual de cada servidor** em entrada oculta (mantida apenas em memória durante a execução — sem precisar criar Ansible Vault nem passar `-K`). Caso todos os servidores compartilhem a mesma senha `sudo` ou você prefira o prompt global nativo, `-K` (`--ask-become-pass`) continua compatível.

Todas as camadas extras de hardening já vêm com padrão `"true"` — basta pressionar **Enter** para ativar a proteção completa já na largada.

### Execução não-interativa (opcional via `-e`)

```bash
ansible-playbook setup.yml \
  -e "enable_ssh=true ssh_port=2222 enable_web=true web_cloudflare_only=true enable_wireguard=true wireguard_port=51820 \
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

- **`base_firewall`**: `ssh_rate_limit` (`"4/minute"`), `ssh_rate_burst` (`5`), `wireguard_interface` (`"wg0"`).
- **`kernel_hardening`**: `kernel_rp_filter` (`1`; use `2` em cenários com roteamento assimétrico).
- **`system_hardening`**: `system_enable_hidepid` (`true`), `system_default_umask` (`"027"`), `system_blacklisted_modules`.
- **`ssh_hardening`**: `ssh_max_auth_tries` (`3`), `ssh_max_sessions` (`4`), `ssh_login_grace_time` (`30`), `ssh_client_alive_interval` (`300`), `ssh_client_alive_count_max` (`2`), `ssh_allow_tcp_forwarding` (`"local"`).
- **`fail2ban`**: `fail2ban_bantime` (`"1h"`), `fail2ban_findtime` (`"10m"`), `fail2ban_maxretry` (`5`), `fail2ban_maxtime` (`"1w"`), `fail2ban_ignoreip` (`"127.0.0.1/8 ::1"`), `fail2ban_sshd_mode` (`"normal"`).
- **`auto_updates`**: `auto_updates_reboot` (`false`).
- **`security_audit`**: `enable_aide` (`true`).
