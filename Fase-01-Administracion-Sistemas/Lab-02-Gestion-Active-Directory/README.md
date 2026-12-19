
# Lab 02 - Gestión de Active Directory

## Objetivo

Implementar una estructura organizativa que permita gestionar de forma centralizada los usuarios, equipos y grupos de seguridad de NovaTech.

## Herramientas utilizadas

- Windows Server 2022
- Active Directory Users and Computers
- PowerShell
- Módulo ActiveDirectory
- Oracle VirtualBox

## 1. Estructura organizativa

Se crearon unidades organizativas para separar los usuarios, equipos, grupos y servidores de la empresa.

La OU Usuarios se dividió en cinco departamentos:

- IT
- Recursos Humanos
- Finanzas
- Comercial
- Dirección

![Estructura organizativa](evidencias/01-estructura-ou.png)

## 2. Creación de usuarios

Se crearon diez cuentas de usuario, distribuidas entre los cinco departamentos de NovaTech.

La creación se realizó mediante la interfaz gráfica de Active Directory y se automatizó mediante PowerShell utilizando el comando New-ADUser.

| Usuario | Departamento |
|---|---|
| ctorres | IT |
| lgarcia | IT |
| alopez | Recursos Humanos |
| druiz | Recursos Humanos |
| msanchez | Finanzas |
| pmartin | Finanzas |
| sdiaz | Comercial |
| eromero | Comercial |
| jmorales | Dirección |
| snavarro | Dirección |

Se configuraron contraseñas temporales y se estableció el cambio obligatorio de contraseña en el siguiente inicio de sesión.

![Usuarios creados](evidencias/02-usuarios-creados.png)

## 3. Creación de grupos de seguridad

Se crearon cinco grupos globales de seguridad mediante PowerShell con el objetivo de facilitar la administración de permisos por departamento.

| Grupo | Ámbito | Tipo |
|---|---|---|
| GG_IT | Global | Security |
| GG_RRHH | Global | Security |
| GG_Finanzas | Global | Security |
| GG_Comercial | Global | Security |
| GG_Direccion | Global | Security |

![Grupos de seguridad](evidencias/03-grupos-seguridad.png)

## 4. Asignación de usuarios a grupos

Mediante el comando Add-ADGroupMember se asignaron los usuarios a sus respectivos grupos de seguridad.

| Grupo | Miembros |
|---|---|
| GG_IT | ctorres, lgarcia |
| GG_RRHH | alopez, druiz |
| GG_Finanzas | msanchez, pmartin |
| GG_Comercial | sdiaz, eromero |
| GG_Direccion | jmorales, snavarro |

![Miembros de los grupos](evidencias/04-miembros-grupos.png)

![Miembros de los grupos (continuación)](evidencias/04.1-miembros-grupos.png)

## 5. Resolución de incidencias

Durante la creación automatizada de usuarios se detectó una incidencia relacionada con la política de complejidad de contraseñas del dominio.

Algunas cuentas se crearon en estado deshabilitado debido a que las contraseñas introducidas no cumplían los requisitos de seguridad.

Para resolver la incidencia se realizaron las siguientes acciones:

- Identificación de las cuentas deshabilitadas.
- Restablecimiento de las contraseñas.
- Activación de las cuentas afectadas.
- Verificación del estado de los usuarios.

La incidencia se resolvió sin modificar la política de seguridad del dominio.

## Comandos utilizados

| Comando | Función |
|---|---|
| New-ADUser | Crear usuarios |
| Get-ADUser | Consultar y verificar usuarios |
| Set-ADUser | Modificar atributos de usuarios |
| Set-ADAccountPassword | Restablecer contraseñas |
| Enable-ADAccount | Habilitar cuentas |
| New-ADGroup | Crear grupos |
| Get-ADGroup | Consultar grupos |
| Add-ADGroupMember | Añadir miembros a grupos |
| Get-ADGroupMember | Verificar miembros de grupos |

## Instantánea

Se creó la instantánea 03-Usuarios-y-Grupos en VirtualBox para conservar el estado del laboratorio.

## Resultados

- Estructura organizativa implementada.
- Cinco departamentos configurados.
- Diez usuarios habilitados.
- Cinco grupos globales de seguridad.
- Asignación de usuarios a grupos.
- Resolución de incidencias de contraseñas.
- Automatización de tareas mediante PowerShell.

## Próximo laboratorio

Lab 03 - Configuración y unión de un equipo cliente al dominio corporativo.
