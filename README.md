# Linux: Almacenamiento, Tareas, Firewall y Parches
 
> Cada tema sigue el mismo orden: **el problema** que existe → **la idea** que lo resuelve → **cómo se usa**.
 
---
 
## 0. Mapa general: de un disco a un archivo que podés abrir
 
Un disco es solo una tira enorme de bytes sin ningún orden. Para poder guardar archivos hay que hacer tres cosas, en este orden:
 
```
Disco → (1) Particiones → (2) Filesystem → (3) Montaje → carpeta usable
        "dividirlo"       "darle estructura"  "conectarlo al sistema"
```
 
Después, dos temas extra:
- **LVM** (sección 4): una forma más flexible de manejar el espacio entre el disco y el filesystem.
- **cron/timers, firewall y parches** (secciones 5, 6, 7): mantenimiento y seguridad de un servidor.
 
---
 
## 1. Discos y particiones
 
**El problema:** un disco entero es una sola masa. Si querés separar el sistema de tus datos, o instalar dos sistemas, necesitás dividirlo en zonas independientes.
 
**La idea:** una **partición** es una zona del disco con inicio y fin. Cada una se trata como si fuera un disco aparte. El disco guarda al principio una **tabla de particiones**: un índice que dice "la partición 1 va de acá a acá, la 2 de acá a acá".
 
| Tipo de tabla | Límites | Cuándo |
|---|---|---|
| **MBR** (viejo) | Discos hasta 2 TB, 4 particiones primarias | Equipos antiguos (BIOS) |
| **GPT** (moderno) | Discos enormes, 128 particiones | Todo lo actual (UEFI) |
 
**Cómo se llaman:** Linux nombra cada dispositivo con un archivo en `/dev`:
- `sda`, `sdb`, `sdc`: discos (a, b, c = orden en que se detectan)
- `sda1`, `sda2`: particiones de `sda`
- `nvme0n1p1`: partición 1 de un disco NVMe (el `p` separa porque el nombre ya termina en número)
 
**Ejemplo real** (un `lsblk` típico de Ubuntu Server en VirtualBox):
```
sda      25G  disk
├─sda1    1M  part          ← pequeña, la usa GRUB para arrancar
└─sda2   25G  part  /       ← todo el sistema
```
 
**Cómo se usa:**
```bash
lsblk                       # ver discos y particiones
sudo fdisk /dev/sdb         # particionar
```
 
Dentro de `fdisk` (no escribe nada en el disco hasta que pongas `w`):
 
| Tecla | Acción |
|---|---|
| `g` | Crear tabla GPT nueva (`o` para MBR) |
| `n` | Nueva partición: Enter, Enter, y en el final `+5G` para el tamaño |
| `t` | Cambiar el tipo (`L` lista los tipos; por ejemplo "Linux LVM") |
| `p` | Ver cómo quedó |
| `w` | **Guardar y salir** (`q` = salir sin guardar) |
 
Luego `sudo partprobe` para que el kernel relea la tabla.
 
---
 
## 2. Filesystems: ext4 y XFS
 
**El problema:** una partición recién creada sigue siendo bytes sueltos. Para guardar "informe.txt" el sistema necesita saber: ¿dónde empieza el archivo? ¿cuánto pesa? ¿quién es el dueño? ¿qué bloques están libres? Sin un orden, no se puede encontrar nada.
 
**La idea:** un **filesystem** (sistema de archivos) es esa estructura: un índice de nombres, tamaños, permisos y ubicaciones, más un registro de qué espacio está libre. **Formatear** (`mkfs`) es escribir esa estructura vacía en la partición.
 
Los dos filesystems más usados traen un **journal** (diario): antes de modificar algo, anotan lo que van a hacer. Si se corta la luz a mitad de una escritura, al reiniciar leen el diario y dejan todo consistente, sin corromper datos.
 
| | ext4 | XFS |
|---|---|---|
| Carácter | Versátil, el estándar de Debian/Ubuntu | Pensado para archivos y volúmenes muy grandes, estándar de RHEL/Rocky |
| Agrandar | Sí, **en caliente** (`resize2fs`) | Sí, **en caliente** (`xfs_growfs`) |
| Achicar | Sí, pero desmontado | **No se puede** |
| Formatear | `mkfs.ext4 /dev/sdb1` | `mkfs.xfs /dev/sdb1` |
 
> Regla práctica: no es que uno sea "mejor". XFS no se puede achicar, así que si pensás que vas a necesitar reducir, usá ext4.
 
---
 
## 3. Montaje y fstab
 
