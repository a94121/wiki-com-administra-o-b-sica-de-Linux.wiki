# 1. Terminal e Ficheiros

## 1.1 Estrutura de diretórios (FHS)

| Diretório | Conteúdo |
|---|---|
| `/` | Raiz de todo o sistema de ficheiros |
| `/home` | Pastas pessoais dos utilizadores (`/home/ana`) |
| `/root` | Pasta pessoal do root |
| `/etc` | Ficheiros de configuração do sistema |
| `/var` | Dados variáveis: registos (`/var/log`), filas, caches, sites (`/var/www`) |
| `/usr` | Programas e bibliotecas instalados (`/usr/bin`, `/usr/lib`) |
| `/bin`, `/sbin` | Comandos essenciais (hoje são ligações para `/usr/bin` e `/usr/sbin`) |
| `/tmp` | Ficheiros temporários (apagados no reinício) |
| `/dev` | Dispositivos (discos `/dev/sda`, `/dev/nvme0n1`, …) |
| `/proc`, `/sys` | Informação do kernel e dos processos (virtuais) |
| `/mnt`, `/media` | Pontos de montagem manuais / dispositivos amovíveis |
| `/opt` | Software de terceiros |
| `/boot` | Kernel e gestor de arranque |

## 1.2 Navegação

```bash
pwd                 # mostra o diretório atual
ls                  # lista ficheiros
ls -la              # lista tudo, incluindo ocultos, com detalhes
ls -lh /var/log     # tamanhos legíveis (K, M, G)
cd /etc             # caminho absoluto
cd ..               # sobe um nível
cd ~  ou  cd        # vai para a pasta pessoal
cd -                # volta ao diretório anterior
tree -L 2           # árvore de diretórios (instalar: sudo apt install tree)
```

## 1.3 Ficheiros e diretórios

```bash
touch notas.txt                 # cria ficheiro vazio (ou atualiza a data)
mkdir projetos                  # cria diretório
mkdir -p a/b/c                  # cria a árvore completa
cp origem.txt destino.txt       # copia ficheiro
cp -r pasta/ copia_pasta/       # copia diretório (recursivo)
mv antigo.txt novo.txt          # move ou muda o nome
rm ficheiro.txt                 # apaga ficheiro
rm -r pasta/                    # apaga diretório e conteúdo
rm -ri pasta/                   # idem, pedindo confirmação
rmdir pasta_vazia               # apaga diretório vazio
ln -s /caminho/real atalho      # ligação simbólica (atalho)
```

> ⚠️ Não existe "reciclagem" no terminal: `rm` apaga definitivamente. Cuidado com `rm -rf`.

## 1.4 Ver e pesquisar conteúdo

```bash
cat ficheiro.txt            # mostra tudo
less /var/log/syslog        # pagina (q para sair, / para pesquisar)
head -n 20 ficheiro         # primeiras 20 linhas
tail -n 50 ficheiro         # últimas 50 linhas
tail -f /var/log/syslog     # acompanha em tempo real (Ctrl+C para sair)
wc -l ficheiro              # conta linhas
grep "erro" ficheiro        # linhas que contêm "erro"
grep -ri "erro" /var/log    # pesquisa recursiva, sem distinguir maiúsculas
find /home -name "*.pdf"    # procura ficheiros por nome
find / -size +500M 2>/dev/null   # ficheiros com mais de 500 MB
which python3               # caminho de um comando
```

## 1.5 Redirecionamento e pipes

```bash
comando > saida.txt         # escreve a saída num ficheiro (substitui)
comando >> saida.txt        # acrescenta ao fim
comando 2> erros.txt        # redireciona os erros
comando > tudo.txt 2>&1     # saída e erros para o mesmo ficheiro
comando1 | comando2         # a saída de um é a entrada do outro
ps aux | grep ssh           # exemplo: filtrar processos
history | tail -20          # últimos 20 comandos
```

## 1.6 Compressão e arquivos

```bash
tar -czvf backup.tar.gz pasta/      # criar arquivo comprimido (gzip)
tar -xzvf backup.tar.gz             # extrair
tar -xzvf backup.tar.gz -C /destino # extrair para outro diretório
tar -tzvf backup.tar.gz             # listar conteúdo sem extrair
zip -r arquivo.zip pasta/ ; unzip arquivo.zip
```

## 1.7 Editores de texto

**nano** (simples, recomendado para começar):

- `nano ficheiro` — abrir
- **Ctrl+O** guardar · **Ctrl+X** sair · **Ctrl+W** pesquisar · **Ctrl+K** cortar linha · **Ctrl+U** colar

**vim** (presente em praticamente todos os sistemas):

- `vim ficheiro` — abre em modo de comandos
- `i` — entrar em modo de inserção · **Esc** — voltar ao modo de comandos
- `:w` guardar · `:q` sair · `:wq` guardar e sair · `:q!` sair sem guardar
- `/texto` pesquisar · `dd` apagar linha · `u` desfazer

## 1.8 Obter ajuda

```bash
man ls              # manual completo (q para sair)
ls --help           # ajuda resumida
apropos utilizador  # procurar comandos por palavra-chave
tldr tar            # exemplos práticos (instalar: sudo apt install tldr)
```

## 1.9 Atalhos úteis do terminal

| Atalho | Ação |
|---|---|
| **Tab** | Completar comando/caminho |
| **Ctrl+C** | Interromper o comando atual |
| **Ctrl+L** | Limpar o ecrã (ou `clear`) |
| **Ctrl+R** | Pesquisar no histórico |
| **Ctrl+A / Ctrl+E** | Início / fim da linha |
| **Ctrl+D** | Terminar sessão (logout) |
| `!!` | Repetir o último comando (ex.: `sudo !!`) |