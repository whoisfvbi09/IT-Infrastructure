
# Lab 01 - Infraestructura inicial

## Objetivo

Implementar la infraestructura inicial de NovaTech mediante un entorno virtualizado y configurar un controlador de dominio que permita centralizar la administración de usuarios, equipos y recursos corporativos.

## Herramientas utilizadas

- Oracle VirtualBox
- Windows Server 2022
- PowerShell
- Active Directory Domain Services (AD DS)
- DNS

## Configuración del servidor

| Parámetro | Configuración |
|---|---|
| Nombre del servidor | NOVADC-01 |
| Sistema operativo | Windows Server 2022 |
| Dirección IP | 192.168.10.10 |
| Máscara de subred | 255.255.255.0 |
| Puerta de enlace | 192.168.10.1 |
| Red NAT | NovaTech |
| Dominio | novatech.test |
| Roles instalados | AD DS y DNS |

## Evidencias

### 1. Entorno de virtualización

Máquinas virtuales creadas en Oracle VirtualBox para simular la infraestructura informática de NovaTech.

![Máquinas virtuales](evidencias/01-maquinas-virtuales.png)

### 2. Configuración de red

Configuración del adaptador de red del servidor mediante una red NAT denominada NovaTech, que permite la comunicación entre las máquinas virtuales del laboratorio.

![Configuración de red](evidencias/02-adaptador-red.png)

### 3. Verificación DNS externo

Antes de configurar el controlador de dominio, se comprobó la resolución de dominios externos mediante el comando `nslookup google.com`, utilizando el servidor DNS 1.1.1.1 de Cloudflare.

![Verificación DNS externo](evidencias/03-dns.png)

### 4. Configuración de zonas DNS

Mediante el comando `Get-DnsServerZone` se verificó la creación de las zonas DNS `novatech.test` y `_msdcs.novatech.test`, ambas integradas en Active Directory.

![Zonas DNS configuradas](evidencias/04-zonas-dns.png)

### 5. Verificación del dominio

Se comprobó la disponibilidad de los recursos compartidos SYSVOL y NETLOGON mediante el comando `net share`.

También se verificó la resolución DNS interna del controlador de dominio NOVADC-01 mediante el comando `nslookup`.

![Verificación del dominio](evidencias/05-verificacion-dominio.png)

## Comandos utilizados

| Comando | Función |
|---|---|
| `hostname` | Comprobar el nombre del servidor |
| `ipconfig /all` | Consultar la configuración de red |
| `Get-WindowsFeature AD-Domain-Services,DNS` | Verificar los roles instalados |
| `Get-ADDomain` | Consultar la información del dominio |
| `Get-DnsServerZone` | Verificar las zonas DNS |
| `nslookup` | Comprobar la resolución DNS |
| `net share` | Verificar los recursos compartidos |

## Instantáneas

Se crearon instantáneas en VirtualBox para disponer de puntos de restauración durante el desarrollo del proyecto.

| Instantánea | Descripción |
|---|---|
| 01-Sistema-Base | Estado inicial del servidor |
| 02-Dominio-Funcional | Controlador de dominio configurado |

## Resultados

- Configuración de la infraestructura virtualizada.
- Asignación de una dirección IP estática al servidor.
- Instalación de Active Directory y DNS.
- Creación del dominio novatech.test.
- Verificación de las zonas DNS integradas en Active Directory.
- Comprobación de los recursos compartidos SYSVOL y NETLOGON.
- Verificación de la resolución DNS interna.
- Creación de puntos de restauración.

Queda pendiente revisar las advertencias de diagnóstico DFSR y DNS, así como verificar la conectividad con los futuros equipos cliente.

## Próximo laboratorio

Lab 02 - Gestión de unidades organizativas, usuarios y grupos de Active Directory.
