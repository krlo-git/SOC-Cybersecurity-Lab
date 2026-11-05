# SOC Cybersecurity Lab — Blue Team & Security Monitoring

Laboratorio práctico de ciberseguridad enfocado en **Blue Team, monitoreo de seguridad y detección de amenazas**, utilizando Wazuh como plataforma SIEM/XDR.

El proyecto implementa un entorno controlado para recopilar eventos de Windows, detectar actividades potencialmente sospechosas, supervisar la integridad de archivos y analizar alertas de seguridad.

## Objetivos del proyecto

- Implementar una infraestructura de monitoreo de seguridad.
- Centralizar eventos de un endpoint Windows mediante Wazuh.
- Configurar File Integrity Monitoring (FIM).
- Integrar Sysmon para obtener telemetría detallada del sistema.
- Analizar alertas y relacionarlas con MITRE ATT&CK.
- Documentar detecciones y evidencias técnicas.

## Arquitectura del laboratorio

El entorno utiliza dos equipos virtuales o físicos conectados mediante una red privada de laboratorio.

| Componente | Tecnología | Función |
|---|---|---|
| Servidor SOC | Ubuntu Server 24.04 | Infraestructura central |
| SIEM/XDR | Wazuh 4.14 | Recolección y análisis de eventos |
| Endpoint | Windows 10 Pro | Equipo monitoreado |
| Agente | Wazuh Agent 4.14.10 | Envío de registros |
| Monitoreo avanzado | Sysmon 15.22 | Telemetría de procesos, archivos y conexiones |
| Virtualización | Oracle VirtualBox | Infraestructura del servidor |

### Diagrama de arquitectura

*Pendiente de incorporar.*

## Casos de detección implementados

### SOC-001 — Detección de autenticaciones fallidas

**Objetivo:** identificar intentos fallidos de inicio de sesión en Windows.

- Fuente: Windows Security Event Log.
- Evento: 4625.
- Regla Wazuh: 60122.
- Nivel: 5.
- Resultado: detección confirmada.

### SOC-002 — File Integrity Monitoring (FIM)

**Objetivo:** supervisar cambios en archivos de una carpeta controlada.

- Tecnología: Wazuh FIM.
- Endpoint: Windows 10.
- Directorio monitoreado: `C:\SOC-Lab\FIM`.
- Operaciones verificadas: creación, modificación y eliminación.
- Resultado: detección confirmada.

### SOC-003 — Monitoreo de actividad mediante Sysmon

**Objetivo:** recopilar telemetría avanzada de Windows y analizar actividades de procesos, conexiones y archivos.

- Tecnología: Microsoft Sysmon 15.22.
- Canal: `Microsoft-Windows-Sysmon/Operational`.
- Eventos supervisados: 1, 3, 6 y 11.

Detecciones observadas:

| Evento | Regla Wazuh | Nivel | Descripción |
|---|---|---|---|
| ID 1 | 92031 | 3 | Discovery activity executed |
| ID 11 | 92200 | 6 | Scripting file created under Windows Temp or User folder |

Se verificó la asociación de la actividad de descubrimiento de cuentas con MITRE ATT&CK T1087.

**Resultado:** integración Sysmon-Wazuh confirmada.

## Tecnologías y herramientas

- Wazuh
- Ubuntu Server
- Windows 10
- Microsoft Sysmon
- VirtualBox
- PowerShell
- MITRE ATT&CK
- File Integrity Monitoring (FIM)

## Evidencias

Las capturas de pantalla, registros y resultados de las pruebas se incorporarán en la carpeta `screenshots/`.

## Aprendizajes

- Implementación de una plataforma SIEM/XDR.
- Administración de agentes y recopilación centralizada de eventos.
- Análisis de registros de seguridad de Windows.
- Supervisión de integridad de archivos.
- Investigación inicial de alertas.
- Clasificación de eventos mediante MITRE ATT&CK.

## Estado del proyecto

**En desarrollo.**

Este laboratorio se construye en un entorno controlado con fines educativos y de desarrollo de habilidades prácticas en ciberseguridad defensiva.

---

**Autor:** Carlos Rojas Reyes
**Área de interés:** Blue Team | SOC | Ciberseguridad