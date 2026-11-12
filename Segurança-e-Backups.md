# 10. Segurança e Backups

## 10.1 Princípios

- Manter o sistema **atualizado** (ver [[Configuração Básica]]).
- **Privilégio mínimo:** trabalhar como utilizador normal e usar `sudo` só quando necessário.
- Desativar serviços e remover pacotes que não são usados.
- Palavras-passe fortes e, para acesso remoto, **chaves SSH**.
- Firewall ativa e só com as portas necessárias abertas.
- Rever registos regularmente e ter **backups testados**.

## 10.2 Firewall

### UFW (Ubuntu/Debian)

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH              # ou: sudo ufw allow 22/tcp — ANTES de ativar!
sudo ufw allow 80,443/tcp
sudo ufw allow from 192.168.1.0/24 to any port 3306   # MySQL só da rede local
sudo ufw enable
sudo ufw status numbered
sudo ufw delete 3                   # remover regra n.º 3
sudo ufw limit OpenSSH              # limitar tentativas repetidas
```

### firewalld (Fedora/RHEL)

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http --add-service=https
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

> ⚠️ Num servidor remoto, permita **sempre** o SSH antes de ativar a firewall, ou perde o acesso.

## 10.3 Endurecer o SSH

Crie `/etc/ssh/sshd_config.d/10-seguranca.conf`:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
AllowUsers ana rui
X11Forwarding no
```

```bash
sudo sshd -t                    # validar a configuração (sem output = OK)
sudo systemctl reload ssh       # Fedora/RHEL: sshd
```

> ⚠️ Antes de desativar `PasswordAuthentication`, confirme que entra com a chave SSH **numa segunda sessão** e mantenha a sessão atual aberta até testar.

## 10.4 Fail2ban — bloquear ataques de força bruta

```bash
sudo apt install -y fail2ban
```

`/etc/fail2ban/jail.local`:

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5

[sshd]
enabled = true
```

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd unbanip 192.168.1.20
```

## 10.5 Verificações rápidas de segurança

```bash
ss -tulpn                                       # que serviços estão expostos?
sudo grep "Failed password" /var/log/auth.log | tail
sudo awk -F: '$3 == 0 {print $1}' /etc/passwd   # contas com UID 0 (só deve aparecer root)
sudo awk -F: '($2 == "") {print $1}' /etc/shadow   # contas sem palavra-passe
sudo find / -perm -4000 -type f 2>/dev/null     # ficheiros SUID
sudo find / -xdev -perm -0002 -type f 2>/dev/null  # ficheiros que todos podem escrever
lastb | head                                    # logins falhados
sudo apt install -y lynis && sudo lynis audit system   # auditoria completa
```

Em Fedora/RHEL o **SELinux** está ativo por omissão: `getenforce` mostra o estado. Não o desative; se um serviço falhar por causa dele, consulte `sudo ausearch -m avc -ts recent`.

## 10.6 Backups

**Regra 3-2-1:** 3 cópias dos dados, em 2 suportes diferentes, 1 delas fora do local.

**O que guardar:** `/etc` (configurações), `/home`, `/var/www`, `/srv`, bases de dados (com `mysqldump`/`pg_dump`), crontabs, e uma lista dos pacotes instalados (`dpkg --get-selections > pacotes.txt`).

**Com tar:**

```bash
sudo tar -czpf /backup/etc-$(date +%F).tar.gz /etc
sudo tar -xzpf /backup/etc-2026-11-12.tar.gz -C /tmp/restauro   # restaurar para verificar
```

**Com rsync** (para outro disco ou servidor):

```bash
sudo rsync -aAXv --delete /home/ /mnt/backup/home/
sudo rsync -aAXvz /etc/ ana@srv-backup:/backups/servidor01/etc/
```

**Script de backup com rotação** — `/usr/local/bin/backup.sh`:

```bash
#!/bin/bash
set -euo pipefail
DESTINO="/mnt/backup"
DATA=$(date +%F)
MANTER_DIAS=14

mkdir -p "$DESTINO"
tar -czpf "$DESTINO/sistema-$DATA.tar.gz" /etc /home /var/www 2>/dev/null
find "$DESTINO" -name "sistema-*.tar.gz" -mtime +$MANTER_DIAS -delete
echo "$(date '+%F %T') backup concluído: sistema-$DATA.tar.gz"
```

```bash
sudo chmod 700 /usr/local/bin/backup.sh
sudo crontab -e
# 0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

> Um backup que nunca foi restaurado não é um backup: **teste a restauração** periodicamente.