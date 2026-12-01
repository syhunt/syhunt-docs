# API Web

> **Se aplica a:** Syhunt Hybrid 6.9.8.2

**Contenido**

- [Introducción](#wapi_intro_begin)
- [Iniciar un escaneo dinámico](#wapi_dynamic_begin)
- [Iniciar un escaneo de código fuente](#wapi_code_begin)
- [Obtener los resultados](#wapi_getresults_begin)

<a id="wapi_intro_begin"></a>

## Introducción

Syhunt Hybrid Platinum incluye una API web sencilla para iniciar escaneos dinámicos y de código fuente y para obtener el estado, el informe y el registro de una sesión de escaneo. Las solicitudes son solicitudes `POST` con un cuerpo JSON, y las respuestas son JSON, excepto cuando se solicita un informe, que se devuelve en XML o JSON.

Las mismas operaciones están disponibles desde Lua; consulte la [API Lua](lua-api.md).

### Antes de empezar

Asegúrese de que el servidor de la API de Syhunt esté en ejecución y de que dispone de una clave de API.

- **Linux:** inicie el servidor de la API con `scancore -apisignal:start` y genere una clave de API con `scancore -apikeygen`.
- **Windows:** en la carpeta de instalación de Syhunt (normalmente `C:\Program Files\Syhunt Hybrid\`), abra la subcarpeta `Server` y haga doble clic en el ejecutable `nginx` para iniciar el servidor. Para obtener una clave de API, abra Syhunt Hybrid y elija **Help → View Web API Key**.

  ![](../../images/hybrid_viewwebapikey.png)

Luego abra `http://localhost:8017/` y compruebe que ve la página predeterminada de NGINX. La API se sirve en:

- `http://<hostname>:8017/syhunt/launch.lua`
- `http://<hostname>:8017/syhunt/results.lua`

Cada solicitud a estos endpoints debe incluir una clave de API válida en su cuerpo (`apikey`).

<a id="wapi_dynamic_begin"></a>

## Iniciar un escaneo dinámico

**Endpoint:** `POST /syhunt/launch.lua`

```json
{
  "sessionname": "Test",
  "starturl": "http://127.0.0.1",
  "huntmethod": "appscan",
  "reporttemplate": "Complete",
  "apikey": "YOUR_API_KEY"
}
```

| Clave | Descripción |
|---|---|
| `starturl` **(obligatoria)** | La URL de destino. |
| `apikey` **(obligatoria)** | Su clave de la API web de Syhunt (consulte [Antes de empezar](#wapi_intro_begin)). |
| `sessionname` | Un nombre de sesión único y alfanumérico. Si se omite, se genera uno aleatorio. |
| `huntmethod` | Un nombre de [método de escaneo](../scanning/hunt-methods.md) válido. |
| `reporttemplate` | Una plantilla de informe: `Standard`, `Comparison`, `Compliance` o `Complete`. |
| `reportgl` | Si es `true`, devuelve una salida JSON en formato GitLab. |
| `timelimit` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. El escaneo se cancela al alcanzarlo. Sin límite de forma predeterminada. |

**Respuesta:**

```json
{
  "huntmethod": "appscan",
  "pid": 5108,
  "result": true,
  "resultstr": "",
  "sessionname": "Test",
  "sessiontype": "dynamic"
}
```

<a id="launchresponse"></a>

| Clave | Descripción |
|---|---|
| `pid` | Un ID de proceso único para el escaneo en ejecución. |
| `result` | `true` si se inició el escaneo; `false` si no pudo iniciarse. |
| `resultstr` | Si `result` es `false`, una descripción del error. |
| `sessionname` | El nombre de sesión del escaneo. Si no proporcionó uno, es el nombre generado. Utilícelo en solicitudes posteriores para obtener los resultados. |
| `sessiontype` | El tipo de sesión: `dynamic` o `code`. |

<a id="wapi_code_begin"></a>

## Iniciar un escaneo de código fuente

**Endpoint:** `POST /syhunt/launch.lua`

Carpeta local:

```json
{
  "sessionname": "Test",
  "sourcetarget": "P:\\Private\\MyWebApp\\",
  "huntmethod": "normal",
  "reporttemplate": "Complete",
  "apikey": "YOUR_API_KEY"
}
```

URL de repositorio:

```json
{
  "sessionname": "Test",
  "sourcetarget": "https://github.com/drnic/php-helloworld.git",
  "sourcebranch": "master",
  "huntmethod": "normal",
  "reporttemplate": "Complete",
  "apikey": "YOUR_API_KEY"
}
```

| Clave | Descripción |
|---|---|
| `sourcetarget` **(obligatoria)** | Una carpeta local o una URL de Git. |
| `apikey` **(obligatoria)** | Su clave de la API web de Syhunt. |
| `sourcebranch` | La rama que se escaneará, para URL de repositorios. |
| `sessionname`, `huntmethod`, `reporttemplate`, `reportgl`, `timelimit` | Igual que para los [escaneos dinámicos](#wapi_dynamic_begin). |

**Respuesta:**

```json
{
  "huntmethod": "normal",
  "pid": 4476,
  "result": true,
  "resultstr": "",
  "sessionname": "Test2",
  "sessiontype": "code"
}
```

Las claves de la respuesta son las mismas que para los [escaneos dinámicos](#launchresponse).

<a id="wapi_getresults_begin"></a>

## Obtener los resultados

Todas las solicitudes de resultados se envían a **`POST /syhunt/results.lua`** y admiten:

| Clave | Descripción |
|---|---|
| `sessionname` **(obligatoria)** | La sesión cuyos resultados desea obtener. |
| `resulttype` **(obligatoria)** | `status`, `report_xml`, `report_json` o `session_log`. |
| `apikey` **(obligatoria)** | Su clave de la API web de Syhunt. |

### Estado

```json
{
  "sessionname": "Test",
  "resulttype": "status",
  "apikey": "YOUR_API_KEY"
}
```

**Respuesta:**

```json
{
  "report_xml_available": true,
  "report_json_available": true,
  "session_log_available": true,
  "sessionname": "Test",
  "status": "Completed"
}
```

| Clave | Descripción |
|---|---|
| `report_xml_available` | `true` si hay un informe XML disponible. |
| `report_json_available` | `true` si hay un informe JSON disponible. |
| `session_log_available` | `true` si hay un registro del escaneo disponible. |
| `status` | El estado de la sesión: `Scanning`, o `Completed` una vez finalizado el escaneo. |

### Informe

Solicite `report_xml` o `report_json`:

```json
{
  "sessionname": "Test",
  "resulttype": "report_xml",
  "apikey": "YOUR_API_KEY"
}
```

Con `report_xml`, el cuerpo de la respuesta es el informe del escaneo en XML:

```xml
<?xml version="1.0"?>
<report>
  <report_title>Syhunt Scanner Report</report_title>
  <!-- ... -->
  <scanner_version>6.5.0.0</scanner_version>
</report>
```

### Registro

```json
{
  "sessionname": "Test",
  "resulttype": "session_log",
  "apikey": "YOUR_API_KEY"
}
```

El cuerpo de la respuesta es el registro del escaneo, en texto sin formato.
