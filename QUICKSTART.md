# Guia Rápido (Passo a Passo)

Este guia mostra como usar este projeto do zero em servidores recém-criados (por exemplo, Droplets na DigitalOcean ou VPSs com Debian/Ubuntu, AlmaLinux/Rocky/RHEL ou Arch Linux).

---

## 1. Clonar o repositório e instalar dependências

Na sua máquina local (não nos servidores), clone o repositório e entre na pasta do projeto:

```bash
git clone <URL_DO_REPOSITORIO>
cd nft-helper
```

Instale o Ansible (caso ainda não tenha) pelo gerenciador de pacotes da sua distribuição e instale as collections necessárias:

```bash
ansible-galaxy collection install -r requirements.yml
```

---

## 2. Garantir acesso SSH com chave

Antes de rodar o playbook, confirme que você consegue acessar os servidores usando chave SSH (sem digitar senha).

Teste manualmente:

```bash
ssh root@IP_DO_SERVIDOR
```

> **Importante:** Se o servidor ainda pedir senha, envie sua chave pública antes de executar o Ansible:
>
> ```bash
> ssh-copy-id root@IP_DO_SERVIDOR
> ```
>
> A role `ssh_hardening` verifica se existe `authorized_keys` e desativa o login por senha para proteger o servidor.

---

## 3. Criar o arquivo de inventário (`inventory.ini`)

Copie o arquivo de exemplo para `inventory.ini` (que já está no `.gitignore` para não expor seus IPs):

```bash
cp inventory.ini.example inventory.ini
```

Edite o `inventory.ini` com os IPs reais dos seus servidores:

```ini
[servers]
alma10 ansible_host=203.0.113.10 ansible_user=root ansible_port=22
ubuntu26 ansible_host=203.0.113.11 ansible_user=root ansible_port=22
```

---

## 4. Testar a conexão do Ansible

Antes de aplicar qualquer alteração, teste a comunicação com os servidores:

```bash
ansible all -i inventory.ini -m ping
```

Você deve ver `"ping": "pong"` em verde para cada servidor listado.

---

## 5. Executar o playbook

Rode o playbook principal:

```bash
ansible-playbook setup.yml -i inventory.ini
```

No início da execução, o Ansible fará algumas perguntas interativas no terminal (pressione **Enter** para aceitar o valor padrão entre colchetes):

- Habilitar SSH e definir a porta (padrão `22`)
- Habilitar WebServer (`443` TCP/UDP) e escolher se será restrito aos IPs da Cloudflare
- Habilitar WireGuard e definir a porta (padrão `51820`)

---

## 6. Cuidados após a execução

1. **Teste o SSH em outro terminal antes de fechar o atual**, principalmente se você alterou a porta do SSH.
2. **RHEL / AlmaLinux / Rocky (SELinux):** se a imagem inicial vier com SELinux `disabled`, o playbook altera para `permissive` e agenda um relabel; nesse caso, reinicie o servidor (`reboot`) para concluir a ativação em modo `enforcing`.
3. **Verificações rápidas nos servidores (opcional):**
   - Regras do firewall: `nft list ruleset`
   - Status do Fail2ban: `fail2ban-client status sshd`
   - Auditoria do sistema: `lynis audit system`
