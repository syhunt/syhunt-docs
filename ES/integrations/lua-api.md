# API Lua

> **Se aplica a:** Syhunt Hybrid 6.9.12

**Contenido**

- [Introducción](#lapi_intro_begin)
- [Iniciar un escaneo dinámico](#lapi_dynamic_begin)
- [Iniciar un escaneo de código fuente](#lapi_code_begin)
- [Obtener los resultados](#lapi_getresults_begin)
- [Generar un informe o una exportación](#lapi_genreport_begin)
- [Obtener los detalles de una sesión](#lapi_getsessiondetails_begin)
- [Enviar un informe por correo electrónico](#lapi_emailreport_begin)
- [Actualizar las preferencias](#lapi_prefupdate)
- [Otras funciones](#lapi_extras)

<a id="lapi_intro_begin"></a>

## Introducción

Syhunt Hybrid Platinum incluye una API Lua sencilla para iniciar escaneos dinámicos y de código fuente, obtener el estado, el informe y el registro de una sesión de escaneo, y mucho más. Las mismas operaciones están disponibles por HTTP mediante la [API Web](web-api.md).

### Carga de la biblioteca de Syhunt

Cargue la biblioteca de Syhunt antes de usar la API:

```lua
-- From a GUI app
require "SyMini"
-- From a console app
require "SyMini.Console"
```

<a id="lapi_dynamic_begin"></a>

## Iniciar un escaneo dinámico

```lua
local res = symini.scantask_launch({
  sessionname = "Test",
  starturl = "http://127.0.0.1",
  huntmethod = "appscan",
  reporttemplate = "Complete"
})
if res.result == true then
  print(res.sessionname)
end
```

<a id="lapi_dynlaunch_begin"></a>

| Clave | Descripción |
|---|---|
| `starturl` **(obligatoria)** | La URL de destino. |
| `sessionname` | Un nombre de sesión único y alfanumérico. Si se omite, se genera uno aleatorio. |
| `huntmethod` | Un nombre de [método de escaneo](../scanning/hunt-methods.md) válido. |
| `reporttemplate` | Una plantilla de informe: `Standard`, `Comparison`, `Compliance` o `Complete`. |
| `reportgl` | Si es `true`, devuelve una salida JSON en formato GitLab. |
| `timelimit` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. El escaneo se cancela al alcanzarlo. Sin límite de forma predeterminada. |

<a id="lapi_dynlaunch_end"></a>
<a id="lapi_dynlaunchret_begin"></a>

**Tabla devuelta:**

| Clave | Descripción |
|---|---|
| `pid` | Un ID de proceso único para el escaneo en ejecución. |
| `result` | `true` si se inició el escaneo; `false` si no pudo iniciarse. |
| `resultstr` | Si `result` es `false`, una descripción del error. |
| `sessionname` | El nombre de sesión del escaneo. Si no proporcionó uno, es el nombre generado. Utilícelo en llamadas posteriores para obtener los resultados. |
| `sessiontype` | El tipo de sesión: `dynamic` o `code`. |

<a id="lapi_dynlaunchret_end"></a>
<a id="lapi_code_begin"></a>

## Iniciar un escaneo de código fuente

```lua
-- Scan a local folder
local res = symini.scantask_launch({
  sessionname = "Test",
  sourcetarget = "P:\\Private\\MyWebApp\\",
  huntmethod = "normal",
  reporttemplate = "Complete"
})

-- Scan a repository URL
local res = symini.scantask_launch({
  sessionname = "Test",
  sourcetarget = "https://github.com/drnic/php-helloworld.git",
  sourcebranch = "master",
  huntmethod = "normal",
  reporttemplate = "Complete"
})

if res.result == true then
  print(res.sessionname)
end
```

<a id="lapi_codelaunch_begin"></a>

| Clave | Descripción |
|---|---|
| `sourcetarget` **(obligatoria)** | Una carpeta local o una URL de Git. |
| `sourcebranch` | La rama que se escaneará, para URL de repositorios. |
| `sessionname`, `huntmethod`, `reporttemplate`, `reportgl`, `timelimit` | Igual que para los [escaneos dinámicos](#lapi_dynlaunch_begin). |

<a id="lapi_codelaunch_end"></a>
<a id="lapi_codelaunchret_begin"></a>

La tabla devuelta es la misma que para los [escaneos dinámicos](#lapi_dynlaunchret_begin).

<a id="lapi_codelaunchret_end"></a>
<a id="lapi_getresults_begin"></a>

## Obtener los resultados

### Estado

```lua
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "status"
})
```

<a id="lapi_results_begin"></a>

| Clave | Descripción |
|---|---|
| `sessionname` **(obligatoria)** | La sesión cuyos resultados desea obtener. |
| `resulttype` **(obligatoria)** | `status`, `report_xml`, `report_json` o `session_log`. |

<a id="lapi_results_end"></a>
<a id="lapi_resultsret_begin"></a>

**Tabla devuelta:**

| Clave | Descripción |
|---|---|
| `report_xml_available` | `true` si hay un informe XML disponible. |
| `report_json_available` | `true` si hay un informe JSON disponible. |
| `session_log_available` | `true` si hay un registro del escaneo disponible. |
| `status` | El estado de la sesión: `Scanning`, o `Completed` una vez finalizado el escaneo. |

<a id="lapi_resultsret_end"></a>

### Informe

```lua
-- XML report
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "report_xml"
})

-- JSON report
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "report_json"
})
```

### Registro

```lua
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "session_log"
})
```

Devuelve el registro del escaneo como texto.

<a id="lapi_genreport_begin"></a>

## Generar un informe o una exportación

```lua
local res = symini.genreport({
  sessionname = 'mysessionname',
  outfilename = 'myreport.pdf',
  template = 'Standard'
})
```

| Clave | Descripción |
|---|---|
| `sessionname` **(obligatoria)** | La sesión sobre la que se generará el informe. |
| `outfilename` **(obligatoria)** | El nombre del archivo de salida del informe; la extensión determina el [formato](command-line.md#repfmt). |
| `template` | La [plantilla de informe](command-line.md#reptemplates). Predeterminada: `Standard`. |
| `passfailcond` | Una [condición de aprobación/fallo](command-line.md#pfcondbegin). |

**Tabla devuelta:**

| Clave | Descripción |
|---|---|
| `outfilename` | La ruta completa de salida del informe. |
| `result` | `true` si se generó el informe. |
| `resultstr` | Estado de la generación del informe. |
| `passfail_result` | `true` si se superó la condición de aprobación/fallo. |
| `passfail_status` | Estado de la condición de aprobación/fallo. |
| `passfail_resultstr` | Motivo del resultado de aprobación/fallo. |

<a id="lapi_getsessiondetails_begin"></a>

## Obtener los detalles de una sesión

```lua
local res = symini.getsessiondetails('mysessionname')
```

**Tabla devuelta:**

| Clave | Descripción |
|---|---|
| `huntmethod` | Método de escaneo. |
| `datetime` | Fecha y hora del escaneo. |
| `duration` | Duración del escaneo. |
| `targets` | Destino(s) del escaneo. |
| `targetdesc` | Descripción del destino. |
| `sourcedir` | Carpeta de código fuente de destino, si la hay. |
| `targetfile` | Archivo de destino, si lo hay. |
| `targeturl` | URL de destino, si la hay. |
| `vulncount` | Número de vulnerabilidades. |
| `attackcount` | Número de ataques (escaneos de registros de servidores web). |
| `ports` | Puertos de destino, si los hay. |
| `status` | Estado de la sesión. |
| `resultsdesc` | Descripción de los resultados. |
| `launcher` | Nombre de la herramienta que inició la sesión. |

<a id="lapi_emailreport_begin"></a>

## Enviar un informe por correo electrónico

```lua
local res = symini.emailreport({
  tracker = 'myemailtrackername',
  filename = 'myreport.pdf',
  subject = 'My Test Report'
})
```

| Clave | Descripción |
|---|---|
| `tracker` **(obligatoria)** | El nombre de un [gestor de correo electrónico](command-line.md#cli_trackers) que haya configurado. |
| `filename` **(obligatoria)** | Ruta completa del informe que se enviará. |
| `subject` | Asunto del correo electrónico. Predeterminado: `Syhunt Scanner Report`. |

**Tabla devuelta:**

| Clave | Descripción |
|---|---|
| `result` | `true` si se envió el correo electrónico. |
| `resultstr` | Estado, incluido cualquier mensaje de error. |
| `resultdbg` | Registro de depuración de la operación. |

<a id="lapi_prefupdate"></a>

## Actualizar las preferencias

| Función | Descripción |
|---|---|
| `symini.prefs_set(key, value [, targeturl])` | Establece una preferencia persistente, de forma global o para un destino. |
| `symini.prefs_get(key [, targeturl])` | Obtiene una preferencia persistente, de forma global o para un destino. |

Consulte [Preferencias](../reference/preferences.md) para ver los ID de preferencia disponibles.

```lua
-- Update a site preference
local res = symini.prefs_set('enabled', true, 'http://127.0.0.1')
-- Update a global preference
local res = symini.prefs_set('hybrid.report.company.logo.url', 'https://www.mydomain.com/mylogo.png')
if res.result == true then
  print('Preference updated.')
end
```

**Tabla devuelta:**

| Clave | Descripción |
|---|---|
| `result` | `true` si la operación tuvo éxito. |
| `resultstr` | Estado, incluido cualquier mensaje de error. |
| `value` | El valor de la preferencia (solo `prefs_get`). |

<a id="lapi_extras"></a>

## Otras funciones

| Función | Descripción |
|---|---|
| `symini.info.version` | La versión de Syhunt. |
| `symini.getsessionname()` | Devuelve un nombre de sesión aleatorio que puede usar para iniciar un escaneo. |
| `symini.getsessioncomparison(sessionname1, sessionname2)` | Devuelve una comparación de dos sesiones. |
| `symini.getsessionlist([maxdays])` | Devuelve la lista de sesiones anteriores. |
| `symini.runcmd(cmdname)` | Ejecuta un comando (consulte a continuación). |

Comandos disponibles para `symini.runcmd`:

| Comando | Efecto |
|---|---|
| `stop` | Detiene todos los procesos en ejecución de esta instalación de Syhunt. |
| `clearinc` | Borra la caché del escaneo incremental. |
| `clearpref` | Borra las preferencias globales. |
| `clearsite` | Borra las preferencias de sitio. |
| `cleartrack` | Elimina todos los gestores de incidencias. |

Encontrará más ejemplos, incluido el uso basado en objetos, en el [repositorio scantools](https://github.com/syhunt/scantools/tree/master/src).