**El problema:** en Windows cada disco tiene su letra (C:, D:). En Linux no existen las letras: hay **un solo árbol de carpetas** que empieza en `/`. ¿Cómo aparece entonces el contenido de un disco nuevo?
 
**La idea:** **montar** es conectar un filesystem a una carpeta existente (el **punto de montaje**). Después de montar `/dev/sdb1` en `/datos`, todo lo que guardes en `/datos` va a ese disco.
 
```bash
sudo mkdir /datos
sudo mount /dev/sdb1 /datos     # conectar
df -h /datos                    # verificar espacio
sudo umount /datos              # desconectar
```
 
**El problema nuevo:** `mount` vive en la memoria. Al reiniciar, la conexión se pierde.
 
**La idea:** el archivo **`/etc/fstab`** es una lista de montajes que el sistema lee al arrancar y conecta solo. Cada línea tiene 6 columnas:
 
```
# dispositivo          punto    tipo   opciones        dump fsck
/dev/vg_datos/lv_web   /datos   ext4   defaults,nofail  0    2
```
 
| Columna | Qué es |
|---|---|
| dispositivo | Qué montar. Mejor con `UUID=...` (ver con `blkid`), porque `/dev/sdb` puede cambiar de nombre entre reinicios |
| punto | Carpeta de destino |
| tipo | ext4, xfs, etc. |
| opciones | `defaults` = normal; `nofail` = si el disco no está, el sistema arranca igual |
| dump | Casi siempre `0` (obsoleto) |
| fsck | Orden de revisión al arrancar: `1` = raíz `/`, `2` = otros discos, `0` = no revisar (XFS usa `0`) |
 
> **Siempre probar** con `sudo mount -a` antes de reiniciar. Si hay un error, lo ves ahí. Un fstab roto puede impedir que el servidor arranque.
 
---
 
## 4. LVM (Logical Volume Manager)
 
**El problema:** una partición tiene tamaño fijo. Si `/datos` se llena, para agrandarla tenés que mover otra partición, apagar el servicio o copiar todo a un disco más grande. Tampoco podés usar el espacio de dos discos como si fuera uno.
 
**La idea:** poner una capa intermedia. En vez de usar los discos directamente, los juntás en un **pozo común de espacio** y de ahí cortás "volúmenes" del tamaño que quieras. Si falta lugar, sumás otro disco al pozo y estirás el volumen. Una analogía de agua:
 
| Concepto LVM | Analogía | Qué es |
|---|---|---|
| **PV** (Physical Volume) | Un bidón | Un disco (o partición) entregado a LVM |
| **VG** (Volume Group) | El tanque | El pozo que reúne todos los PV |
| **LV** (Logical Volume) | Una botella | Un volumen cortado del tanque; acá va el filesystem |
 
```
sdb ─┐
     ├─► VG vg_datos ─► LV lv_web ─► filesystem ext4 ─► /datos
sdc ─┘   (pool de 10 GB)  (5 GB, estirable)
```
 
**Comandos:**
 
| Comando | Qué hace |
|---|---|
| `pvcreate /dev/sdb` | Convierte el disco en un PV |
| `vgcreate vg_datos /dev/sdb` | Crea el tanque con ese PV |
| `lvcreate -n lv_web -L 5G vg_datos` | Corta un volumen de 5 GB del tanque |
| `vgextend vg_datos /dev/sdc` | Suma otro disco al tanque |
| `lvextend -L +3G -r /dev/vg_datos/lv_web` | Agranda el volumen 3 GB. `-r` también agranda el filesystem |
| `pvs` · `vgs` · `lvs` | Ver el estado de cada capa |
 
> Sin `-r`, el volumen crece pero el filesystem sigue con el tamaño viejo, y no ves el espacio nuevo.
 
---
 
## 5. Tareas programadas: cron y timers de systemd
 
**El problema:** hay tareas que se repiten (un backup todas las noches, limpiar logs). No querés que una persona las ejecute a mano.
 
**La idea:** un servicio del sistema mira el reloj y ejecuta el comando a la hora indicada. Hay dos herramientas para eso.
 
### cron (el clásico)
Se edita con `crontab -e`. Cada línea tiene 5 campos de tiempo + el comando:
 
```
# min hora díaMes mes díaSemana  comando
30   2    *      *   *          /usr/local/bin/backup.sh    ← todos los días a las 02:30
```
 
Rangos: minuto (0-59), hora (0-23), día del mes (1-31), mes (1-12), día de la semana (0-7, domingo = 0 o 7). `*` significa "cualquiera".
 
