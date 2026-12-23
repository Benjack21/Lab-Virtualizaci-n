# 02. Guía de implementación

Esta guía está orientada a una red virtual aislada. Los ejemplos de comandos utilizan cuentas de demostración y pueden requerir ajustes para la versión del sistema. No son un registro literal de todas las acciones realizadas. No se deben ejecutar sobre equipos de producción.

## 1. Preparar VirtualBox

1. Comprueba que el anfitrión tiene virtualización habilitada, recursos suficientes y almacenamiento disponible.
2. Descarga los instaladores de VirtualBox y las imágenes ISO de los sistemas desde sus respectivos proveedores oficiales.
3. Crea tres máquinas virtuales con los recursos descritos en [arquitectura](01-arquitectura.md).
4. Asigna un disco VDI dinámico independiente a cada VM; monta la ISO e instala el sistema en ese disco virtual.
5. Utiliza NAT como primer adaptador. Agrega Host-only como segundo adaptador únicamente a Ubuntu Server.
6. Al finalizar la instalación, comprueba que cada VM arranca desde su propio disco.

## 2. Kali Linux y Windows 10 Pro

### Kali Linux

Utiliza el instalador gráfico y selecciona el entorno de escritorio. Configura una cuenta propia, el nombre del equipo y el particionamiento del disco VDI. En el laboratorio se utilizó un esquema ext4 y swap sin LVM.

Comprobaciones y actualización desde la terminal:

```bash
cat /etc/os-release
hostnamectl
whoami
free -h
lscpu
lsblk
df -h
ip -br addr
ip route
ping -c 4 1.1.1.1
ping -c 4 kali.org
sudo apt update
```

En una VM de laboratorio, revisa la propuesta antes de una actualización completa con `sudo apt full-upgrade`; puede modificar dependencias o eliminar paquetes. No interpretes una captura de instalación de paquetes como evidencia de que todas las actualizaciones o reinicios terminaron.

### Windows 10 Pro

Instala Windows en el VDI, configura nombre de equipo y cuentas locales. Utiliza una licencia válida. Windows 10 fue utilizado en este entorno de práctica; no se recomienda desplegar versiones sin soporte para entornos operativos.

- Revisa versión del sistema con `winver`.
- Utiliza el Administrador de dispositivos para verificar los controladores.
- Crea una cuenta estándar y comprueba sus permisos.
- Revisa Windows Update y el firewall desde Configuración.
- Revisa el disco y sus particiones en Administración de discos.

Desde CMD:

```batch
hostname
whoami
systeminfo
ipconfig /all
ping 10.0.2.2
ping 1.1.1.1
nslookup microsoft.com
```

La dirección de la puerta de enlace puede variar. Verifícala con `ipconfig` antes de probarla.

## 3. Ubuntu Server

Instala Ubuntu Server desde su ISO en un disco virtual de 40 GB. Selecciona OpenSSH durante la instalación o instálalo después. Crea una cuenta administrativa propia. Comprueba versión, recursos y discos:

```bash
cat /etc/os-release
hostnamectl
whoami
lscpu
free -h
lsblk -f
df -hT
ip -br addr
ip route
sudo apt update
```

### Usuarios y permisos

Ejemplo reproducible con cuentas nuevas de demostración. Define contraseñas propias y no las publiques.

```bash
sudo adduser labadmin
sudo usermod -aG sudo labadmin
sudo adduser laboperador
id labadmin
id laboperador
getent group sudo
sudo mkdir -p /srv/laboratorio
sudo chown labadmin:labadmin /srv/laboratorio
sudo chmod 750 /srv/laboratorio
ls -ld /srv/laboratorio
```

El permiso 750 concede lectura, escritura y ejecución al propietario; lectura y ejecución al grupo; ningún acceso al resto. En un directorio, ejecución significa poder atravesarlo. El operador no recibe permiso sudo.

### Red estática Host-only

1. Desde el administrador de redes de VirtualBox, configura una red Host-only (en el ejemplo, 192.168.56.0/24 y anfitrión 192.168.56.1). Evita superponer redes ya existentes.
2. Mantén el adaptador NAT; habilita el segundo como Host-only. Deshabilita el DHCP del segmento Host-only si vas a utilizar una IP fija.
3. Desde la consola local de la VM, ejecuta `ip -br link` e `ip -br addr` para identificar interfaces, y `sudo netplan get` para revisar la configuración actual.
4. Adapta el [archivo Netplan](../configs/netplan/99-laboratorio.yaml) al nombre real de la segunda interfaz. No reemplaces la configuración NAT existente.
5. Crea el archivo adicional `/etc/netplan/99-laboratorio.yaml`, aplica permisos restrictivos y valídalo antes de confirmar los cambios.

```bash
sudo chmod 600 /etc/netplan/99-laboratorio.yaml
sudo netplan generate
sudo netplan try
ip -br addr
ip route
```

Confirma la configuración solo si ves la IP Host-only correcta y la ruta predeterminada sigue por NAT. Mantén acceso a la consola de la VM por si necesitas revertir cambios.

### Servicios y firewall

```bash
sudo apt update
sudo apt install openssh-server apache2 ufw
sudo systemctl enable --now ssh
sudo systemctl enable --now apache2
systemctl status ssh --no-pager
systemctl status apache2 --no-pager
```

Desde la consola local (no únicamente desde una sesión remota), revisa las reglas existentes y adapta la subred si es distinta:

```bash
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.56.0/24 to any port 80 proto tcp
sudo ufw enable
sudo ufw status verbose
```

No abras todos los puertos, no cambies las políticas de un equipo de producción y no configures reenvío de puertos en el router. Para una prueba de laboratorio, el acceso local a la subred es suficiente.

### Página HTTP

Edita la página inicial de Apache2, usando contenido propio y codificación UTF-8. Hazlo únicamente en el servidor dedicado a esta práctica:

```bash
sudo nano /var/www/html/index.html
file -bi /var/www/html/index.html
```

Ejemplo:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Laboratorio de virtualización</title>
</head>
<body>
  <h1>Servidor Apache en Ubuntu Server</h1>
  <p>Prueba de conectividad HTTP desde la red Host-only.</p>
</body>
</html>
```

Desde el navegador del anfitrión visita `http://192.168.56.10` y comprueba que carga la página. El objetivo es una prueba local HTTP, no un servicio público en Internet.

Continúa con el [plan de verificación](03-verificacion.md).
