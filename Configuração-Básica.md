# 2. Configuração Básica

Passos típicos depois de instalar um sistema Linux.

## 2.1 Informação do sistema

```bash
hostnamectl                 # nome, SO, kernel, arquitetura
cat /etc/os-release         # distribuição e versão
uname -r                    # versão do kernel
lscpu                       # CPU
free -h                     # memória
df -h                       # espaço em disco
lsblk                       # discos e partições
ip a                        # interfaces de rede e IP
uptime                      # tempo ligado e carga
```

## 2.2 Atualizar o sistema

```bash
# Ubuntu / Debian
sudo apt update             # atualiza a lista de pacotes
sudo apt upgrade -y         # instala as atualizações
sudo apt autoremove -y      # remove dependências já não necessárias

# Fedora / RHEL
sudo dnf upgrade -y
```

Se foi atualizado o kernel: `sudo reboot`. Em Ubuntu, o ficheiro `/var/run/reboot-required` existe quando é necessário reiniciar.

**Atualizações de segurança automáticas (Ubuntu/Debian):**

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

## 2.3 Nome do anfitrião (hostname)

```bash
sudo hostnamectl set-hostname servidor01
```

Atualize também o `/etc/hosts` para o novo nome resolver localmente:

```
127.0.0.1   localhost
127.0.1.1   servidor01
```

## 2.4 Data, hora e fuso horário

```bash
timedatectl                                 # estado atual
timedatectl list-timezones | grep Lisbon
sudo timedatectl set-timezone Europe/Lisbon
sudo timedatectl set-ntp true               # sincronização automática (NTP)
```

## 2.5 Idioma (locale) e teclado

```bash
locale                                      # idioma atual
sudo locale-gen pt_PT.UTF-8                 # gerar locale (Debian/Ubuntu)
sudo update-locale LANG=pt_PT.UTF-8
# Fedora/RHEL: sudo localectl set-locale LANG=pt_PT.UTF-8

localectl                                   # teclado atual
sudo localectl set-keymap pt-latin1         # consola
sudo localectl set-x11-keymap pt            # ambiente gráfico
# Debian/Ubuntu (alternativa interativa): sudo dpkg-reconfigure keyboard-configuration
```

## 2.6 Endereço IP estático

### Ubuntu (Netplan)

Edite o ficheiro em `/etc/netplan/` (ex.: `50-cloud-init.yaml` ou `01-netcfg.yaml`). Confirme o nome da interface com `ip a` (ex.: `enp0s3`).

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

```bash
sudo chmod 600 /etc/netplan/*.yaml
sudo netplan try        # aplica e reverte após 120 s se não confirmar (seguro via SSH)
sudo netplan apply
```

> O YAML usa **espaços** (nunca tabs) e a indentação é obrigatória.

### NetworkManager (Fedora, RHEL, Debian/Ubuntu desktop)

```bash
nmcli connection show
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli connection up "Wired connection 1"
```

Alternativa em modo de texto com menus: `sudo nmtui`.

### Debian servidor (ifupdown)

Ficheiro `/etc/network/interfaces`:

```
auto enp0s3
iface enp0s3 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1 8.8.8.8
```

```bash
sudo systemctl restart networking
```

## 2.7 Lista de verificação pós-instalação

- [ ] Sistema atualizado
- [ ] Hostname e `/etc/hosts` configurados
- [ ] Fuso horário e NTP ativos
- [ ] IP estático (servidores)
- [ ] Utilizador administrador com `sudo` (ver [[Utilizadores e Grupos]])
- [ ] SSH com chaves e root desativado (ver [[Rede e SSH]])
- [ ] Firewall ativa (ver [[Segurança e Backups]])
- [ ] Atualizações automáticas de segurança