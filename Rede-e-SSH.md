# 8. Rede e SSH

A configuração de IP estático está em [[Configuração Básica]].

## 8.1 Consultar a rede

```bash
ip a                    # interfaces e endereços (ip addr)
ip -br a                # resumo
ip r                    # tabela de encaminhamento (gateway por omissão)
ip link set enp0s3 up   # ativar interface
resolvectl status       # servidores DNS em uso (systemd-resolved)
cat /etc/resolv.conf
cat /etc/hosts
ss -tulpn               # portas em escuta e processo associado
ss -tan                 # ligações TCP ativas
```

## 8.2 Diagnóstico

```bash
ping -c 4 8.8.8.8               # conectividade IP
ping -c 4 google.com            # se falhar só este → problema de DNS
traceroute 8.8.8.8              # caminho até ao destino (sudo apt install traceroute)
tracepath 8.8.8.8               # alternativa sem instalar
mtr 8.8.8.8                     # ping + traceroute contínuo
dig google.com                  # consulta DNS (pacote dnsutils / bind-utils)
nslookup google.com
curl -I https://example.com     # testar um servidor web (cabeçalhos)
nc -zv 192.168.1.10 22          # testar se uma porta está aberta
sudo tcpdump -i enp0s3 port 80  # capturar tráfego
```

**Ordem de diagnóstico:** interface ativa e com IP (`ip a`) → gateway (`ip r`, `ping <gateway>`) → Internet por IP (`ping 8.8.8.8`) → DNS (`ping google.com`, `dig`) → serviço/porta (`ss`, `nc`, firewall).

## 8.3 Servidor SSH

```bash
sudo apt install -y openssh-server        # Fedora/RHEL: sudo dnf install openssh-server
sudo systemctl enable --now ssh           # Fedora/RHEL: sshd
systemctl status ssh
```

Ligar a partir de outro computador:

```bash
ssh ana@192.168.1.50
ssh -p 2222 ana@servidor01        # porta diferente
```

## 8.4 Autenticação por chaves

Mais segura do que palavras-passe. **No computador cliente:**

```bash
ssh-keygen -t ed25519 -C "ana@portatil"     # gera ~/.ssh/id_ed25519 (privada) e .pub (pública)
ssh-copy-id ana@192.168.1.50                # copia a chave pública para o servidor
ssh ana@192.168.1.50                        # já não pede a palavra-passe do servidor
```

Em Windows (PowerShell), se não existir `ssh-copy-id`:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh ana@192.168.1.50 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

**Permissões corretas no servidor:**

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**Atalhos no cliente** — ficheiro `~/.ssh/config`:

```
Host srv1
    HostName 192.168.1.50
    User ana
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Depois basta: `ssh srv1`

## 8.5 Transferir ficheiros

```bash
scp ficheiro.txt ana@srv1:/home/ana/            # copiar para o servidor
scp ana@srv1:/var/log/syslog .                  # copiar do servidor
scp -r pasta/ ana@srv1:/tmp/                    # diretório
rsync -avz pasta/ ana@srv1:/srv/backup/         # sincronizar (só copia diferenças)
rsync -avz --delete pasta/ ana@srv1:/srv/backup/  # espelho exato
sftp ana@srv1                                   # sessão interativa (put, get, ls)
```

O endurecimento do servidor SSH está em [[Segurança e Backups]].