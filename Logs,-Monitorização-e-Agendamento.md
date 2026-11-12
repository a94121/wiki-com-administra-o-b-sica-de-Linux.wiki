# 9. Logs, Monitorização e Agendamento

## 9.1 journalctl (registos do systemd)

```bash
journalctl                      # todos os registos (q para sair)
journalctl -e                   # saltar para o fim
journalctl -f                   # acompanhar em tempo real
journalctl -u ssh               # de um serviço
journalctl -u nginx --since "1 hour ago"
journalctl --since "2026-11-12 09:00" --until "2026-11-12 12:00"
journalctl -b                   # desde o último arranque
journalctl -b -1                # do arranque anterior
journalctl -p err               # só erros (emerg, alert, crit, err, warning…)
journalctl -k                   # mensagens do kernel (como dmesg)
journalctl --disk-usage
sudo journalctl --vacuum-time=14d   # apagar registos com mais de 14 dias
```

## 9.2 Ficheiros em /var/log

| Ficheiro | Conteúdo |
|---|---|
| `/var/log/syslog` (Debian) / `/var/log/messages` (RHEL) | Registo geral do sistema |
| `/var/log/auth.log` (Debian) / `/var/log/secure` (RHEL) | Autenticações, sudo, SSH |
| `/var/log/kern.log` | Kernel |
| `/var/log/dpkg.log` / `/var/log/dnf.log` | Instalação de pacotes |
| `/var/log/apt/history.log` | Histórico do apt |
| `/var/log/nginx/`, `/var/log/apache2/` | Servidores web |

```bash
sudo tail -f /var/log/auth.log
sudo grep "Failed password" /var/log/auth.log
sudo grep "sudo" /var/log/auth.log | tail
dmesg -T | tail                 # mensagens do kernel com data
last -n 20                      # últimos logins
lastb                           # tentativas falhadas (sudo)
```

A rotação (compressão e eliminação de registos antigos) é feita pelo **logrotate**, configurado em `/etc/logrotate.conf` e `/etc/logrotate.d/`.

## 9.3 Monitorização de recursos

```bash
uptime                  # carga média (1, 5, 15 min) — comparar com o nº de CPUs (nproc)
free -h                 # memória
df -h                   # disco
top / htop              # processos
vmstat 2                # CPU, memória, I/O a cada 2 s
iostat -x 2             # desempenho dos discos (pacote sysstat)
sudo iotop              # processos que mais escrevem/leem no disco
sudo nethogs            # tráfego de rede por processo
watch -n 2 df -h        # repetir um comando a cada 2 s
```

## 9.4 cron — tarefas agendadas

```bash
crontab -e          # editar as tarefas do utilizador atual
crontab -l          # listar
sudo crontab -e     # tarefas do root
crontab -r          # apagar todas (cuidado!)
```

**Formato:**

```
# ┌───── minuto (0-59)
# │ ┌───── hora (0-23)
# │ │ ┌───── dia do mês (1-31)
# │ │ │ ┌───── mês (1-12)
# │ │ │ │ ┌───── dia da semana (0-7, 0 e 7 = domingo)
# │ │ │ │ │
  * * * * *  comando
```

**Exemplos:**

| Expressão | Quando |
|---|---|
| `0 2 * * *` | Todos os dias às 02:00 |
| `*/15 * * * *` | A cada 15 minutos |
| `30 8 * * 1-5` | Dias úteis às 08:30 |
| `0 0 1 * *` | Dia 1 de cada mês à meia-noite |
| `0 3 * * 0` | Domingos às 03:00 |
| `@reboot` | Em cada arranque |

```
0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

> Use **caminhos absolutos** no cron (o `PATH` é mínimo) e redirecione a saída para um ficheiro de registo.

Também existem os diretórios `/etc/cron.daily/`, `/etc/cron.weekly/` e `/etc/cron.monthly/`: um script executável colocado lá corre com essa periodicidade.

**Tarefa única no futuro** com `at`:

```bash
sudo apt install at
echo "/usr/local/bin/backup.sh" | at 23:00
atq         # listar
atrm 3      # cancelar a tarefa 3
```

## 9.5 Timers do systemd (alternativa ao cron)

`/etc/systemd/system/backup.service`:

```ini
[Unit]
Description=Backup diário

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

`/etc/systemd/system/backup.timer`:

```ini
[Unit]
Description=Executa o backup todos os dias às 02:00

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
systemctl list-timers
```

`Persistent=true` executa a tarefa no arranque seguinte se o computador estava desligado à hora marcada.