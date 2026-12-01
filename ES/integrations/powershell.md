# PowerShell

> **Se aplica a:** Syhunt Hybrid 6.9.17

Puede ejecutar escaneos de Syhunt desde scripts de PowerShell, lo que facilita incorporar Syhunt Dynamic, Syhunt Code y Syhunt Mobile a su pipeline de entrega continua y a otras automatizaciones. El instalador de Syhunt Hybrid agrega en Windows un **módulo de PowerShell de Syhunt**, con funciones para iniciar escaneos, obtener informes y resultados y realizar pruebas de aprobación/fallo.

![](../../images/integrations_powershell.png)

## Agregar Syhunt a un script

Inserte código como el siguiente en el punto adecuado de su script de PowerShell:

<a id="examples"></a>

```powershell
# SAST: scan the current directory/repository
Start-CodeScan -pfcond "medium"

# SAST: scan a remote repository
$MyProject = @{
  target = 'https://github.com/syhunt/vulnphp.git';
  branch = 'main';
  pfcond = 'medium';
  output = 'report.pdf'
}
Start-CodeScan @MyProject

# DAST: scan a URL
$MyWebsite = @{
  target = 'https://www.somewebsite.com';
  pfcond = 'medium';
  output = 'report.pdf'
}
Start-DynamicScan @MyWebsite
```

<a id="examplesend"></a>
<a id="dynamicscan"></a>

## `Start-DynamicScan`

Inicia un escaneo de Syhunt Dynamic.

| Parámetro | Descripción |
|---|---|
| `target` **(obligatorio)** | La URL que se escaneará, por ejemplo `http://www.somesite.com`. |
| `huntmethod` | El [método de escaneo](../scanning/hunt-methods.md) que se utilizará. Si se omite, se utiliza el método predeterminado. |
| `pfcond` | Hace que el script termine con un código de error cuando se cumple una condición. Consulte [Condiciones de aprobación/fallo](#pfcond). |
| `tracker` | El nombre de un gestor existente, o un gestor definido sobre la marcha, que recibirá un resumen de las vulnerabilidades encontradas. Consulte los [ejemplos](issue-trackers.md#tracker_submit). |
| `output` | Nombre del archivo de salida, por ejemplo `report.pdf` o `report.html`. |
| `outputex` | Un segundo nombre de archivo de salida, por ejemplo `export.json`. |
| `verbmode` | `$false` de forma predeterminada. Establézcalo en `$true` para obtener una salida detallada (más allá de los errores y la información básica). |
| `genrep` | `$true` de forma predeterminada. Establézcalo en `$false` para no generar un archivo de salida. |
| `redirIO` | `$true` de forma predeterminada. Establézcalo en `$false` para dejar de redirigir la entrada y la salida del escáner a la consola. |
| `timelimit` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. El escaneo se cancela al alcanzar el límite. Sin límite de forma predeterminada. |

`output` y `outputex` admiten todos los formatos de salida compatibles con Syhunt. Los archivos se guardan en el directorio de trabajo actual, a menos que indique una ruta completa.

```powershell
# Example 1: one line
Start-DynamicScan -target 'https://www.somewebsite.com' -pfcond 'fail-if:risk=mediumup'

# Example 2: parameters in a hashtable
$MyWebsite = @{
  target = 'https://www.somewebsite.com';
  pfcond = 'medium';
  output = 'report.pdf'
}
Start-DynamicScan @MyWebsite
```

<a id="dynamicscanend"></a>
<a id="codescan"></a>

## `Start-CodeScan`

Inicia un escaneo de Syhunt Code. Todos los parámetros son opcionales.

| Parámetro | Descripción |
|---|---|
| `target` | La URL de un repositorio, o una carpeta o un archivo de código fuente local. Si se omite, se escanea el directorio de trabajo actual. |
| `branch` | La rama que se escaneará. Si se omite, el cliente Git obtiene la rama predeterminada. |
| `huntmethod` | El [método de escaneo](../scanning/hunt-methods.md) que se utilizará. Si se omite, se utiliza el método predeterminado. |
| `pfcond` | Hace que el script termine con un código de error cuando se cumple una condición. Consulte [Condiciones de aprobación/fallo](#pfcond). |
| `tracker` | El nombre de un gestor existente, o un gestor definido sobre la marcha, que recibirá un resumen de las vulnerabilidades encontradas. Consulte los [ejemplos](issue-trackers.md#tracker_submit). |
| `output` | Nombre del archivo de salida, por ejemplo `report.pdf` o `report.html`. |
| `outputex` | Un segundo nombre de archivo de salida, por ejemplo `export.json`. |
| `verbmode` | `$false` de forma predeterminada. Establézcalo en `$true` para obtener una salida detallada. |
| `genrep` | `$true` de forma predeterminada. Establézcalo en `$false` para no generar un archivo de salida. |
| `redirIO` | `$true` de forma predeterminada. Establézcalo en `$false` para dejar de redirigir la entrada y la salida del escáner a la consola. |
| `timelimit` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. Sin límite de forma predeterminada. |

```powershell
# Example 1: scan the current directory/repository
Start-CodeScan -pfcond "medium"

# Example 2: scan a remote Git repository
Start-CodeScan -target "https://github.com/someuser/somerepo.git" -huntmethod "normal" -pfcond "medium"

# Example 3: scan an Azure DevOps Services project
Start-CodeScan -target "https://dev.azure.com/user/projectname" -huntmethod "normal" -pfcond "medium"

# Example 4: scan a specific local folder
Start-CodeScan -target "C:\www\" -huntmethod "normal" -pfcond "medium"
```

<a id="codescanend"></a>
<a id="pfcond"></a>

## Condiciones de aprobación/fallo

| Condición | Falla si… |
|---|---|
| `high` o `fail-if:risk=high` | se encuentra una vulnerabilidad o amenaza de riesgo alto (High). |
| `medium` o `fail-if:risk=mediumup` | se encuentra una vulnerabilidad o amenaza de riesgo medio (Medium) o alto (High). |
| `low` o `fail-if:risk=lowup` | se encuentra una vulnerabilidad o amenaza de riesgo bajo (Low), medio (Medium) o alto (High). |

## Solución de problemas

**"Script.ps1 cannot be loaded because running scripts is disabled on this system"**

Inicie PowerShell como administrador y permita la ejecución de scripts:

```powershell
Set-ExecutionPolicy RemoteSigned
```

**"The term 'Start-CodeScan' is not recognized…"**

El módulo de Syhunt no está cargado. Ejecute `Import-Module Syhunt` y vuelva a llamar a la función.

<a id="autoload"></a>

## Carga automática del módulo

En Windows 10 y versiones posteriores, el módulo de Syhunt se carga automáticamente.

En Windows 7, ejecute `Import-Module Syhunt` antes de llamar a las funciones de Syhunt, o agréguelo a su perfil de PowerShell para que se cargue siempre:

1. Vaya a la carpeta de su perfil de PowerShell. De forma predeterminada, el perfil es:
   ```
   C:\Documents and Settings\User\My Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
   ```
2. Cree el archivo `Microsoft.PowerShell_profile.ps1`.
3. Agregue la línea `Import-Module Syhunt` y guarde el archivo.
