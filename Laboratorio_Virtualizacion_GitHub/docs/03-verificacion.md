# 03. Validación y diagnóstico

Los resultados de esta página resumen las verificaciones registradas durante la práctica. Las pruebas se deben repetir en cada nuevo entorno. No se han vuelto a ejecutar al preparar este repositorio.

## Matriz de comprobación

| Verificación | Herramienta | Resultado registrado |
| --- | --- | --- |
| Inicio de los tres sistemas | Consola / escritorio | Inicio de sesión comprobado |
| CPU, RAM y almacenamiento | lscpu, free, lsblk, df, systeminfo | Recursos y discos verificados |
| Conectividad de Kali | ping y rutas | Conectividad IP y resolución DNS |
| Conectividad de Windows | ping, ipconfig, nslookup | Conectividad IP y DNS |
| Red Host-only de Ubuntu | ip y Netplan | IPv4 192.168.56.10/24; se conserva NAT |
| Acceso desde anfitrión | ping, Test-NetConnection | Respuestas ICMP y puerto SSH accesible |
| Usuarios y permisos Linux | id, getent, ls -ld | Cuentas diferenciadas y modo 750 |
| SSH | systemctl, ssh | Servicio activo y sesión remota abierta |
| Apache2 | systemctl y navegador | Servicio activo y página HTTP personalizada visible |
| UFW | ufw status verbose | Firewall activo; acceso SSH y HTTP limitado a Host-only |
| Actualizaciones de Windows | Windows Update | Revisión parcial, no instalación completa |

## Repetir pruebas desde Ubuntu Server

```bash
ip -br addr
ip route
ping -c 4 1.1.1.1
ping -c 4 ubuntu.com
ping -c 4 192.168.56.1
systemctl status ssh --no-pager
systemctl status apache2 --no-pager
sudo ufw status verbose
ss -lnt
```

## Repetir pruebas desde PowerShell del anfitrión

```powershell
ping 192.168.56.10
Test-NetConnection 192.168.56.10 -Port 22
Test-NetConnection 192.168.56.10 -Port 80
ssh labadmin@192.168.56.10
```

La cuenta `labadmin` es un ejemplo; usa la cuenta propia que hayas creado. Confirma la identidad del servidor al conectarte. Verifica HTTP con el navegador del anfitrión.

## Caso de diagnóstico: acceso SSH intermitente

**Síntoma registrado:** tras reiniciar el servidor, una conexión SSH agotó el tiempo de espera.

**Proceso de revisión:**

1. Confirmación del estado de las interfaces y la IP Host-only.
2. Revisión de Netplan y de la ruta predeterminada por NAT.
3. Comprobación del servicio OpenSSH y del puerto TCP 22.
4. Verificación de las reglas UFW.
5. Pruebas de ping y del puerto 22 desde PowerShell.
6. Nuevo intento SSH y comprobación del nombre del servidor y de la sesión.

**Resultado registrado:** la prueba ICMP posterior recibió cuatro respuestas sin pérdidas, la prueba TCP indicó conectividad y la sesión SSH se estableció.

La causa exacta del tiempo de espera inicial no se pudo demostrar. No se atribuye el incidente a un servicio concreto sin evidencia.

## Caso de diagnóstico: permisos de un directorio

Se detectó que se había creado el directorio del laboratorio en una ruta incorrecta. Se trasladó al directorio esperado y se comprobó que conservaba su propietario, grupo y permisos 750. Esto permitió diferenciar un error de ruta de un error de permisos.

Al repetir el proceso, verifica siempre ambas rutas y que el destino no exista antes de mover un directorio.

## Caso de diagnóstico: codificación HTTP

La página personalizada de Apache2 presentó inicialmente un problema visual con una palabra acentuada. Se comprobó la declaración UTF-8, se revisó el archivo desde SSH y se verificó nuevamente la página desde el navegador.

**Resultado registrado:** el archivo se identificó como HTML con codificación UTF-8 y el texto acentuado se mostró correctamente.
