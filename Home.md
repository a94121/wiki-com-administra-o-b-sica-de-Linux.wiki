Welcome to the wiki-com-administra-o-b-sica-de-Linux wiki!
# Wiki — Administração Básica de Linux

Este wiki reúne os conhecimentos essenciais para administrar um sistema Linux: utilização do terminal, configuração inicial, gestão de utilizadores e permissões, pacotes, serviços, discos, rede, registos, tarefas agendadas e segurança básica.

## Índice

1. [[Terminal e Ficheiros]] — estrutura de diretórios, navegação, manipulação de ficheiros, editores, ajuda.
2. [[Configuração Básica]] — hostname, fuso horário, idioma, teclado, atualizações, IP estático.
3. [[Utilizadores e Grupos]] — criar, alterar e remover utilizadores e grupos, palavras-passe, sudo.
4. [[Permissões]] — rwx, chmod, chown, umask, permissões especiais, ACL.
5. [[Gestão de Pacotes]] — apt, dnf, snap, instalar a partir de ficheiros.
6. [[Serviços e Processos]] — systemd, systemctl, ps, top, kill, prioridades.
7. [[Discos e Armazenamento]] — partições, formatação, montagem, fstab, espaço em disco.
8. [[Rede e SSH]] — configuração de rede, diagnóstico, SSH com chaves, transferência de ficheiros.
9. [[Logs, Monitorização e Agendamento]] — journalctl, /var/log, cron, timers.
10. [[Segurança e Backups]] — firewall, endurecimento do SSH, fail2ban, cópias de segurança.

## Distribuições de referência

| Família | Exemplos | Gestor de pacotes |
|---|---|---|
| **Debian** | Debian, Ubuntu, Linux Mint, Kali | `apt` (`.deb`) |
| **Red Hat** | Fedora, RHEL, Rocky Linux, AlmaLinux | `dnf` (`.rpm`) |

Os exemplos usam Ubuntu/Debian; quando o comando difere em Fedora/RHEL, é indicado.

## Convenções

- `$` → comando executado como utilizador normal; `#` → comando executado como **root**.
- Os comandos que alteram o sistema precisam de `sudo` (ou de uma sessão como root).
- Os valores em `<...>` ou em MAIÚSCULAS são para substituir (ex.: `<utilizador>`).
- Use **Tab** para completar comandos e caminhos, e as setas **↑/↓** para percorrer o histórico.