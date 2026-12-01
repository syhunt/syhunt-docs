# Reglas de Exclusión

> **Se aplica a:** Syhunt Hybrid 7.2

Las reglas de exclusión impiden que se reporten las vulnerabilidades que coinciden con ellas. Complementan los ID de exclusión (que aparecen al final de cada entrada de vulnerabilidad en un informe) cuando necesita suprimir un conjunto más amplio de hallazgos. Puede agregarlas:

- por destino, en la lista de exclusiones del destino (consulte [Escaneo Dinámico](dynamic-scanning.md#advanced_vulnignore));
- por repositorio, en un archivo `.vulnignore` (consulte [Escaneo de Código Fuente](code-scanning.md#advanced_vulnignore));
- de forma global, para todos los escaneos (consulte [Reglas globales](#global) más abajo).

## Sintaxis

Una regla comienza con `rule:` seguido de pares `parameter=value` separados por comas. Encierre un par entre comillas dobles si su valor contiene espacios o comas.

### Ejemplos

| Regla | Efecto |
|---|---|
| `rule:path=*,checkid=C-1603659845-9557` | Ignora cualquier vulnerabilidad con el ID de verificación `C-1603659845-9557`. |
| `rule:path=*,name=XSS` | Ignora cualquier vulnerabilidad que contenga "XSS" en su título. |
| `rule:path=/demo/*,name=XSS` | Ignora las vulnerabilidades que contienen "XSS" en el título y cuya ruta comienza por `/demo/`. |
| `rule:path=*,"name=Web Technology Disclosure"` | Ignora cualquier vulnerabilidad que contenga "Web Technology Disclosure" en su título. |
| `rule:path=/demo.php,lines=10` | *(SAST)* Ignora las vulnerabilidades de la línea 10 de `/demo.php`. |
| `rule:path=/demo.php,"lines=10,11"` | *(SAST)* Ignora las vulnerabilidades de las líneas 10 y 11 de `/demo.php`. |

### Parámetros

| Parámetro | Se compara con |
|---|---|
| `path` **(obligatorio)** | La ruta afectada. Admite los comodines `?` y `*`. |
| `checkid` | El ID de verificación de la vulnerabilidad. |
| `name` | El título de la vulnerabilidad. |
| `params` | El parámetro o los parámetros afectados. Separe varios parámetros con comas. |
| `risk` | El riesgo de la vulnerabilidad: `low`, `medium`, `high` o `info`. |
| `module` | El módulo que encontró la vulnerabilidad: `dyn` o `code`. Si se omite, la regla se aplica tanto a los hallazgos de Dynamic como a los de Code. |
| `lines` | La línea o las líneas de código fuente afectadas. Separe varias líneas con comas. |
| `cve` | Un ID de CVE entre las referencias CVE de la vulnerabilidad. |
| `cwe` | Un número de CWE entre las referencias CWE de la vulnerabilidad. |

<a id="global"></a>

## Reglas globales

Para crear reglas que se apliquen a todos los escaneos dinámicos o de código:

1. Abra la pantalla de conectores (![](../../images/menu.png) **Menu → Connectors**) y agregue un conector de tipo **List** llamado `VULNIGNORE-DAST` (para escaneos dinámicos) o `VULNIGNORE-SAST` (para escaneos de código).
2. Haga clic en el conector de la lista para agregar o editar sus reglas.
