# 3. Utilizadores e Grupos

## 3.1 Conceitos

- Cada utilizador tem um **UID** (número) e pertence a um **grupo primário** (GID) e a zero ou mais **grupos secundários**.
- **root** (UID 0) é o administrador com todos os privilégios.
- Utilizadores de sistema (UID < 1000) são usados por serviços; utilizadores normais começam em UID 1000.

**Ficheiros importantes:**

| Ficheiro | Conteúdo |
|---|---|
| `/etc/passwd` | Lista de utilizadores: `nome:x:UID:GID:descrição:home:shell` |
| `/etc/shadow` | Palavras-passe cifradas e regras de expiração (só root lê) |
| `/etc/group` | Grupos e os seus membros |
| `/etc/sudoers` | Quem pode usar `sudo` (editar só com `visudo`) |
| `/etc/skel/` | Modelo copiado para a pasta pessoal de cada novo utilizador |
| `/etc/login.defs` | Valores por omissão (UID mínimo, expiração, …) |

## 3.2 Consultar

```bash
whoami                  # utilizador atual
id                      # UID, GID e grupos do utilizador atual
id ana                  # idem para "ana"
groups ana              # grupos de "ana"
who                     # quem tem sessão aberta
last                    # histórico de sessões
getent passwd ana       # entrada de "ana" em /etc/passwd
cut -d: -f1 /etc/passwd # lista de todos os utilizadores
```

## 3.3 Criar utilizadores

**`adduser`** (Debian/Ubuntu — interativo, cria pasta pessoal e pede a palavra-passe):

```bash
sudo adduser ana
```

**`useradd`** (todas as distribuições — não interativo, ideal para scripts):

```bash
sudo useradd -m -s /bin/bash -c "Ana Silva" ana
sudo passwd ana
```

| Opção | Significado |
|---|---|
| `-m` | Criar a pasta pessoal (`/home/ana`) |
| `-d /caminho` | Pasta pessoal noutro local |
| `-s /bin/bash` | Shell de login |
| `-c "texto"` | Descrição (nome completo) |
| `-g grupo` | Grupo primário |
| `-G g1,g2` | Grupos secundários |
| `-u 1500` | UID específico |
| `-e 2026-12-31` | Data de expiração da conta |
| `-r` | Utilizador de sistema |

Utilizador de serviço sem login:

```bash
sudo useradd -r -s /usr/sbin/nologin servico-app
```

## 3.4 Alterar utilizadores

```bash
sudo usermod -aG sudo ana           # adicionar ao grupo sudo (Fedora/RHEL: wheel)
sudo usermod -aG docker,www-data ana
sudo usermod -s /bin/zsh ana        # mudar shell
sudo usermod -l anasilva ana        # mudar nome de login
sudo usermod -d /home/anasilva -m anasilva   # mudar e mover pasta pessoal
sudo usermod -L ana                 # bloquear conta
sudo usermod -U ana                 # desbloquear conta
sudo chfn ana                       # alterar informações (nome, telefone)
```

> ⚠️ Use sempre **`-aG`** (append). Só `-G` substitui todos os grupos secundários.
> As alterações de grupo só têm efeito numa **nova sessão** (ou `newgrp grupo`).

## 3.5 Palavras-passe e expiração

```bash
passwd                      # mudar a própria palavra-passe
sudo passwd ana             # definir a de outro utilizador
sudo passwd -e ana          # obrigar a mudar no próximo login
sudo passwd -l ana          # bloquear palavra-passe
sudo chage -l ana           # ver política de expiração
sudo chage -M 90 -W 7 ana   # expira a cada 90 dias, aviso 7 dias antes
sudo chage -E 2026-12-31 ana  # conta expira nessa data
```

## 3.6 Remover utilizadores

```bash
sudo deluser ana                    # Debian/Ubuntu (mantém a pasta pessoal)
sudo deluser --remove-home ana      # remove também /home/ana
sudo userdel ana                    # todas as distribuições
sudo userdel -r ana                 # remove também a pasta pessoal e o correio
```

Antes de remover, verifique processos e ficheiros do utilizador:

```bash
sudo pkill -u ana
sudo find / -user ana 2>/dev/null
```

## 3.7 Grupos

```bash
sudo groupadd desenvolvimento           # criar grupo
sudo groupadd -g 2000 projeto           # com GID específico
sudo usermod -aG desenvolvimento ana    # adicionar membro
sudo gpasswd -a rui desenvolvimento     # alternativa
sudo gpasswd -d rui desenvolvimento     # remover membro
sudo groupmod -n dev desenvolvimento    # mudar nome
sudo groupdel dev                       # apagar grupo
getent group dev                        # ver membros
```

## 3.8 sudo e root

- **Ubuntu/Debian:** membros do grupo **`sudo`** podem executar comandos como root.
- **Fedora/RHEL:** membros do grupo **`wheel`**.

```bash
sudo comando            # executar um comando como root
sudo -i                 # abrir uma shell de root
sudo -u ana comando     # executar como outro utilizador
su - ana                # mudar para o utilizador ana
sudo -l                 # ver o que o utilizador pode fazer com sudo
```

**Regras personalizadas** — nunca edite `/etc/sudoers` diretamente; use `sudo visudo` ou crie um ficheiro em `/etc/sudoers.d/`:

```bash
sudo visudo -f /etc/sudoers.d/operadores
```

```
# O grupo "operadores" pode reiniciar o nginx sem palavra-passe
%operadores ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx

# A "ana" tem acesso total
ana ALL=(ALL:ALL) ALL
```

## 3.9 Exemplo: criar vários utilizadores com um script

Ficheiro `utilizadores.txt` (um nome por linha):

```
ana
rui
marta
```

```bash
#!/bin/bash
# criar_utilizadores.sh — executar com sudo
while read -r u; do
  [ -z "$u" ] && continue
  if id "$u" &>/dev/null; then
    echo "$u já existe"
  else
    useradd -m -s /bin/bash -G desenvolvimento "$u"
    echo "$u:MudarJa123!" | chpasswd
    passwd -e "$u"          # obrigar a mudar no 1.º login
    echo "Criado: $u"
  fi
done < utilizadores.txt
```

```bash
sudo groupadd -f desenvolvimento
chmod +x criar_utilizadores.sh
sudo ./criar_utilizadores.sh
```