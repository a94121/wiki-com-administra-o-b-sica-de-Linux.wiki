# 4. Permissões

## 4.1 Ler as permissões

```bash
ls -l relatorio.txt
-rw-r----- 1 ana contabilidade 2048 nov 12 10:00 relatorio.txt
```

| Parte | Significado |
|---|---|
| `-` | Tipo: `-` ficheiro, `d` diretório, `l` ligação simbólica |
| `rw-` | Permissões do **dono** (u = user) |
| `r--` | Permissões do **grupo** (g = group) |
| `---` | Permissões dos **outros** (o = others) |
| `ana` | Dono |
| `contabilidade` | Grupo |

| Permissão | Ficheiro | Diretório | Valor |
|---|---|---|---|
| **r** (read) | Ler o conteúdo | Listar o conteúdo | 4 |
| **w** (write) | Alterar o conteúdo | Criar/apagar ficheiros dentro | 2 |
| **x** (execute) | Executar como programa | Entrar no diretório (`cd`) | 1 |

## 4.2 chmod — alterar permissões

**Modo numérico** (soma dos valores, para dono/grupo/outros):

| Número | Permissões | Uso típico |
|---|---|---|
| `755` | rwxr-xr-x | Scripts, diretórios públicos |
| `750` | rwxr-x--- | Diretórios de um grupo |
| `700` | rwx------ | Diretórios privados (`~/.ssh`) |
| `644` | rw-r--r-- | Ficheiros normais |
| `640` | rw-r----- | Configurações só para o grupo |
| `600` | rw------- | Ficheiros privados (chaves SSH) |

```bash
chmod 644 ficheiro.txt
chmod 755 script.sh
chmod -R 750 /srv/projeto       # recursivo
```

**Modo simbólico:**

```bash
chmod u+x script.sh         # dar execução ao dono
chmod g+w ficheiro          # dar escrita ao grupo
chmod o-rwx ficheiro        # retirar tudo aos outros
chmod a+r ficheiro          # leitura para todos (a = all)
chmod u=rw,g=r,o= ficheiro  # definir exatamente
```

## 4.3 chown e chgrp — alterar dono e grupo

```bash
sudo chown ana ficheiro             # mudar dono
sudo chown ana:dev ficheiro         # mudar dono e grupo
sudo chown :dev ficheiro            # só o grupo
sudo chgrp dev ficheiro             # idem
sudo chown -R www-data:www-data /var/www/site   # recursivo
```

## 4.4 umask — permissões por omissão

A umask define que permissões são **retiradas** aos ficheiros novos.

```bash
umask           # normalmente 0022 → ficheiros 644, diretórios 755
umask 027       # ficheiros 640, diretórios 750 (só nesta sessão)
```

Para tornar permanente, coloque `umask 027` no `~/.bashrc` (um utilizador) ou ajuste `UMASK` em `/etc/login.defs` (todos).

## 4.5 Permissões especiais

| Permissão | Em ficheiros | Em diretórios | Numérico | Exemplo |
|---|---|---|---|---|
| **SUID** (`s` no dono) | Executa com os privilégios do dono | — | 4000 | `/usr/bin/passwd` |
| **SGID** (`s` no grupo) | Executa com os privilégios do grupo | Ficheiros novos herdam o grupo do diretório | 2000 | Pastas partilhadas |
| **Sticky bit** (`t`) | — | Só o dono pode apagar os seus ficheiros | 1000 | `/tmp` |

```bash
chmod u+s programa          # SUID
chmod g+s /srv/partilha     # SGID
chmod +t /srv/publico       # sticky bit
chmod 2770 /srv/partilha    # SGID + rwxrwx---
```

> ⚠️ Procurar ficheiros SUID é uma verificação de segurança comum:
> `sudo find / -perm -4000 -type f 2>/dev/null`

## 4.6 Exemplo: pasta partilhada por um grupo

```bash
sudo groupadd projeto
sudo usermod -aG projeto ana
sudo usermod -aG projeto rui
sudo mkdir -p /srv/projeto
sudo chown root:projeto /srv/projeto
sudo chmod 2770 /srv/projeto    # grupo pode tudo, outros nada, ficheiros herdam o grupo
```

## 4.7 ACL — permissões detalhadas

As ACL permitem dar permissões a utilizadores ou grupos específicos além do dono/grupo.

```bash
sudo apt install -y acl
getfacl /srv/projeto                        # ver ACL
sudo setfacl -m u:marta:rx /srv/projeto     # dar leitura/execução à marta
sudo setfacl -m g:auditoria:r relatorio.txt
sudo setfacl -d -m g:projeto:rwx /srv/projeto   # ACL por omissão (herdada)
sudo setfacl -x u:marta /srv/projeto        # remover entrada
sudo setfacl -b ficheiro                    # remover todas as ACL
```

Um `+` no fim das permissões (`drwxrwx---+`) indica que existem ACL.