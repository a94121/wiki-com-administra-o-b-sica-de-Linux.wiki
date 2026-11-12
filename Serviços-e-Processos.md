# 6. Serviços e Processos

## 6.1 systemd e systemctl

O **systemd** é o sistema de arranque e gestor de serviços na maioria das distribuições atuais. Os serviços são **unidades** (`nginx.service`, `ssh.service`, …).

```bash
systemctl status ssh            # estado (ativo, PID, últimas linhas de registo)
sudo systemctl start nginx      # iniciar
sudo systemctl stop nginx       # parar
sudo systemctl restart nginx    # reiniciar
sudo systemctl reload nginx     # recarregar configuração sem parar
sudo systemctl enable nginx     # arrancar automaticamente no boot
sudo systemctl disable nginx    # não arrancar no boot
sudo systemctl enable --now nginx   # ativar e iniciar já
systemctl is-active nginx
systemctl is-enabled nginx
systemctl list-units --type=service           # serviços carregados
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service      # todos e se estão ativos no boot
systemctl --failed                            # serviços com erro
sudo systemctl mask servico     # impedir totalmente que arranque
sudo systemctl unmask servico
```

> Nota: o serviço SSH chama-se `ssh` em Debian/Ubuntu e `sshd` em Fedora/RHEL.

## 6.2 Criar um serviço próprio

Ficheiro `/etc/systemd/system/minhaapp.service`:

```ini
[Unit]
Description=A minha aplicação
After=network.target

[Service]
Type=simple
User=servico-app
WorkingDirectory=/opt/minhaapp
ExecStart=/opt/minhaapp/iniciar.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload        # obrigatório após criar/alterar unidades
sudo systemctl enable --now minhaapp
systemctl status minhaapp
```

## 6.3 Estados do sistema (targets)

```bash
systemctl get-default                       # graphical.target ou multi-user.target
sudo systemctl set-default multi-user.target    # arrancar só em modo texto
sudo systemctl set-default graphical.target     # arrancar com ambiente gráfico
sudo systemctl reboot
sudo systemctl poweroff
sudo shutdown -r +5 "Reinício em 5 minutos"     # reinício agendado
sudo shutdown -c                                # cancelar
```

## 6.4 Ver processos

```bash
ps aux                      # todos os processos
ps aux --sort=-%mem | head  # os que gastam mais memória
ps -ef --forest             # árvore de processos
pgrep -a nginx              # PID e comando dos processos "nginx"
pstree -p                   # árvore com PIDs
top                         # monitor em tempo real (q para sair)
htop                        # versão melhorada (sudo apt install htop)
```

Teclas úteis no `top`: **M** ordenar por memória · **P** por CPU · **k** terminar processo · **1** mostrar cada CPU.

## 6.5 Terminar processos

```bash
kill 1234               # pede ao processo para terminar (SIGTERM, 15)
kill -9 1234            # força a terminação (SIGKILL) — último recurso
kill -HUP 1234          # pede para recarregar configuração
pkill nginx             # por nome
pkill -u ana            # todos os processos de um utilizador
killall firefox         # todos com esse nome
```

| Sinal | Número | Efeito |
|---|---|---|
| SIGHUP | 1 | Recarregar / terminal fechado |
| SIGINT | 2 | Interromper (Ctrl+C) |
| SIGKILL | 9 | Terminar imediatamente (não pode ser ignorado) |
| SIGTERM | 15 | Terminar de forma ordenada (por omissão) |
| SIGSTOP | 19 | Suspender |

## 6.6 Prioridades e segundo plano

```bash
nice -n 10 tarefa_pesada        # iniciar com prioridade mais baixa (-20 a 19)
sudo renice -n 5 -p 1234        # alterar prioridade de um processo
comando &                       # executar em segundo plano
jobs                            # tarefas da sessão
fg %1                           # trazer para primeiro plano
bg %1                           # continuar em segundo plano (após Ctrl+Z)
nohup ./script.sh &             # continua mesmo depois de sair da sessão
```

Para trabalhos longos via SSH, use **`tmux`** ou **`screen`**: a sessão continua mesmo que a ligação caia (`tmux` → `Ctrl+B d` para sair, `tmux attach` para voltar).