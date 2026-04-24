# Playbooks de Remediación CIS Benchmark

## Resumen Ejecutivo

Este repositorio contiene playbooks de Ansible diseñados para automatizar la implementación de controles de seguridad basados en los estándares **CIS Benchmark** (Center for Internet Security) para sistemas operativos empresariales. Los playbooks garantizan el cumplimiento de las mejores prácticas de seguridad de la industria mediante la remediación automatizada de configuraciones.

## Alcance de los Playbooks

El repositorio incluye playbooks para las siguientes plataformas:

| Sistema Operativo | Versión Benchmark | Nivel | Controles |
|-------------------|-------------------|-------|-----------|
| **Red Hat Enterprise Linux 9** | Latest | Level 1 - Server | 2,484 líneas de configuración |
| **Red Hat Enterprise Linux 8** | v3.1.1 | Level 1 - Server | Configuración completa |
| **Red Hat Enterprise Linux 7** | v3.1.1 | Level 1 - Server | 12,712 líneas de configuración |
| **Red Hat Enterprise Linux 6** | Latest | Level 1 - Server | Configuración completa |
| **CentOS Linux 8** | v2.0.0 | Level 1 - Server | 2,466 líneas de configuración |
| **CentOS Linux 7** | v4.0.0 | Level 1 - Server | 1,305 líneas de configuración |
| **CentOS Linux 6** | v3.0.0 | Level 1 - Server | 1,450 líneas de configuración |
| **Ubuntu Linux 22.04 LTS** | v3.0.0 | Level 1 | 3,091 líneas de configuración |
| **Ubuntu Linux 20.04 LTS** | Latest | Level 1 | Hardening Base |
| **Oracle Solaris 11** | v1.1.4 | Level 1 | 5,264 líneas de configuración |

## Características Principales

### 🔒 Seguridad Empresarial
- **Cumplimiento normativo**: Alineación con estándares CIS, NIST 800-53, PCI-DSS, DISA-STIG
- **Hardening automatizado**: Configuración de seguridad consistente y repetible
- **Auditoría integrada**: Registro detallado de estados pre y post remediación

### 🎯 Controles Implementados

Los playbooks cubren áreas críticas de seguridad:

- **Gestión de Servicios**: Deshabilitación de servicios innecesarios (telnet, XDMCP)
- **Protección de Red**: Configuración de parámetros TCP/IP, ICMP, IPv4/IPv6
- **Autenticación y Acceso**: Políticas de contraseñas, banners de login, sudo
- **Integridad del Sistema**: AIDE (Advanced Intrusion Detection Environment)
- **Actualizaciones**: Verificación GPG de paquetes
- **Protección de Memoria**: Stack protection (NX heap/stack)
- **Auditoría**: Logging centralizado y trazabilidad

### 📊 Arquitectura de Remediación

```mermaid
graph TD
    Start((Inicio Control)) --> Audit{1. Auditoría}
    Audit -->|Cumple| Log[Registrar Estado]
    Audit -->|No Cumple| Backup[Backup Config]
    Backup --> Remediate[2. Remediación]
    Remediate --> Validate{3. Validación}
    Validate -->|Éxito| Success[Reporte: Conforme]
    Validate -->|Fallo| Fail[Reporte: Revisión Manual]
    Log --> End((Fin))
    Success --> End
    Fail --> End

    style Start fill:#90EE90,stroke:#333,stroke-width:2px
    style End fill:#90EE90,stroke:#333,stroke-width:2px
    style Remediate fill:#FFB6C1,stroke:#333,stroke-width:2px
    style Audit fill:#87CEEB,stroke:#333,stroke-width:2px
```

## Implementación

### Requisitos Previos

- **Ansible**: Versión 2.9 o superior
- **Acceso privilegiado**: Usuario con permisos sudo/root en hosts objetivo
- **Conectividad SSH**: Configuración de claves SSH para hosts remotos
- **Python**: Versión 2.7+ o 3.5+ en hosts gestionados

### Estructura de Variables

Los playbooks utilizan variables parametrizadas para flexibilidad:

```yaml
# Ejemplo: Red Hat Enterprise Linux 7
vars:
  var_password_pam_minlen: "14"
  var_accounts_maximum_age_login_defs: "90"
  sshd_idle_timeout_value: "900"
  rsyslog_remote_loghost_address: "logcollector"
  var_selinux_state: "enforcing"
```

### Ejecución Básica

```bash
# Ejecutar playbook completo
ansible-playbook Red_Hat_Enterprise_Linux_7_Benchmark.yml

# Ejecutar en hosts específicos
ansible-playbook Red_Hat_Enterprise_Linux_7_Benchmark.yml \
  --extra-vars "target=production_servers"

# Ejecutar controles específicos por tags
ansible-playbook Red_Hat_Enterprise_Linux_7_Benchmark.yml \
  --tags "package_aide_installed,ensure_gpgcheck_globally_activated"

# Modo de verificación (sin cambios)
ansible-playbook Red_Hat_Enterprise_Linux_7_Benchmark.yml --check
```

### Inventario de Hosts

Crear archivo `inventory.ini`:

```ini
[rhel7_servers]
server01.example.com
server02.example.com

[solaris11_servers]
solaris01.example.com
solaris02.example.com

[all:vars]
ansible_user=ansible_admin
ansible_become=yes
ansible_become_method=sudo
```

## Ejemplos de Controles

### Control CIS 2.12 - Deshabilitar Servicio Telnet (Solaris)
```yaml
- Audita el estado actual del servicio telnet
- Deshabilita el servicio si está activo
- Verifica que no hay conexiones en puerto 23
- Registra cambios en /var/log/cis_remediation.log
```

### Control CIS 3.1 - Protección contra ICMP Broadcast
```yaml
- Configura _respond_to_echo_broadcast=0
- Previene ataques de amplificación ICMP
- Valida configuración persistente y actual
```

### AIDE - Detección de Intrusiones (RHEL)
```yaml
- Instalación de paquete AIDE
- Construcción de base de datos inicial
- Configuración de escaneos periódicos (cron)
- Alertas automáticas de cambios no autorizados
```

## Auditoría y Trazabilidad

### Logs de Auditoría

Cada playbook genera registros detallados:

```
[2026-02-13T14:11:37-05:00] CIS 2.12 - Estado PRE: enabled
[2026-02-13T14:11:45-05:00] CIS 2.12 - Estado POST: disabled - CONFORME
[2026-02-13T14:12:03-05:00] CIS 3.1 - Estado PRE: current=1, persistent=1
[2026-02-13T14:12:08-05:00] CIS 3.1 - Estado POST: current=0, persistent=0 - CONFORME
```

### Reportes de Cumplimiento

Los playbooks incluyen assertions que generan reportes de éxito/fallo:

```
✓ Validación exitosa: Servicio telnet deshabilitado
✓ Validación exitosa: Respuesta a broadcast ICMP echo deshabilitada
✓ Validación exitosa: Protección de stack habilitada (nxheap y nxstack)
```

## Gestión de Riesgos

### Estrategias de Mitigación

| Estrategia | Descripción | Uso |
|------------|-------------|-----|
| `disable_strategy` | Deshabilitación de servicios | Servicios innecesarios |
| `enable_strategy` | Habilitación de controles | AIDE, GPG check |
| `restrict_strategy` | Restricción de permisos | Sudo, archivos críticos |
| `configure_strategy` | Configuración de parámetros | Banners, permisos |

### Niveles de Severidad

- **High Severity**: Controles críticos (GPG check, XDMCP, stack protection)
- **Medium Severity**: Controles importantes (AIDE, banners, sudo logging)
- **Low Severity**: Controles complementarios (configuraciones menores)

## Mejores Prácticas de Implementación

### 1. Entorno de Pruebas
```bash
# Siempre probar primero en desarrollo
ansible-playbook playbook.yml --limit dev_servers --check
```

### 2. Ejecución Gradual
```bash
# Implementar por fases usando tags
ansible-playbook playbook.yml --tags "phase1_services"
ansible-playbook playbook.yml --tags "phase2_network"
ansible-playbook playbook.yml --tags "phase3_authentication"
```

### 3. Backups Automáticos
Los playbooks crean backups automáticos de archivos críticos:
```yaml
backup: true
dest: "{{ file }}.backup.{{ ansible_date_time.epoch }}"
```

### 4. Validación Continua
```bash
# Ejecutar periódicamente para verificar drift
ansible-playbook playbook.yml --check --diff
```

## Cumplimiento Normativo

Los playbooks están alineados con múltiples frameworks:

- **CIS Benchmark**: Estándar principal de referencia
- **NIST 800-53**: Controles de seguridad federales (AC, CM, SI, SC)
- **PCI-DSS**: Requisitos 6.2, 10.2.1.5, 11.5
- **DISA-STIG**: Guías técnicas de implementación de seguridad
- **CJIS**: Criminal Justice Information Services (5.10.x)

## Mantenimiento y Actualización

### Versionamiento
- Los playbooks están versionados según el benchmark CIS correspondiente
- Revisar actualizaciones trimestrales de CIS Benchmark
- Mantener sincronización con versiones de OS soportadas

### Personalización
Para adaptar a requisitos organizacionales:

1. Modificar variables en sección `vars:`
2. Ajustar valores de timeout, longitud de contraseñas, etc.
3. Personalizar banners con mensajes corporativos
4. Configurar servidores de logging centralizados

## Gestión de Código en GitHub

Esta sección documenta las prácticas de gestión del código fuente adoptadas en el repositorio, abarcando los puntos de auditoría requeridos para garantizar trazabilidad, integridad y control sobre los playbooks de remediación.

---

### Centralización del Repositorio

Todo el código fuente de los playbooks de remediación CIS Benchmark se almacena en un único repositorio centralizado en GitHub:

| Atributo | Valor |
|----------|-------|
| **Plataforma** | GitHub |
| **Repositorio** | `JulianRodriguezCamelo/Playbooks` |
| **URL** | `https://github.com/JulianRodriguezCamelo/Playbooks` |
| **Visibilidad** | Privado |
| **Rama principal** | `master` |

