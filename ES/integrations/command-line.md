# Línea de Comandos (CLI)

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [Introducción](#intro)
- [Escaneos dinámicos](#cli_dynamic_begin)
- [Escaneos de API](#cli_api_begin)
- [Escaneos de código fuente](#cli_code_begin)
- [Escaneos forenses](#cli_forensic)
- [Condiciones de aprobación/fallo](#pfcond)
- [Modos de escaneo incremental](#incremental)
- [Formatos, plantillas e idiomas de los informes](#report)
- [Modificación de las preferencias de Syhunt](#cli_prefs)
- [Uso de gestores de incidencias](#cli_trackers)
- [Actualización de Syhunt](#cli_update)

<a id="intro"></a>

## Introducción

Esta guía explica cómo ejecutar escaneos y generar informes de vulnerabilidades desde la línea de comandos.

Las herramientas de línea de comandos se encuentran en la carpeta de instalación de Syhunt, que depende de su sistema operativo y de su edición:

| Sistema operativo | Ubicación predeterminada |
|---|---|
| Windows | `C:\Program Files\Syhunt Hybrid\`<br>`C:\Program Files (x86)\Syhunt Hybrid\`<br>`C:\Program Files\Syhunt Community` |
| Linux | `/home/<user>/syhunt-hybrid/carbon/`<br>`/home/<user>/syhunt-community/carbon/` |
| macOS | `/Applications/Syhunt Hybrid/carbon`<br>`/Applications/Syhunt Community/carbon` |

| Herramienta | Finalidad |
|---|---|
| `scanurl` | Escaneos dinámicos (DAST) y de API |
| `scancode` | Escaneos de código fuente (SAST/MAST) |
| `scanlog` | Análisis forense de registros |
| `scancore` | Preferencias, gestores de incidencias y comandos de mantenimiento |
| `scanupdate` | Actualizaciones (Linux y macOS) |

Abra una terminal o un Símbolo del sistema en la carpeta de instalación antes de ejecutar los comandos siguientes.

<a id="cli_dynamic_begin"></a>

## Escaneos dinámicos

```
scanurl <starturl> -hm:<huntmethod>
```

Ejemplo:

```
scanurl http://www.somehost.com -hm:appscan
```

`scanurl` genera y guarda automáticamente un informe, a menos que pase `-nr`.

<a id="cli_dynamic_parameters"></a>

### Parámetros de `scanurl`

Todos los parámetros son opcionales.

| Parámetro | Descripción | Predeterminado |
|---|---|---|
| `-sn:<name>` | Nombre de la sesión; debe ser único. Si se omite, se genera un ID único. | ID generado |
| `-hm:<name>` | [Método de escaneo](../scanning/hunt-methods.md) que se utilizará. | `appscan` |
| `-emu:<mode>` | Modo de emulación del navegador: `chrome`, `edge`, `firefox`, `msie` o `safari`. | `chrome` |
| `-srcdir:<dir>` | Carpeta de código de destino para un escaneo híbrido (por ejemplo `"C:\www\docs\"` o `/home/user/www/`). | |
| `-tk:<tracker>` | Envía las vulnerabilidades a un gestor después del escaneo. Puede combinarse con `-pfcond`. | |
| `-tk2:<tracker>`, `-tk3:<tracker>` | Gestores adicionales, como el anterior. | |
| `-nr` | No genera un informe después del escaneo. | |
| `-or` | Abre el informe después de generarlo. | |
| `-rout:<filename>` | Nombre del archivo del informe; la extensión determina el [formato](#repfmt). | `Report_<session>.html` |
| `-rtpl:<name>` | [Plantilla de informe](#reptemplates). | `Standard` |
| `-xout:<filename>` | Nombre del archivo de exportación; la extensión determina el [formato](#repfmt). | `Export_<session>.xml` |
| `-xout2:<filename>` | Un segundo archivo de exportación. | `Export_<session>.xml` |
| `-pfcond:<condition>` | [Condición de aprobación/fallo](#pfcond) que se reportará. | |
| `-nv` | Salida menos detallada (los errores y la información básica se siguen mostrando). | |
| `-inc:<mode>` | [Modo de escaneo incremental](#incremental). | `targetpref` |
| `-inctag:<name>` | Almacena los datos del escaneo incremental bajo una etiqueta. | |
| `-mnl:<n>` | Número máximo de enlaces por servidor. | `10000` |
| `-mnr:<n>` | Número máximo de reintentos. | `2` |
| `-tmo:<ms>` | Tiempo de espera de las solicitudes, en milisegundos. | `8000` |
| `-tml:<time>` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. | Sin límite |
| `-ver:<v>` | Versión de HTTP. | `1.1` |
| `-nofris` | No sigue automáticamente una redirección a otro dominio en la URL de inicio. | |
| `-nodos` | Desactiva las pruebas de denegación de servicio. | |
| `-nojs` | Desactiva la emulación y la ejecución de JavaScript. | |
| `-atype:<type>` | Tipo de autenticación: `Basic`, `Form` o `Manual`. | |
| `-auser:<username>` | Nombre de usuario para la autenticación. | |
| `-apass:<password>` | Contraseña para la autenticación. | |
| `-about` | Muestra la información de la versión. | |
| `-help` (o `/?`) | Muestra los parámetros disponibles. | |

### Escaneo de direcciones IPv6

Escriba las direcciones IPv6 entre corchetes, por ejemplo `http://[2001:4860:0:2001::68]/index.php`.

<a id="cli_dynamic_end"></a>
<a id="cli_api_begin"></a>

## Escaneos de API

Los escaneos de API también utilizan `scanurl`. La única diferencia es que se pasa la URL de la **especificación de la API** en lugar de una URL de inicio. Si pasa la URL de la propia API, Syhunt ejecuta en su lugar un escaneo dinámico tradicional, sin mapeo de la API, validación del esquema ni pruebas específicas de API.

Por ejemplo, si la especificación está en `https://example.com/openapi.json` y describe una API en `https://api.example.com`:

```
scanurl https://example.com/openapi.json -hm:appscan   # correct: API scan
scanurl https://api.example.com                        # wrong: runs a traditional DAST scan
```

`scanurl` acepta los mismos [parámetros opcionales](#cli_dynamic_parameters) para los escaneos de API. Consulte [Escaneo de API Web](../scanning/api-scanning.md) para obtener más detalles.

<a id="cli_api_end"></a>
<a id="cli_code_begin"></a>

## Escaneos de código fuente

```
scancode <target> -hm:<huntmethod>
```

Ejemplos:

```bat
:: Git repositories
scancode git://sub.domain.com/repo.git
scancode https://github.com/user/repo.git -rb:master

:: Local paths
scancode /source/www/
scancode c:\source\www\
scancode c:\source\www\file.php
scancode c:\mobile\myapp.apk
scancode "c:\source code\www\"
```

<a id="cli_code_windows"></a>

Repositorios de Azure DevOps / TFS:

```bat
scancode https://dev.azure.com/user/project
scancode https://myserver/tfs/project
scancode collection:https://dev.azure.com/user$/project
```

`scancode` genera y guarda automáticamente un informe, a menos que pase `-nr`.

### Parámetros de `scancode`

Todos los parámetros son opcionales.

| Parámetro | Descripción | Predeterminado |
|---|---|---|
| `-sn:<name>` | Nombre de la sesión; debe ser único. Si se omite, se genera un ID único. | ID generado |
| `-hm:<name>` | [Método de escaneo](../scanning/hunt-methods.md) que se utilizará. | `appscan` |
| `-rb:<branch>` | Rama del repositorio Git. | |
| `-tfsv:<version>` | Versión de TFS. | `default` |
| `-tk:<tracker>` | Envía las vulnerabilidades a un gestor después del escaneo. Puede combinarse con `-pfcond`. | |
| `-tk2:<tracker>`, `-tk3:<tracker>` | Gestores adicionales, como el anterior. | |
| `-nr` | No genera un informe después del escaneo. | |
| `-or` | Abre el informe después de generarlo. | |
| `-rout:<filename>` | Nombre del archivo del informe; la extensión determina el [formato](#repfmt). | `Report_<session>.html` |
| `-rtpl:<name>` | [Plantilla de informe](#reptemplates). | `Standard` |
| `-xout:<filename>` | Nombre del archivo de exportación; la extensión determina el [formato](#repfmt). | `Export_<session>.xml` |
| `-xout2:<filename>` | Un segundo archivo de exportación. | `Export_<session>.xml` |
| `-pfcond:<condition>` | [Condición de aprobación/fallo](#pfcond) que se reportará. | |
| `-nv` | Salida menos detallada (los errores y la información básica se siguen mostrando). | |
| `-inc:<mode>` | [Modo de escaneo incremental](#incremental). | `targetpref` |
| `-inctag:<name>` | Almacena los datos del escaneo incremental bajo una etiqueta. | |
| `-excp:<paths>` | Rutas que se excluirán del análisis, por ejemplo `-excp:/path/*,/path2/*`. | |
| `-refurl:<url>` | Una URL asociada al código, solo como referencia. | |
| `-noifa` | Desactiva el análisis del filtrado de entradas. | |
| `-tml:<time>` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. | Sin límite |
| `-about` | Muestra la información de la versión. | |
| `-help` (o `/?`) | Muestra los parámetros disponibles. | |

<a id="cli_code_end"></a>
<a id="cli_forensic"></a>

## Escaneos forenses

El análisis forense de registros se ejecuta con `scanlog`. En Syhunt Hybrid 7.2, es la única forma de ejecutar Syhunt Forensic. Consulte [Análisis Forense de Registros](../scanning/forensic-log-analysis.md). Ejecute `scanlog -help` para ver sus parámetros.
<a id="pfcond"></a>

## Condiciones de aprobación/fallo

Pase una condición de aprobación/fallo a `scanurl` o `scancode` con el parámetro `-pfcond`.

<a id="pfcondbegin"></a>

| Condición | Falla si… |
|---|---|
| `high` o `fail-if:risk=high` | se encuentra una vulnerabilidad o amenaza de riesgo alto (High). |
| `medium` o `fail-if:risk=mediumup` | se encuentra una vulnerabilidad o amenaza de riesgo medio (Medium) o alto (High). |
| `low` o `fail-if:risk=lowup` | se encuentra una vulnerabilidad o amenaza de riesgo bajo (Low), medio (Medium) o alto (High). |

<a id="pfcondend"></a>
<a id="incremental"></a>

## Modos de escaneo incremental

| Modo | Descripción |
|---|---|
| `auto` | Gestiona automáticamente la caché del escaneo incremental (recomendado). |
| `disabled` | Desactiva la caché del escaneo incremental. Los escaneos tardan entre 3 y 4 veces más. |
| `forced` | Utiliza siempre el escaneo incremental. Si utiliza este modo, ejecute también un escaneo normal, no forzado, aproximadamente una vez al mes. |
| `targetpref` | Utiliza el modo establecido en las preferencias del destino. |

Para restablecer la caché del escaneo incremental, ejecute `scancore -runcmd:clearinc`.

<a id="report"></a>

## Formatos, plantillas e idiomas de los informes

<a id="replanguages"></a>

### Idiomas

| Código | Idioma |
|---|---|
| `EN` | Inglés |
| `DE` | Alemán |
| `ES` | Español |
| `FR` | Francés |
| `IT` | Italiano |
| `JP` | Japonés |
| `KR` | Coreano |
| `PT` | Portugués |

Para establecer el idioma de los informes:

```
scancore -prefset:hybrid.report.defaultlanguage -v:EN
```

También puede establecerlo en la interfaz: ![](../../images/menu.png) **Menu → Preferences → Other Hybrid Preferences**.

<a id="repfmt"></a>

### Formatos

El formato de salida se determina por la extensión del archivo que se pasa a `-rout` o `-xout`:

| Extensión | Formato |
|---|---|
| `.html` | Informe HTML |
| `.pdf` | Informe PDF |
| `.xml` | Exportación XML |
| `.json` | Exportación de vulnerabilidades en JSON |
| `.csv` | CSV (valores separados por comas) |
| `.mse.csv` | CSV para Microsoft Excel |
| `.txt` | Informe de texto |

<a id="reptemplates"></a>

### Plantillas

| Plantilla | Contenido |
|---|---|
| `Standard` | Información de vulnerabilidades de riesgo bajo a alto. |
| `Comparison` | El contenido de Standard más la evolución de las vulnerabilidades entre escaneos. |
| `Compliance` | Información de cumplimiento de OWASP Top 10, CWE/SANS Top 25 (2019) y PCI DSS 3.2.1. |
| `Mobile` | Información de cumplimiento de OWASP Mobile Top 10, CWE/SANS Top 25 (2019) y PCI DSS 3.2.1. |
| `Complete` | El contenido de Standard más detalles de comparación, cumplimiento, solicitudes/respuestas y cobertura. |

<a id="huntmethods_begin"></a>

Para ver los métodos de escaneo disponibles y sus nombres en la CLI, consulte [Métodos de Escaneo](../scanning/hunt-methods.md).

<a id="cli_prefs"></a>

## Modificación de las preferencias de Syhunt

Desde Syhunt 6.9.6.3, puede cambiar las [preferencias persistentes](../reference/preferences.md) de Syhunt, de forma global o para un destino específico, con `scancore -prefset`. Utilice `-prefprint` para mostrar el valor actual de cualquier preferencia.

<a id="cli_prefs_exbegin"></a>

```lua
-- Example 1: set the logo shown in new reports
scancore -prefset:hybrid.report.company.logo.urldark -v:https://www.mydomain.com/mylogo.png

-- Example 2: print the current report logo URL
scancore -prefprint:hybrid.report.company.logo.urldark

-- Example 3: set Basic authentication for a specific site
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.type -v:Basic
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.username -v:myuser
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.password -vsecret

-- Example 4: enable or disable the preferences of a specific site
scancore -tg:http://127.0.0.1 -prefset:enabled -v:true
scancore -tg:http://127.0.0.1 -prefset:enabled -v:false

-- Example 5: set a value from a list file
scancore -tg:http://127.0.0.1 -prefset:dynamic.lists.cookies -fromfile:mycookies.lst
```

<a id="cli_prefs_exend"></a>

Consulte [Preferencias](../reference/preferences.md) para ver la lista completa de ID de preferencias.

### Borrado de todas las preferencias

```lua
-- Clear global preferences
scancore -runcmd:clearpref
-- Clear the preferences of all sites
scancore -runcmd:clearsite
```

<a id="cli_trackers"></a>

## Uso de gestores de incidencias

Desde Syhunt 6.9.6.3, puede agregar, administrar y utilizar [gestores de incidencias](issue-trackers.md) desde la línea de comandos con `scancore -tracker`.

<a id="clitrackerexbegin"></a>

```lua
-- Example 1: add a GitHub tracker
scancore -tracker:add
-- Enter the type (GitHub) and a name for the tracker, then press Enter.
-- Configure it:
scancore -tracker:set to:mytrackername -key:project.name -v:owner/repo
scancore -tracker:set to:mytrackername -key:auth.token.encrypted -vsecret

-- Example 2: add an email tracker
scancore -tracker:add
-- Enter the type (Email) and a name for the tracker, then press Enter.
scancore -tracker:set to:myemailtracker -key:message.from -v:robot@yourdomain.com
scancore -tracker:set to:myemailtracker -key:message.tolist -v:security@yourdomain.com,team@yourdomain.com
scancore -tracker:set to:myemailtracker -key:auth.targethost -v:smtp.yourdomain.com
scancore -tracker:set to:myemailtracker -key:smtp.targetport -v:587
scancore -tracker:set to:myemailtracker -key:auth.username -v:myusername
scancore -tracker:set to:myemailtracker -key:auth.password -vsecret

-- Example 3: test a tracker
scancore -tracker:send -tid:TEST -to:mytrackername -note:"My comment"

-- Example 4: send a vulnerability from a report to a tracker
-- 1596281007-7-4771 is the vulnerability's track ID, taken from the report.
scancore -tracker:send -tid:1596281007-7-4771 -to:mytrackername -note:"My comment"

-- Example 5: list trackers
scancore -tracker:list

-- Example 6: delete a tracker
scancore -tracker:del to:mytrackername
```

<a id="clitrackerexend"></a>

Consulte [Preferencias: gestores de incidencias](../reference/preferences.md#prefs_tracker) para ver la lista de ID de preferencias de los gestores.

<a id="cli_trackers_send"></a>

### Envío de vulnerabilidades a un gestor después de un escaneo

Pase `-tk` a `scanurl` o `scancode` para enviar a un gestor un resumen de las vulnerabilidades encontradas:

```lua
-- Example 1: use an existing tracker
scanurl mydomain -tk:trackername

-- Example 2: send only if high-severity vulnerabilities are found
scanurl mydomain -tk:trackername -pfcond:fail-if:risk=high

-- Example 3: define the tracker on the fly
scanurl mydomain -tk:"?app=github###project=user/repo###token=ghp_etc"
```

> [!NOTE]
> Cuando pase preferencias de gestores en `-tk`, utilice las [versiones cortas de sus nombres](issue-trackers.md#shortnames).

### Eliminación de todos los gestores

```
scancore -runcmd:cleartrack
```

<a id="cli_update"></a>

## Actualización de Syhunt

En Linux y macOS, ejecute `scanupdate` para buscar actualizaciones; si hay alguna disponible, Syhunt le pregunta si desea descargarla e instalarla. Ejecute `scanupdate auto` para instalarlas sin pedir confirmación.

En Windows, descargue e instale las actualizaciones desde el sitio web de Syhunt.
