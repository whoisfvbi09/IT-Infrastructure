# Lab 04 - Políticas de grupo (GPO)

## Objetivo

Implementar políticas de grupo para centralizar la configuración de los usuarios del dominio y establecer restricciones diferenciadas por departamento.

## Herramientas utilizadas

- Windows Server 2022
- Windows 10 Pro
- Active Directory Domain Services
- Group Policy Management
- Oracle VirtualBox

## 1. Fondo de escritorio corporativo

Se configuró la GPO Usuarios Fondo Corporativo para establecer un fondo de escritorio corporativo en los usuarios del dominio.

![Configuración del fondo corporativo](evidencias/01-gpo-fondo-corporativo.png)

![Fondo corporativo aplicado](evidencias/02-fondo-corporativo-aplicado.png)

## 2. Restricciones para el departamento Comercial

Se creó la GPO GPO_Comercial_Restricciones y se vinculó a la OU Comercial.

![GPO vinculada a Comercial](evidencias/03-gpo-vinculada-comercial.png)

Desde Configuración de usuario > Directivas > Plantillas administrativas > Panel de control, se habilitó la directiva Prohibir el acceso a Configuración de PC y a Panel de control.

![Restricción del Panel de control](evidencias/04-configuracion-gpo-comercial.png)

## 3. Verificación de las políticas

En NOVA-PC01 se inició sesión con el usuario eromero, perteneciente al departamento Comercial. Se verificó mediante gpresult /r que el usuario recibía tanto la GPO de fondo corporativo como la GPO de restricciones y pertenecía al grupo GG_Comercial.

![Directivas aplicadas a Comercial](evidencias/05-gpresult-comercial.png)

Al ejecutar el comando control, el sistema mostró un mensaje de restricción y bloqueó el acceso al Panel de control.

![Acceso denegado a Comercial](evidencias/06-acceso-denegado-comercial.png)

Posteriormente se inició sesión con lgarcia, del departamento IT, y se comprobó que podía abrir el Panel de control normalmente.

![Acceso permitido a IT](evidencias/07-acceso-permitido-it.png)

| Usuario | Departamento | Acceso al Panel de control |
|---|---|---|
| eromero | Comercial | Denegado |
| lgarcia | IT | Permitido |

## Comandos utilizados

| Comando | Función |
|---|---|
| gpmc.msc | Abrir la consola de administración de directivas de grupo |
| gpupdate /force | Forzar la actualización de las directivas de grupo |
| gpresult /r | Consultar las directivas aplicadas al usuario |
| control | Abrir el Panel de control y comprobar la restricción |

## Resultados

- Configuración centralizada del fondo de escritorio corporativo.
- Creación y vinculación de una GPO a una unidad organizativa.
- Restricción del Panel de control para usuarios de Comercial.
- Verificación del alcance de la directiva mediante usuarios de diferentes departamentos.
- Comprobación de las políticas aplicadas desde el equipo cliente.

## Próximo laboratorio

Lab 05 - Recursos compartidos y permisos NTFS.
