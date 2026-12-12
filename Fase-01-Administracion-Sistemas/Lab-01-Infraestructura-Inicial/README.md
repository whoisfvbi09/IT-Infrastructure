# Lab 01 - Infraestructura inicial

## Objetivo

Preparar la infraestructura inicial de NovaTech mediante
máquinas virtuales que simulan un entorno empresarial.

## Herramientas utilizadas

- Oracle VirtualBox
- Windows Server 2022
- PowerShell
- Active Directory Domain Services
- DNS

## Configuración del servidor

 Nombre del equipo | NOVADC-01 
 Dirección IP | 192.168.10.10 
 Máscara de subred | 255.255.255.0 
 Puerta de enlace | 192.168.10.1 
 Dominio | ad.novatech.example 
 Roles instalados | AD DS y DNS 

## Verificación de la configuración

Para comprobar la configuración del servidor se han
utilizado los siguientes comandos de PowerShell:

- `hostname`: comprobar el nombre del servidor.
- `ipconfig /all`: consultar la configuración de red.
- `Get-WindowsFeature AD-Domain-Services,DNS`: verificar
  que los roles AD DS y DNS están instalados.
- `Get-ADDomain`: consultar la información del dominio.

## Evidencias

### 1. Entorno de virtualización

Máquinas virtuales creadas en VirtualBox para simular
la infraestructura informática de NovaTech.

![Máquinas virtuales](evidencias/01-maquinas-virtuales.png)

### 2. Configuración de red

El controlador de dominio está conectado a una red NAT
denominada NovaTech, que permitirá la comunicación
entre las máquinas virtuales del laboratorio.

![Configuración de red](evidencias/02-adaptador-red.png)


## Resultados

Se ha comprobado que el servidor dispone de una dirección
IP estática, los roles AD DS y DNS están instalados y el
dominio ad.novatech.example está creado.

Queda pendiente verificar el estado de los servicios,
la resolución DNS y la conectividad con los futuros
equipos cliente.
