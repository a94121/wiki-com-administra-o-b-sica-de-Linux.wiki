# 7. Discos e Armazenamento

## 7.1 Ver discos e espaço

```bash
lsblk                   # discos, partições e pontos de montagem
lsblk -f                # inclui sistema de ficheiros e UUID
sudo fdisk -l           # detalhes das tabelas de partições
blkid                   # UUID e tipo de cada partição
df -h                   # espaço usado/livre por sistema de ficheiros
df -i                   # inodes (pode faltar mesmo havendo espaço)
du -sh /var/log         # tamanho de um diretório
du -h --max-depth=1 / 2>/dev/null | sort -h   # o que ocupa mais na raiz
ncdu /                  # navegador interativo de espaço (sudo apt install ncdu)
```

Nomes de dispositivos: `/dev/sda`, `/dev/sdb` (SATA/USB/virtuais), `/dev/nvme0n1` (NVMe), `/dev/vda` (virtio). Partições: `/dev/sdb1`, `/dev/nvme0n1p1`.

## 7.2 Adicionar um disco novo (exemplo: `/dev/sdb`)

**1) Criar a partição** (GPT, uma partição a ocupar o disco todo):

```bash
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
```

Alternativa interativa: `sudo fdisk /dev/sdb` → `g` (GPT) → `n` (nova) → Enter ×3 → `w` (gravar).

**2) Formatar:**

```bash
sudo mkfs.ext4 -L dados /dev/sdb1       # ext4 (mais comum)
# sudo mkfs.xfs /dev/sdb1               # XFS (padrão em RHEL)
```

**3) Montar:**

```bash
sudo mkdir -p /mnt/dados
sudo mount /dev/sdb1 /mnt/dados
df -h /mnt/dados
```

**4) Montar automaticamente no arranque** — obter o UUID e acrescentar ao `/etc/fstab`:

```bash
sudo blkid /dev/sdb1
```

```
# <dispositivo>                            <ponto>      <tipo> <opções>  <dump> <pass>
UUID=1234abcd-....-....-....-............  /mnt/dados   ext4   defaults  0      2
```

```bash
sudo systemctl daemon-reload
sudo mount -a           # testa o fstab — se der erro, CORRIGIR antes de reiniciar
```

> ⚠️ Um erro no `/etc/fstab` pode impedir o arranque. Teste sempre com `mount -a`. Para discos amovíveis use a opção `nofail`.

## 7.3 Desmontar

```bash
sudo umount /mnt/dados
sudo lsof +f -- /mnt/dados      # se der "target is busy", ver quem está a usar
```

## 7.4 Memória swap

```bash
swapon --show
free -h

# Criar um ficheiro swap de 2 GB
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 7.5 LVM (gestão flexível de volumes)

O LVM permite juntar vários discos e aumentar volumes sem reformatar.

| Camada | Comando de criação | Ver |
|---|---|---|
| Volume físico (PV) | `pvcreate /dev/sdc` | `pvs` |
| Grupo de volumes (VG) | `vgcreate vg_dados /dev/sdc` | `vgs` |
| Volume lógico (LV) | `lvcreate -n lv_web -L 10G vg_dados` | `lvs` |

```bash
sudo pvcreate /dev/sdc
sudo vgcreate vg_dados /dev/sdc
sudo lvcreate -n lv_web -L 10G vg_dados
sudo mkfs.ext4 /dev/vg_dados/lv_web
sudo mount /dev/vg_dados/lv_web /srv/web

# Aumentar mais tarde (+5 GB) e redimensionar o sistema de ficheiros
sudo lvextend -r -L +5G /dev/vg_dados/lv_web
```

## 7.6 Verificar e reparar

```bash
sudo umount /dev/sdb1
sudo fsck -f /dev/sdb1          # verificar/reparar (NUNCA num sistema montado)
sudo smartctl -a /dev/sda       # saúde do disco (sudo apt install smartmontools)
```