# Documentación de Syhunt

Documentación de **Syhunt Hybrid** y sus módulos: Syhunt Dynamic (DAST), Syhunt Code y Mobile (SAST/MAST), Syhunt API y Syhunt Forensic.

¿Es nuevo en Syhunt? Comience con la [Guía de Bienvenida](getting-started/welcome-guide.md) y luego con el [Inicio Rápido](getting-started/quick-start.md).

## Primeros pasos

| Guía | Descripción |
|---|---|
| [Guía de Bienvenida](getting-started/welcome-guide.md) | Active su licencia, manténgase informado y encuentre ayuda. |
| [Inicio Rápido](getting-started/quick-start.md) | Qué hace Syhunt y adónde ir después. |
| [Descarga](getting-started/download.md) | Dónde obtener los instaladores. |
| [Plan de Pruebas de Concepto](getting-started/poc-test-plan.md) | Una evaluación paso a paso de las funciones principales. |
| [Preguntas Frecuentes](getting-started/faq.md) | Preguntas comunes. |

## Instalación

| Guía | Descripción |
|---|---|
| [Visión General de la Instalación y Windows](installation/install-windows.md) | Ediciones, instalación en Windows, la extensión de navegador Sandcat, requisitos de red, actualización y desinstalación. |
| [Linux](installation/install-linux.md) | Instalación paso a paso en Kali, Ubuntu, Debian, Fedora, distribuciones basadas en RHEL y otras. |
| [macOS](installation/install-macos.md) | Instalación en Macs con Apple Silicon e Intel, y en Parallels Desktop. |
| [Web UI](installation/web-ui.md) | Habilitación de la Web UI, usuarios, roles y política de contraseñas. |
| [Instalación de Wine](installation/wine.md) | Configuración de Wine64 para las ediciones de Linux y macOS (Carbon). |
| [Notas de Migración](installation/migration-notes.md) | Qué cambia al actualizar entre versiones. |
| [Ajuste de Rendimiento](installation/performance-tuning.md) | Cómo manejar escaneos largos. |

## Escaneo

| Guía | Descripción |
|---|---|
| [Escaneo Dinámico (DAST)](scanning/dynamic-scanning.md) | Escaneos de caja negra de aplicaciones web en ejecución. |
| [Escaneo Autenticado](scanning/authenticated-scanning.md) | Escaneo de áreas protegidas por inicio de sesión. |
| [Escaneo de Código Fuente (SAST/MAST)](scanning/code-scanning.md) | Escaneos de caja blanca del código fuente web y móvil. |
| [Escaneo de API Web](scanning/api-scanning.md) | Escaneo de API a partir de sus especificaciones. |
| [Métodos de Escaneo](scanning/hunt-methods.md) | Cómo elegir un método de escaneo. |
| [Modos del motor](scanning/engine-modes.md) | Selección del modo del motor. |
| [Reglas de Exclusión](scanning/ignore-rules.md) | Cómo suprimir hallazgos. |
| [Programación de Escaneos](scanning/scheduling.md) | Ejecución automática de escaneos. |
| [Análisis Forense de Registros](scanning/forensic-log-analysis.md) | Investigación de ataques a partir de los registros del servidor web. |
| [Informes](scanning/reporting.md) | Personalización y exportación de informes. |

## Integraciones

| Guía | Descripción |
|---|---|
| [Línea de Comandos (CLI)](integrations/command-line.md) | `scanurl`, `scancode`, `scancore` y más. |
| [PowerShell](integrations/powershell.md) | `Start-DynamicScan` y `Start-CodeScan`. |
| [API Web](integrations/web-api.md) | Iniciar escaneos y obtener resultados por HTTP. |
| [API Lua](integrations/lua-api.md) | Automatización de Syhunt con scripts en Lua. |
| [GitHub](integrations/github.md) | GitHub Actions y GitHub Issues. |
| [GitLab](integrations/gitlab.md) | GitLab CI, el panel de seguridad y GitLab Issues. |
| [Bitbucket](integrations/bitbucket.md) | Bitbucket Pipelines. |
| [Azure DevOps](integrations/azure-devops.md) | Repositorios de Azure DevOps y TFS. |
| [Jenkins](integrations/jenkins.md) | Pipelines y agentes de Jenkins. |
| [Gestores de Incidencias](integrations/issue-trackers.md) | Gestores de incidencias de GitHub, GitLab y Jira. |
| [DefectDojo](integrations/defectdojo.md) | Envío de resultados a DefectDojo. |
| [Faraday](integrations/faraday.md) | Envío de resultados a Faraday. |

## Referencia

| Documento | Descripción |
|---|---|
| [Especificaciones Técnicas](reference/technical-specifications.md) | Capacidades, requisitos del sistema y glosario. |
| [Preferencias](reference/preferences.md) | Todas las preferencias que puede configurar desde la CLI. |
| [Verificaciones de Vulnerabilidades](reference/vulnerability-checks.md) | La lista de verificaciones para aplicaciones web. |

## Soporte

| Documento | Descripción |
|---|---|
| [Reporte de Errores y Soporte](support/reporting-bugs.md) | Falsos positivos, registros de depuración y tickets de soporte. |
