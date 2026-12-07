# Linux: Almacenamiento, Tareas, Firewall y Parches (versión corta)

## 1. Discos y particiones

- Los discos aparecen como `/dev/sda`, `/dev/vdb`, `/dev/nvme0n1`. Las particiones llevan número: `sda1`, `nvme0n1p1`.
- **MBR**: máx. 2 TB, 4 particiones primarias. **GPT**: discos grandes, 128 particiones, es lo moderno (UEFI).

```bash
lsblk                      # ver discos y particiones
sudo fdisk /dev/sdb        # particionar (n = nueva, w = guardar)
sudo parted /dev/sdb print # alternativa, mejor para GPT
```

**fdisk paso a paso** (dentro de `sudo fdisk /dev/sdb`):

| Tecla | Acción |
|---|---|
| `g` | Crear tabla GPT nueva (`o` para MBR) |
| `n` | Nueva partición: Enter, Enter, y en el último `+5G` para el tamaño |
| `t` | Cambiar tipo (`L` lista los tipos; ej. "Linux LVM" si va a usarse con LVM) |
| `p` | Ver cómo quedó antes de guardar |
| `w` | **Guardar y salir** (hasta acá no se escribió nada; `q` sale sin guardar) |

Después: `sudo partprobe` (el kernel relee la tabla) y se formatea con `mkfs`.

## 2. LVM (Logical Volume Manager)

Capa intermedia entre discos y filesystems. Permite **crecer volúmenes sin reformatear**.

```
Disco físico → PV (Physical Volume) → VG (Volume Group) → LV (Logical Volume) → filesystem
```

| Comando | Qué hace |
|---|---|
| `pvcreate /dev/sdb` | Marca el disco como PV |
| `vgcreate vg_datos /dev/sdb` | Crea el pool (VG) con ese PV |
| `lvcreate -n lv_web -L 5G vg_datos` | Crea un volumen de 5 GB dentro del pool |
| `vgextend vg_datos /dev/sdc` | Suma otro disco al pool |
| `lvextend -L +3G -r /dev/vg_datos/lv_web` | Agranda el LV (`-r` agranda también el filesystem) |
| `pvs` / `vgs` / `lvs` | Ver estado |

## 3. ext4 vs XFS

| | ext4 | XFS |
|---|---|---|
| Crecer en caliente | Sí (`resize2fs`) | Sí (`xfs_growfs`) |
| Achicar | Sí (desmontado) | **No** |
| Uso típico | General, Debian/Ubuntu | Archivos grandes, RHEL/Rocky |
| Crear | `mkfs.ext4 /dev/...` | `mkfs.xfs /dev/...` |

## 4. fstab y montajes

- Montar a mano (se pierde al reiniciar): `mount /dev/vg_datos/lv_web /datos`
- Permanente: línea en `/etc/fstab`:

```
# dispositivo            punto   tipo  opciones       dump fsck
/dev/vg_datos/lv_web     /datos  ext4  defaults,nofail  0    2
```

- Las 6 columnas: **dispositivo · punto de montaje · tipo de filesystem · opciones · dump · fsck**.
  - `dump`: casi siempre `0` (backup con la herramienta `dump`, ya no se usa).
  - `fsck`: orden de revisión al arrancar. `1` = la raíz `/`, `2` = los demás discos, `0` = no revisar (XFS usa `0`).
- Mejor usar `UUID=` (se ve con `blkid`) porque los nombres `/dev/sdX` pueden cambiar.
- `nofail`: si el disco falta, el sistema igual arranca.
- **Siempre probar** antes de reiniciar: `sudo mount -a` (si da error, corregir; un fstab roto puede impedir el arranque).

## 5. cron y timers de systemd

**cron**: simple y clásico. Se edita con `crontab -e`.

```
# min hora díaMes mes díaSemana  comando
30 2 * * *   /usr/local/bin/backup.sh     # todos los días 02:30
```

Los 5 campos, en orden: **minuto (0-59) · hora (0-23) · día del mes (1-31) · mes (1-12) · día de la semana (0-7, domingo = 0 o 7)**. `*` = "cualquiera".

```
*/5 * * * *   comando     # cada 5 minutos
0 3 * * 1     comando     # lunes a las 03:00
```

**timers de systemd**: reemplazo moderno. Dos archivos con **el mismo nombre base**: `.service` (qué ejecutar) y `.timer` (cuándo). Sin el `.service`, el timer no hace nada.

