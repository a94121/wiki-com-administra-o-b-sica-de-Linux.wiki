# 5. Gestão de Pacotes

## 5.1 apt (Debian / Ubuntu)

```bash
sudo apt update                 # atualizar lista de pacotes (fazer sempre primeiro)
sudo apt upgrade                # atualizar pacotes instalados
sudo apt full-upgrade           # atualizar, removendo/instalando dependências se necessário
sudo apt install nginx          # instalar
sudo apt install -y htop curl git   # vários, sem confirmação
sudo apt remove nginx           # remover (mantém configurações)
sudo apt purge nginx            # remover incluindo configurações
sudo apt autoremove             # remover dependências órfãs
sudo apt clean                  # limpar cache de pacotes descarregados
apt search servidor web         # pesquisar
apt show nginx                  # detalhes de um pacote
apt list --installed            # pacotes instalados
apt list --upgradable           # pacotes com atualização
```

**Pacotes `.deb` descarregados:**

```bash
sudo apt install ./pacote.deb   # resolve dependências (preferível)
sudo dpkg -i pacote.deb         # instala sem resolver dependências
dpkg -l | grep nginx            # verificar se está instalado
dpkg -L nginx                   # ficheiros instalados por um pacote
dpkg -S /usr/sbin/nginx         # a que pacote pertence um ficheiro
```

**Repositórios:** em `/etc/apt/sources.list` e `/etc/apt/sources.list.d/`. Em Ubuntu, `sudo add-apt-repository universe` ativa componentes adicionais.

## 5.2 dnf (Fedora / RHEL / Rocky / Alma)

```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf install nginx
sudo dnf remove nginx
sudo dnf search nginx
dnf info nginx
dnf list installed
sudo dnf install ./pacote.rpm
rpm -qa | grep nginx            # pacotes instalados
rpm -ql nginx                   # ficheiros do pacote
rpm -qf /usr/sbin/nginx         # pacote de um ficheiro
sudo dnf history                # histórico de transações
sudo dnf history undo <ID>      # desfazer uma transação
```

Em RHEL/Rocky/Alma, muitos pacotes extra vêm do repositório **EPEL**: `sudo dnf install epel-release`.

## 5.3 Equivalências

| Tarefa | Debian/Ubuntu | Fedora/RHEL |
|---|---|---|
| Atualizar índice | `apt update` | `dnf check-update` |
| Atualizar sistema | `apt upgrade` | `dnf upgrade` |
| Instalar | `apt install X` | `dnf install X` |
| Remover | `apt remove X` | `dnf remove X` |
| Pesquisar | `apt search X` | `dnf search X` |
| Info | `apt show X` | `dnf info X` |
| Ficheiro local | `apt install ./x.deb` | `dnf install ./x.rpm` |

## 5.4 Snap e Flatpak

Pacotes universais, isolados do sistema, com as suas próprias dependências.

```bash
# Snap (pré-instalado no Ubuntu)
snap find vlc
sudo snap install vlc
snap list
sudo snap refresh
sudo snap remove vlc

# Flatpak (comum em Fedora e outras)
sudo apt install flatpak        # se não existir
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub org.videolan.VLC
flatpak list
flatpak update
```

## 5.5 Boas práticas

- Prefira sempre os repositórios oficiais da distribuição.
- Faça `apt update` antes de instalar.
- Evite misturar repositórios de versões diferentes da distribuição.
- Leia a lista de pacotes a remover antes de confirmar (especialmente em `autoremove` e `full-upgrade`).