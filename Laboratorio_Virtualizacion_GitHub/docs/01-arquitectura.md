# 01. Arquitectura y configuración

## Configuración del hipervisor

El laboratorio se realizó en Oracle VirtualBox con almacenamiento VDI de asignación dinámica. Antes de crear las máquinas se revisó la disponibilidad de CPU, RAM y virtualización en el anfitrión. Se asignaron 4 vCPU a cada invitado, conservando recursos para el equipo físico.

| Sistema | Memoria asignada | Disco | Esquema observado |
| --- | ---: | ---: | --- |
| Kali Linux | 6144 MB | 50 GB | ext4 y swap |
| Windows 10 Pro | 8192 MB | 64 GB | Partición reservada y NTFS |
| Ubuntu Server | 4096 MB | 40 GB | ext4; instalación sin LVM |

Los discos son virtuales, no particiones físicas del anfitrión. Las versiones exactas y valores pueden variar al repetir la práctica.

## Red

| Interfaz / segmento | Finalidad | Configuración del laboratorio |
| --- | --- | --- |
| NAT | Acceso a Internet | DHCP de NAT; puerta de enlace predeterminada del invitado |
| Host-only del anfitrión | Comunicación local con el servidor | 192.168.56.1/24 |
| Host-only de Ubuntu Server | SSH y HTTP local | IP fija 192.168.56.10/24; sin segunda puerta de enlace |
| DHCP de Host-only | Asignación de direcciones | Deshabilitado; se utilizó dirección fija |

En Ubuntu Server se observaron enp0s3 para NAT y enp0s8 para Host-only. No se deben copiar estos nombres sin verificarlos en cada instalación. No se configuraron reenvíos de puertos NAT hacia Internet.

```text
Anfitrión Windows (192.168.56.1)
              |
        Red Host-only
       192.168.56.0/24
              |
Ubuntu Server (192.168.56.10)
  | SSH: 22/TCP | HTTP: 80/TCP |
              |
           NAT (DHCP)
              |
           Internet
```

Kali y Windows 10 tenían NAT para la conectividad externa. La comunicación directa entre todas las VMs no fue un objetivo comprobado.

## Servicios Linux

| Servicio | Uso | Acceso |
| --- | --- | --- |
| OpenSSH | Administración remota por consola | TCP 22, red Host-only |
| Apache2 | Servir página web personalizada | TCP 80, red Host-only |
| UFW | Control de tráfico entrante | Denegar por defecto; permitir SSH/HTTP desde Host-only |

El servidor mantuvo la salida a Internet por NAT. El acceso HTTP no implica TLS y el servidor no se diseñó para producción.