```ini
# /etc/systemd/system/backup.service
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

```ini
# /etc/systemd/system/backup.timer
[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true        # si el equipo estaba apagado, ejecuta al prender

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable --now backup.timer
systemctl list-timers
```

Ventajas del timer: logs en `journalctl`, dependencias, `Persistent`. Cron es más rápido de escribir.

## 6. firewalld y nftables

- **nftables**: el motor real del firewall en el kernel (reemplaza a iptables).
- **firewalld**: capa de administración encima (RHEL/Rocky/Fedora). Trabaja con **zonas** (`public`, `internal`, etc.) y servicios.

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

**Zonas:** son perfiles de confianza que se asignan a cada interfaz de red. Cada zona tiene su propia lista de servicios permitidos.

| Zona | Uso |
|---|---|
| `public` | Por defecto; redes no confiables, solo se permite lo que agregues |
| `internal` / `home` | Redes propias, más permisivas |
| `drop` | Descarta todo lo entrante sin responder |

```bash
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --set-default-zone=public
sudo firewall-cmd --permanent --zone=internal --change-interface=eth1   # interfaz → zona
```

> **No usar los dos a la vez:** firewalld ya administra nftables por debajo. Si escribís reglas nftables a mano mientras firewalld está activo, se pisan y se generan conflictos. **Se elige uno.** (En el Lab 2 hay dos opciones, no son pasos seguidos.)

> Regla de oro: **todo lo que no está permitido, se bloquea** (política por defecto "drop").

## 7. Actualizaciones y parches

| | Debian/Ubuntu | RHEL/Rocky/Fedora |
|---|---|---|
| Actualizar índice | `apt update` | (automático) |
| Aplicar updates | `apt upgrade` | `dnf upgrade` |
| Solo seguridad | `unattended-upgrades` | `dnf upgrade --security` |

- Cambios de **kernel** requieren reiniciar. En RHEL: `needs-restarting -r` avisa si hace falta.
- Buena práctica: probar en un entorno de prueba, tener snapshot/backup, y automatizar solo parches de seguridad.

---

## LAB 1: Armar un volumen LVM y ampliarlo en caliente

> Se asume `/dev/sdb` (disco inicial) y `/dev/sdc` (disco extra). Verificar con `lsblk`.

```bash
# 1) Crear PV, VG y LV
sudo pvcreate /dev/sdb
sudo vgcreate vg_datos /dev/sdb
sudo lvcreate -n lv_web -L 5G vg_datos

# 2) Filesystem y montaje
sudo mkfs.ext4 /dev/vg_datos/lv_web
sudo mkdir /datos
sudo mount /dev/vg_datos/lv_web /datos

# 3) Hacerlo permanente
echo '/dev/vg_datos/lv_web /datos ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a          # prueba: no debe dar error

# 4) AMPLIAR EN CALIENTE (sin desmontar)
sudo pvcreate /dev/sdc
sudo vgextend vg_datos /dev/sdc               # el pool ahora tiene más espacio
sudo lvextend -L +3G -r /dev/vg_datos/lv_web  # +3 GB y agranda el filesystem
df -h /datos                                  # verificar: ahora ~8 GB
```

**Qué pasó:** el LV es un "pedazo" del pool. Al sumar un disco al pool, hay espacio libre; `lvextend` toma un pedazo más grande y `-r` hace que ext4 use ese espacio nuevo. Todo con el volumen montado y en uso.

Con XFS sería igual, pero el crecimiento lo hace `xfs_growfs /datos` (el `-r` también lo resuelve solo).

---

## LAB 2: Firewall con reglas mínimas (explicado)

**Objetivo:** servidor que solo acepta **SSH (22)** y **web (80/443)**; todo lo demás bloqueado.

### Opción A: firewalld

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --permanent --add-service=ssh      # permite 22
sudo firewall-cmd --permanent --add-service=http     # permite 80
sudo firewall-cmd --permanent --add-service=https    # permite 443
sudo firewall-cmd --reload                           # aplica lo permanente
sudo firewall-cmd --list-all                         # verificar
```

- `--permanent`: guarda la regla para después de reiniciar (sin esto, es temporal).
- `--reload`: carga las reglas permanentes al firewall activo.
- La zona `public` ya bloquea todo lo entrante que no esté listado.
- Para restringir SSH a una sola IP (opcional):
  `firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.10" service name="ssh" accept'` y quitar el servicio `ssh` general.

### Opción B: nftables directo

```nft
# Debian/Ubuntu: /etc/nftables.conf
# RHEL/Rocky:    /etc/sysconfig/nftables.conf
table inet filtro {
  chain input {
    type filter hook input priority 0; policy drop;   # 1

    ct state established,related accept               # 2
    iif lo accept                                     # 3
    tcp dport 22 accept                               # 4
    tcp dport { 80, 443 } accept                      # 5
  }
}
```

```bash
sudo nft -f /etc/nftables.conf     # (usar la ruta de tu distro)
sudo systemctl enable --now nftables
sudo nft list ruleset
```

**Explicación línea por línea:**

1. `policy drop`: si ningún paso siguiente lo permite, el paquete se descarta. Es la base de la seguridad.
2. `established,related`: deja pasar las **respuestas** a conexiones que ya salieron del servidor (si no, ni `apt update` funcionaría).
3. `iif lo`: permite el tráfico interno (localhost); muchos servicios lo necesitan.
4. Puerto 22: SSH, para poder administrar el servidor.
5. Puertos 80 y 443: web.

> ⚠️ **Cuidado:** si trabajás por SSH, asegurate de permitir el 22 **antes** de aplicar `policy drop`, o te dejás afuera del servidor.
