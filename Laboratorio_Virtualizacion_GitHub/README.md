# Laboratorio de virtualización y administración de sistemas

Laboratorio práctico colaborativo realizado en diciembre de 2026 para instalar, configurar, administrar y verificar tres sistemas operativos en Oracle VirtualBox: Windows 10 Pro, Kali Linux y Ubuntu Server.

**Mi participación:** implementación y configuración técnica de las máquinas virtuales, validación de servicios y resolución de incidencias. La documentación fue revisada de forma colaborativa.

## Objetivos

- Crear un entorno virtual que permita practicar sin modificar las particiones del equipo anfitrión.
- Administrar Windows y Linux, sus recursos, usuarios y permisos.
- Configurar redes NAT y Host-only; verificar direccionamiento y conectividad.
- Operar un servidor Linux con SSH, Apache2 y firewall UFW.
- Aplicar procedimientos de diagnóstico y documentar resultados verificables.

## Arquitectura del laboratorio

```mermaid
flowchart TD
    Internet["Internet"]
    Host["Equipo anfitrión Windows"]
    NAT["VirtualBox NAT<br/>Acceso a Internet"]
    HO["Host-only<br/>192.168.56.0/24"]
    Kali["Kali Linux<br/>NAT"]
    Win["Windows 10 Pro<br/>NAT"]
    Ubuntu["Ubuntu Server<br/>NAT + Host-only<br/>192.168.56.10"]
    Internet --- NAT
    NAT --- Kali
    NAT --- Win
    NAT --- Ubuntu
    Host --- HO
    HO --- Ubuntu
    Host <-->|SSH TCP 22 / HTTP TCP 80| Ubuntu
```

Cada máquina utiliza su adaptador NAT de VirtualBox; no se da por hecho que las tres VMs puedan comunicarse entre sí por NAT. La red Host-only adicional permite la comunicación local entre el anfitrión y Ubuntu Server sin exponer los servicios directamente a la red externa.

## Recursos configurados

| Máquina virtual | RAM | vCPU | Disco VDI | Adaptadores |
| --- | ---: | ---: | ---: | --- |
| Kali Linux | 6 GB | 4 | 50 GB, dinámico | NAT |
| Windows 10 Pro | 8 GB | 4 | 64 GB, dinámico | NAT |
| Ubuntu Server | 4 GB | 4 | 40 GB, dinámico | NAT + Host-only |

Los recursos corresponden a la configuración final registrada en el laboratorio. Pueden ajustarse al hardware disponible cuando se reproduzca el entorno.

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Hipervisor | Oracle VirtualBox |
| Sistemas | Windows 10 Pro, Kali Linux, Ubuntu Server |
| Redes | TCP/IP, NAT, Host-only, DHCP, DNS, Netplan |
| Administración | Bash, CMD, PowerShell, APT, systemctl |
| Seguridad | Usuarios y grupos, sudo, chmod, chown, UFW |
| Servicios | OpenSSH, Apache2, HTTP |

## Resultados registrados

- Instalación e inicio de sesión de los tres sistemas operativos.
- Comprobación de CPU, memoria, almacenamiento y interfaces de red.
- Verificación de conectividad y resolución DNS en Windows y Linux.
- Administración de cuentas estándar y administrativas.
- Validación de IP estática para Ubuntu Server en la interfaz Host-only.
- Conexión SSH desde el anfitrión y acceso HTTP a una página personalizada en Apache2.
- Firewall UFW activo con acceso a SSH y HTTP limitado a la subred del laboratorio.
- Diagnóstico de un tiempo de espera de SSH y verificación posterior mediante ping, prueba TCP y revisión de servicios. No se determinó con certeza la causa inicial.

El laboratorio es una práctica de administración de sistemas y soporte TI; no constituye una implementación en producción ni una prueba de penetración. La revisión de Windows Update fue parcial. El acceso web se comprobó por HTTP local, no por HTTPS.

## Documentación

1. [Configuración y topología](docs/01-arquitectura.md)
2. [Guía de implementación](docs/02-implementacion.md)
3. [Pruebas y resolución de incidencias](docs/03-verificacion.md)
4. [Ejemplo de configuración Netplan](configs/netplan/99-laboratorio.yaml)
5. [Registro y guía de evidencias](evidencias/README.md)

Las guías sintetizan los procedimientos del laboratorio e incluyen ejemplos reproducibles; las evidencias descritas corresponden al informe original. No se incluyen capturas originales, contraseñas, nombres de usuarios de terceros, archivos de máquinas virtuales ni imágenes ISO.

## Reproducción

Prepara un anfitrión con virtualización habilitada, Oracle VirtualBox y medios de instalación obtenidos de los proveedores oficiales. Sigue la guía de implementación utilizando exclusivamente discos virtuales y cuentas propias. Comprueba los nombres de las interfaces y rutas antes de aplicar las configuraciones.

## Competencias demostradas

Virtualización, instalación y configuración de sistemas operativos, administración de usuarios y permisos, redes TCP/IP, gestión de servicios Linux, soporte remoto, firewall y diagnóstico de incidencias.
