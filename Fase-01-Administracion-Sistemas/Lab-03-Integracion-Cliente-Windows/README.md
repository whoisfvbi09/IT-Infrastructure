# Lab 03 - Integración de cliente Windows en Active Directory

## Objetivo

Incorporar un equipo Windows 10 Pro al dominio corporativo de NovaTech, comprobar la autenticación de un usuario de Active Directory y diagnosticar las incidencias surgidas durante el proceso.

## Entorno

| Elemento | Configuración |
|---|---|
| Controlador de dominio | NOVADC-01 (Windows Server 2022) |
| Dirección IP del DC | 192.168.10.10 |
| Cliente | NOVA-PC01 (Windows 10 Pro) |
| Dirección IP observada del cliente | 192.168.10.6 (DHCP) |
| Red | 192.168.10.0/24, NAT Network NovaTech (VirtualBox) |
| DNS del cliente | 192.168.10.10 |
| Dominio | novatech.test |
| OU del equipo | OU=Equipos,OU=NovaTech,DC=novatech,DC=test |

## 1. Configuración de red y DNS

Se configuró el cliente para consultar el DNS del controlador de dominio, manteniendo la asignación dinámica de IP. Se comprobó la resolución de nombres internos y de los registros SRV utilizados para localizar el controlador de dominio.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
ipconfig /flushdns
nslookup -type=SRV _ldap._tcp.dc._msdcs.novatech.test
```

![Verificación de DNS y registros SRV desde NOVA-PC01](evidencias/01-dns-cliente.png)

## 2. Diagnóstico de una incidencia de unión al dominio (RPC 0x6BA)

La unión inicial con Add-Computer falló con el mensaje «El servidor RPC no está disponible».

![Error RPC durante el intento inicial de unión al dominio](evidencias/03-error-rpc.png)

La incidencia se analizó de forma progresiva:

| Comprobación | Resultado |
|---|---|
| Resolución DNS y registros SRV | El cliente localizó NOVADC-01. |
| Puertos TCP 53, 88, 135, 389 y 445 | Accesibles desde el cliente. |
| Puertos RPC dinámicos comprobados | Accesibles en las pruebas realizadas. |
| Servicios DNS, NTDS, KDC, Netlogon y RPC del DC | En ejecución. |
| Localización del DC con nltest | Correcta. |
| dcdiag (Connectivity, Advertising y NetLogons) | Pruebas superadas. |
| Objeto de equipo en Active Directory | NOVA-PC01 presente y habilitado en la OU Equipos. |
| Estado local de pertenencia al dominio | WORKGROUP antes de completar la unión. |
| Registro NetSetup.log | Error 0x6BA al establecer la caché Netlogon. |
| Netlogon del cliente | Detenido; evento 3095 indicó que aún pertenecía a un grupo de trabajo. |

Comandos de diagnóstico empleados:

```powershell
foreach ($p in 53,88,135,389,445) { Test-NetConnection 192.168.10.10 -Port $p | Select-Object RemotePort,TcpTestSucceeded }
Get-Content C:\Windows\Debug\NetSetup.log -Tail 40
nltest /dsgetdc:novatech.test /force
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='NETLOGON'} -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

![Prueba de conectividad TCP desde Windows 10 hacia NOVADC-01](evidencias/02-verificacion-puertos.png)

La disponibilidad de puertos TCP no garantiza por sí sola el funcionamiento completo de RPC. No se confirmó la causa raíz del error inicial.

## 3. Unión correcta al dominio

Tras las comprobaciones y un reinicio previo del DC, se realizó un nuevo intento especificando explícitamente el controlador de dominio mediante el parámetro Server.

```powershell
Add-Computer -DomainName "novatech.test" -Server "NOVADC-01.novatech.test" -OUPath "OU=Equipos,OU=NovaTech,DC=novatech,DC=test" -Credential (Get-Credential) -PassThru -Verbose
```

El comando devolvió HasSucceeded=True. Se reinició el cliente para completar la unión. El resultado demuestra que la operación pudo completarse, pero no permite atribuir el fallo anterior a una única causa.

![Unión al dominio correcta: HasSucceeded=True](evidencias/04-union-exitosa.png)

## 4. Inicio de sesión y gestión de contraseñas

Se probó el acceso con la cuenta corporativa lgarcia (Laura García, departamento IT). Ante un error inicial de credenciales, se verificó que la cuenta estaba habilitada y no bloqueada, y se restableció su contraseña mediante PowerShell en el DC.

```powershell
Get-ADUser lgarcia -Properties LockedOut,PasswordLastSet | Format-List Name,SamAccountName,UserPrincipalName,Enabled,LockedOut,PasswordLastSet
Set-ADAccountPassword -Identity lgarcia -Reset -NewPassword (Read-Host "Nueva contraseña" -AsSecureString) -ErrorAction Stop
```

La obligación de cambiar la contraseña se desactivó temporalmente para aislar la incidencia. Tras verificar el acceso, se volvió a activar y el usuario cambió su contraseña. No se almacenaron contraseñas en la documentación.

## 5. Validación de autenticación y grupos

Desde la sesión del usuario se realizaron las siguientes comprobaciones:

```cmd
whoami
echo %LOGONSERVER%
klist
whoami /groups
```

- Identidad: novatech\lgarcia.
- Servidor de inicio de sesión: NOVADC-01.
- Se observaron seis tickets Kerberos en caché, incluido un TGT para el dominio NOVATECH.TEST. El TGT visible utilizó cifrado AES-256 y una validez aproximada de diez horas.

![Identidad, servidor de inicio de sesión y tickets Kerberos](evidencias/05-autenticacion-usuario-dominio.png)

- El grupo de seguridad NOVATECH\GG_IT estaba presente y habilitado en el token de acceso.

![Pertenencia al grupo global de seguridad GG_IT](evidencias/06-grupos-seguridad-usuario.png)

Se verificó finalmente la pertenencia del cliente al dominio:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
```

Resultado: NOVA-PC01 | novatech.test | True.

![Verificación de pertenencia al dominio después del reinicio: PartOfDomain=True](evidencias/07-verificacion-dominio.png)

## Evidencias

Las siete capturas se muestran en sus respectivos apartados y están disponibles en la carpeta [evidencias](evidencias).

## Resultados

- Cliente Windows integrado en Active Directory.
- DNS corporativo configurado y verificado.
- Incidencia de unión al dominio diagnosticada y operación completada.
- Inicio de sesión con cuenta corporativa y cambio de contraseña verificados.
- Autenticación Kerberos y pertenencia a grupos de seguridad comprobadas.

## Próximo laboratorio

Lab 04 - Directivas de grupo (GPO).