La centralización garantiza que todos los miembros del equipo trabajen sobre la misma fuente de verdad, eliminando versiones dispersas en equipos locales o unidades compartidas. Cualquier cambio a un playbook pasa obligatoriamente por el repositorio antes de ser considerado oficial.

---

### Control de Versiones

El repositorio utiliza **Git** como sistema de control de versiones, lo que permite:

- Registrar cada modificación con autor, fecha y descripción.
- Revertir cambios a cualquier estado previo ante errores o incidentes.
- Comparar diferencias entre versiones (`git diff`) antes de aplicar cambios en producción.
- Etiquetar releases (`git tag`) para asociar versiones de playbooks a versiones específicas de CIS Benchmark.

Cada playbook está versionado según el benchmark CIS que implementa (ej. `v2.0.0`, `v4.0.0`), manteniendo coherencia entre el nombre del archivo y el estándar auditado.

---

### Historial de Cambios (Commits)

Todos los cambios al repositorio quedan registrados de forma permanente en el historial de commits. A continuación, los commits más recientes:

| Hash | Descripción | Autor |
|------|-------------|-------|
| `6d8e658` | Cambios | JulianRodriguezCamelo |
| `dc2c2dc` | Cambios en nuevo playbook | JulianRodriguezCamelo |
| `fa66878` | Cambios en nuevos playbooks | JulianRodriguezCamelo |
| `2e53c65` | Nuevas remediaciones | JulianRodriguezCamelo |
| `5c31c4a` | Nuevo playbook | JulianRodriguezCamelo |

Para consultar el historial completo:

```bash
# Ver todos los commits con autor y fecha
git log --oneline --decorate

# Ver cambios introducidos en un commit específico
git show <hash>

# Comparar diferencias entre dos commits
git diff <hash-anterior> <hash-nuevo>
```

El historial completo es inmutable y auditable en cualquier momento desde la interfaz de GitHub o mediante comandos locales de Git.

---

### Uso de Ramas (dev / prod)

El repositorio implementa un modelo de ramas para separar el trabajo en desarrollo del código listo para producción:

```
master (producción)
│
└── dev (desarrollo / integración)
    │
    ├── feature/nueva-remediacion
    └── fix/ajuste-rhel8
```

| Rama | Propósito | Política |
|------|-----------|----------|
| `master` | Código validado y listo para ejecutarse en producción | Solo se actualiza mediante merge desde `dev` una vez probado |
| `dev` | Integración de nuevas remediaciones y correcciones | Rama activa de trabajo; requiere prueba antes de promover |
| `feature/*` | Desarrollo de controles nuevos | Corta desde `dev`, se integra de vuelta a `dev` |
| `fix/*` | Corrección de controles existentes | Corta desde `dev`, se integra de vuelta a `dev` |

**Flujo de trabajo estándar:**

```bash
# 1. Crear rama de desarrollo para un nuevo control
git checkout dev
git checkout -b feature/cis-nuevo-control

# 2. Desarrollar y confirmar cambios
git add playbook.yml
git commit -m "Agrega control CIS X.X - descripción"

# 3. Integrar a dev tras prueba en entorno no productivo
git checkout dev
git merge feature/cis-nuevo-control

# 4. Promover a master tras validación completa
git checkout master
git merge dev
git push origin master
```

---

### Control de Acceso

El acceso al repositorio está restringido y gestionado a través de los mecanismos de seguridad de GitHub:

| Nivel | Descripción |
|-------|-------------|
| **Propietario** | Control total: administración del repositorio, permisos, configuración de ramas protegidas |
| **Colaborador** | Escritura en ramas de desarrollo; sin acceso directo a `master` |
| **Solo lectura** | Acceso de revisión sin capacidad de modificar código |

**Medidas de control implementadas:**

- **Rama `master` protegida**: Los cambios a la rama de producción requieren revisión y aprobación explícita antes de ser aceptados (Pull Request).
- **Autenticación**: El acceso al repositorio requiere credenciales GitHub válidas; se recomienda el uso de tokens de acceso personal (PAT) o claves SSH en lugar de contraseñas.
- **Auditoría de acceso**: GitHub registra cada acción realizada sobre el repositorio (push, merge, eliminación de ramas) en el log de actividad de la organización.
- **Sin acceso anónimo**: El repositorio es privado; no es visible ni accesible sin invitación explícita del propietario.

Para solicitar acceso al repositorio, contactar al administrador responsable con la justificación de negocio correspondiente.

---

## Soporte y Contacto

Para consultas sobre implementación o personalización de playbooks:

- **Documentación CIS**: https://www.cisecurity.org/cis-benchmarks
- **Ansible Documentation**: https://docs.ansible.com
- **Logs de Auditoría**: `/var/log/cis_remediation.log`

---

## Licencia y Disclaimer

Estos playbooks implementan controles basados en CIS Benchmarks. Se recomienda:

- Revisar cada control antes de implementación en producción
- Realizar pruebas exhaustivas en entornos de desarrollo
- Mantener backups de configuraciones antes de remediación
- Validar compatibilidad con aplicaciones empresariales

**Última actualización**: Abril 2026  
**Versión del repositorio**: 1.1