```
*/5 * * * *   comando    # cada 5 minutos
0 3 * * 1     comando    # lunes a las 03:00
```
 
### Timers de systemd (el moderno)
Separa **qué** ejecutar de **cuándo**, en dos archivos con el mismo nombre base:
 
```ini
# /etc/systemd/system/backup.service   ← el QUÉ
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```
```ini
# /etc/systemd/system/backup.timer     ← el CUÁNDO
[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true      # si el equipo estaba apagado a esa hora, lo ejecuta al prender
 
[Install]
WantedBy=timers.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
systemctl list-timers            # ver próximos disparos
journalctl -u backup.service     # ver logs de la tarea
```
 
| | cron | timer |
|---|---|---|
| Escribirlo | Una línea, rápido | Dos archivos |
| Si el equipo estaba apagado | La tarea se pierde | `Persistent=true` la recupera |
| Logs | Hay que redirigirlos a mano | Automáticos en `journalctl` |
 
---
 
## 6. Firewall: nftables y firewalld
 
**El problema:** un servidor tiene programas escuchando en **puertos** (un puerto es como una puerta numerada: SSH usa el 22, web usa 80/443, una base de datos el 5432). Si todas las puertas están abiertas a internet, cualquiera puede probar entrar por cualquiera, incluso por servicios que no querías exponer.
 
**La idea:** un **firewall** es un filtro que revisa cada paquete de red que llega y decide: ¿lo dejo pasar o lo descarto? La estrategia segura es **bloquear todo por defecto y abrir solo lo necesario**.
 
**Quién hace qué:**
- **nftables**: el filtro real, dentro del kernel (reemplaza al viejo iptables).
- **firewalld**: un administrador cómodo encima de nftables. En vez de escribir reglas de bajo nivel, trabajás con **servicios** ("permitir http") y **zonas**.
- **ufw**: otro administrador simple, el que trae Ubuntu.
 
> **Se usa uno solo, nunca varios a la vez.** Todos escriben reglas sobre el mismo filtro y se pisan entre sí.
 
### Zonas en firewalld
Una zona es un perfil de confianza asignado a una interfaz de red. Cada zona tiene su propia lista de servicios permitidos.
 
| Zona | Uso |
|---|---|
| `public` | Por defecto. Red no confiable: solo pasa lo que habilites |
| `internal` / `home` | Redes propias, más permisivas |
| `drop` | Descarta todo lo entrante sin responder |
 
```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --zone=internal --change-interface=eth1
```
 
---
 
## 7. Actualizaciones y parches
 
**El problema:** el software tiene errores, y algunos son vulnerabilidades que permiten atacar el servidor. Cuando se descubren, los desarrolladores publican un **parche** (una versión corregida). Un servidor sin parchar queda expuesto a fallas ya conocidas.
 
**La idea:** el **gestor de paquetes** (`apt`, `dnf`) consulta **repositorios** (servidores con las versiones oficiales) y descarga e instala las actualizaciones.
 
| | Debian/Ubuntu | RHEL/Rocky/Fedora |
|---|---|---|
| Refrescar la lista de versiones disponibles | `apt update` | (lo hace solo) |
| Instalar las actualizaciones | `apt upgrade` | `dnf upgrade` |
| Solo seguridad | `unattended-upgrades` | `dnf upgrade --security` |
 
> `apt update` **no instala nada**: solo actualiza la lista de qué hay disponible. Lo que instala es `apt upgrade`.
 
**¿Cuándo hay que reiniciar?** El **kernel** (el núcleo del sistema) vive cargado en memoria. Si se actualiza en disco, el equipo sigue usando el viejo hasta reiniciar. Se detecta con:
- Ubuntu: existe el archivo `/var/run/reboot-required`
- RHEL: `needs-restarting -r`
 
**Buenas prácticas:** probar primero en un entorno de prueba, tener backup o snapshot antes de actualizar, y automatizar solo los parches de seguridad.
 
---
 
# LAB 1: Armar un volumen LVM y ampliarlo en caliente
 
**Qué vas a lograr:** crear un volumen de 5 GB, usarlo, y agrandarlo a 8 GB **mientras está montado y en uso**, sumando un segundo disco.
 
**Preparación (VirtualBox):** apagá la VM → *Configuración → Almacenamiento* → agregá **dos discos nuevos** (por ejemplo 5 GB cada uno) → encendé y corré `lsblk`. Deberían aparecer `sdb` y `sdc` vacíos. **No toques `sda`**: es el sistema.
 
Si falta LVM: `sudo apt install lvm2`.
 
