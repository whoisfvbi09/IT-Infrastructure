
# NovaTech | IT Infrastructure & Cybersecurity Lab

## Descripción del proyecto

NovaTech es un proyecto personal que simula la infraestructura informática de una empresa ficticia mediante un entorno virtualizado en Oracle VirtualBox.

El objetivo es aplicar conocimientos de administración de sistemas, soporte técnico y ciberseguridad, reproduciendo situaciones habituales de un entorno empresarial.

## Objetivos

- Implementar y administrar una infraestructura corporativa.
- Gestionar usuarios, equipos y políticas de seguridad.
- Simular y resolver incidencias de soporte técnico.
- Implementar herramientas de monitorización y seguridad.
- Documentar configuraciones, procedimientos y resolución de incidencias.

## Infraestructura del laboratorio

| Equipo | Sistema operativo | Función | Dirección IP |
|---|---|---|---|
| NOVADC-01 | Windows Server 2022 | AD DS y DNS | 192.168.10.10 |
| NOVA-PC01 | Windows 10 Pro | Equipo de usuario unido al dominio | 192.168.10.6 (DHCP, última IP observada) |
| Servidor Linux | Ubuntu Server | Servidor Linux | Por verificar |

- Red: 192.168.10.0/24
- Red NAT: NovaTech
- Dominio: novatech.test
- Plataforma de virtualización: Oracle VirtualBox

## Fases del proyecto

### Fase 1 - Administración de sistemas

- [x] Instalación de Windows Server.
- [x] Configuración de IP estática.
- [x] Instalación de Active Directory y DNS.
- [x] Creación del dominio corporativo.
- [x] Verificación de la resolución DNS interna.
- [x] Gestión de unidades organizativas, usuarios y grupos.
- [x] Configuración de políticas GPO.
- [x] Unión de equipos al dominio.
- [ ] Gestión de recursos compartidos y permisos.

### Fase 2 - Soporte técnico y Helpdesk

- [ ] Gestión de cuentas y contraseñas.
- [ ] Resolución de incidencias de conectividad.
- [ ] Diagnóstico de problemas DNS.
- [ ] Resolución de incidencias de permisos.
- [ ] Soporte remoto.
- [ ] Gestión y documentación de tickets.

### Fase 3 - Ciberseguridad

- [ ] Hardening de sistemas.
- [ ] Implementación de Wazuh SIEM.
- [ ] Monitorización y análisis de eventos.
- [ ] Investigación de indicadores de compromiso.
- [ ] Detección de mecanismos de persistencia.
- [ ] Respuesta a incidentes de seguridad.

## Laboratorios

| Laboratorio | Descripción | Estado |
|---|---|---|
| [Lab 01](Fase-01-Administracion-Sistemas/Lab-01-Infraestructura-Inicial) | Infraestructura inicial | Documentado |
| [Lab 02](Fase-01-Administracion-Sistemas/Lab-02-Gestion-Active-Directory) | Gestión de unidades organizativas, usuarios y grupos | Documentado |
| [Lab 03](Fase-01-Administracion-Sistemas/Lab-03-Integracion-Cliente-Windows) | Integración de cliente Windows, diagnóstico RPC y autenticación Kerberos | Documentado |
| [Lab 04](Fase-01-Administracion-Sistemas/Lab-04-Politicas-GPO) | Políticas de grupo, fondo corporativo y restricciones por departamento | Documentado |

## Estado del proyecto

Actualmente en desarrollo.

El controlador de dominio NOVADC-01 está configurado con Active Directory y DNS. Se han verificado las zonas DNS y los recursos compartidos SYSVOL y NETLOGON. Se han configurado cinco departamentos, diez usuarios y cinco grupos de seguridad.

NOVA-PC01 está integrado en el dominio. Se verificaron el inicio de sesión corporativo, los tickets Kerberos y la pertenencia al grupo de seguridad GG_IT. Se resolvieron las incidencias de unión y acceso; la causa raíz del error RPC inicial no se confirmó. Se han configurado y verificado políticas GPO para el fondo corporativo y la restricción del Panel de control en el departamento Comercial. Solo queda pendiente la gestión de recursos compartidos y permisos para completar la primera fase.

## Sobre mí

Técnico Superior en Administración de Sistemas Informáticos en Red (ASIR), actualmente cursando un Curso de Especialización en Ciberseguridad y con experiencia en soporte técnico a usuarios durante mis prácticas en la Universidad Pontificia Comillas.