```bash
# 1) Crear las tres capas de LVM
sudo pvcreate /dev/sdb                      # el disco pasa a ser un PV
sudo vgcreate vg_datos /dev/sdb             # el tanque, con ese disco
sudo lvcreate -n lv_web -L 3G vg_datos      # una botella de 3 GB
 
# 2) Darle filesystem y conectarlo
sudo mkfs.ext4 /dev/vg_datos/lv_web         # estructura de archivos
sudo mkdir /datos
sudo mount /dev/vg_datos/lv_web /datos      # conectar a /datos
 
# 3) Que sobreviva al reinicio
echo '/dev/vg_datos/lv_web /datos ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a                               # prueba: no debe dar error
 
# 4) AMPLIAR EN CALIENTE (sin desmontar)
df -h /datos                                # anotá el tamaño actual (~3 GB)
sudo pvcreate /dev/sdc                      # segundo disco como PV
sudo vgextend vg_datos /dev/sdc             # el tanque ahora tiene más agua
sudo lvextend -L +4G -r /dev/vg_datos/lv_web   # botella +4 GB y filesystem también
df -h /datos                                # verificar: ahora ~7 GB
sudo vgs                                    # ver el espacio libre que queda en el tanque
```
 
**Qué pasó, paso a paso:** el volumen era un pedazo del tanque. Al sumar `sdc`, el tanque ganó espacio libre. `lvextend` tomó parte de ese espacio y agrandó el volumen, y `-r` le dijo a ext4 que usara el espacio nuevo. Todo con `/datos` montado y funcionando, sin copiar nada.
 
Con XFS es igual, pero el filesystem se agranda con `xfs_growfs /datos`.
 
---
 
# LAB 2: Firewall con reglas mínimas
 
**Objetivo:** que el servidor acepte solo **SSH (22)** y **web (80/443)**. Todo lo demás se descarta.
 
> ⚠️ **Antes de empezar:** si estás conectado por SSH, asegurate de permitir el 22 **antes** de bloquear el resto, o te quedás afuera del servidor.
 
**Elegí una opción** (no hagas las dos: ver sección 6).
 
### Opción A: firewalld
En Ubuntu primero hay que sacar `ufw` del medio:
 
```bash
sudo ufw disable
sudo apt install firewalld
sudo systemctl enable --now firewalld
 
sudo firewall-cmd --permanent --add-service=ssh     # abre el 22
sudo firewall-cmd --permanent --add-service=http    # abre el 80
sudo firewall-cmd --permanent --add-service=https   # abre el 443
sudo firewall-cmd --reload                          # aplica lo guardado
sudo firewall-cmd --list-all                        # verificar
```
 
- `--permanent`: guarda la regla para después de reiniciar. Sin esto es temporal.
- `--reload`: carga las reglas permanentes en el firewall activo.
- La zona `public` ya bloquea todo lo entrante que no esté en la lista: no hace falta una regla de "bloquear".
- Opcional: limitar SSH a una sola IP con una *rich rule* y quitar el servicio `ssh` general:
  `firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.10" service name="ssh" accept'`
 
### Opción B: nftables directo
En Ubuntu: `sudo ufw disable` y `sudo apt install nftables`.
 
```nft
# Ubuntu/Debian: /etc/nftables.conf     |  RHEL/Rocky: /etc/sysconfig/nftables.conf
table inet filtro {
  chain input {
    type filter hook input priority 0; policy drop;   # (1)
 
    ct state established,related accept               # (2)
    iif lo accept                                     # (3)
    tcp dport 22 accept                               # (4)
    tcp dport { 80, 443 } accept                      # (5)
  }
}
```
```bash
sudo nft -f /etc/nftables.conf        # cargar las reglas
sudo systemctl enable --now nftables  # que arranquen con el sistema
sudo nft list ruleset                 # verificar
```
 
**Qué hace cada línea:**
1. `policy drop`: todo paquete entrante que no coincida con una regla posterior **se descarta**. Es la base de la seguridad.
2. `established,related`: deja pasar las **respuestas** a conexiones que el propio servidor inició. Sin esto, ni `apt update` funcionaría, porque las respuestas serían bloqueadas.
3. `iif lo`: permite el tráfico interno (`localhost`). Muchos servicios se hablan entre sí por ahí.
4. Puerto 22: SSH, para poder administrar el servidor.
5. Puertos 80 y 443: web.
 
### Verificar que funciona
```bash
sudo ss -tlnp        # qué programas están escuchando en qué puertos
```
Si algo escucha en un puerto que **no** está permitido en el firewall, ese servicio queda inaccesible desde afuera (que es justo lo que se busca).
 
