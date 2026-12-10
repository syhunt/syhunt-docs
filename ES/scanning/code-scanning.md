# Escaneo de Código Fuente (SAST/MAST)

> **Se aplica a:** Syhunt Code 7.2

**Contenido**

- [Cómo realizar un escaneo de código](#code_begin)
- [Lenguajes compatibles](#languages)
- [Escanear desde la línea de comandos](#cli)
- [Evitar la interferencia del antivirus en los pipelines](#advanced_pipeline)
- [Evitar que se reporte una vulnerabilidad](#advanced_vulnignore)
- [Guías relacionadas](#related)

<a id="begin"></a>
<a id="code_begin"></a>

## Cómo realizar un escaneo de código

El escaneo de caja blanca (escaneo de código fuente) de Syhunt descubre muchas clases de vulnerabilidades de aplicaciones y resalta las áreas del código que necesitan revisión. Su análisis estático detecta una gran cantidad de tipos de vulnerabilidades, incluidas las 2025 CWE Top 25 Most Dangerous Software Weaknesses y los riesgos del OWASP Mobile Top 10, en muchos lenguajes de programación web y móviles.

<a id="languages"></a>

### Lenguajes compatibles: web

| Lenguaje | Frameworks y variantes |
|---|---|
| C# | Blazor, Razor Pages, ASP.NET Core MVC, ASP.NET Web Forms |
| ASP Classic | VBScript y JavaScript |
| Dart | |
| Java | JEE / JSP |
| JavaScript | Lado del cliente y del servidor, Node.js, Angular, AngularJS, React, Express.js, Koa.js |
| Kotlin | Ktor |
| Lua | ngx_lua, mod_lua, CGILua, Lua Pages |
| Object Pascal | Delphi XE y anteriores, Lazarus, DWS |
| Perl | Mojolicious, PSGI/Plack, CGI |
| PHP | |
| Python | CGI, Django, mod_python, WSGI |
| Ruby | Rails, ERB |
| TypeScript | Lado del cliente y del servidor, Node.js, Angular |
| VB | VB.NET, ASP.NET Web Forms |

<a id="languagesend"></a>
<a id="languagesmobile"></a>

### Lenguajes compatibles: móvil

| Lenguaje | Plataforma |
|---|---|
| Java | Android |
| Kotlin | Android |
| Swift | iOS |
| Objective-C, C y C++ | iOS |
| C# | .NET MAUI, Xamarin (Android/iOS) |
| Dart | Flutter (Android/iOS) |
| Object Pascal | Delphi XE |
| JavaScript | Incluidos Node.js, Angular, AngularJS, Express.js, Koa.js |

<a id="languagesmobileend"></a>

### Ejecución del escaneo

Siga estos pasos para ejecutar un escaneo de código fuente y generar un informe de vulnerabilidades:

1. [Habilite la Web UI](../installation/web-ui.md#firststeps), si aún no lo ha hecho.
2. En la Web UI de Syhunt, haga clic en el botón **New Scan** de Code.<br>![](../../images/code_icon.png)
3. Introduzca la URL del proyecto o el archivo que desea escanear.
4. *(Opcional)* Si introdujo una URL de proyecto, también puede introducir el nombre de una rama. Si lo deja en blanco, se utiliza la rama principal.
5. Seleccione un método de escaneo. Recomendamos **Application Code Scan (Default)**, que busca todas las vulnerabilidades con la configuración recomendada. Los métodos se explican en [Métodos de Escaneo](hunt-methods.md).
7. Seleccione un modo de motor o mantenga seleccionado el modo predeterminado. Consulte [Modos del Motor](engine-modes.md).
8. Haga clic en **Start Scan**.

Al finalizar el escaneo, haga clic en **View Report** para abrir los resultados como informe HTML, o en **Export** para descargarlos en el formato que prefiera.

![](../../images/code_genreport.png)

<a id="cli"></a>

### Escanear desde la línea de comandos

Consulte [Línea de Comandos: escaneos de código](../integrations/command-line.md#cli_code_begin).

<a id="end"></a>
<a id="advancedcode"></a>
<a id="advanced_pipeline"></a>

## Evitar la interferencia del antivirus en los pipelines

Al analizar un código de gran tamaño, Syhunt abre todos los archivos del repositorio. Si la protección antivirus en tiempo real está habilitada, el antivirus también analiza cada uno de esos archivos, lo que puede ralentizar considerablemente el escaneo.

En nuestras pruebas en una máquina con Microsoft Defender, escanear un repositorio PHP de unos 10.000 archivos tardó 10 minutos más y consumió un 25 % más de CPU debido al Antimalware Service (`MsMpEng.exe`). En un pipeline de CI/CD, esos 10 minutos importan.

La solución es agregar una exclusión de tipo **Proceso** en Defender. Una exclusión de proceso impide que el antivirus analice los archivos que abre el proceso de Syhunt; una exclusión de *archivo*, en cambio, solo excluye el propio ejecutable.

Para agregar una exclusión de proceso en Microsoft Defender:

1. Abra **Inicio → Configuración**.
2. En **Privacidad y seguridad**, seleccione **Protección antivirus y contra amenazas**.
3. En **Configuración de antivirus y protección contra amenazas**, seleccione **Administrar la configuración**.
4. En **Exclusiones**, seleccione **Agregar o quitar exclusiones** y luego elija **Proceso**.
5. Introduzca la ruta completa del escáner de Syhunt Code, `C:\Program Files\Syhunt Hybrid\ScanCode.exe`, y haga clic en **Agregar**.

Si utiliza otro producto antivirus, consulte su documentación para encontrar la configuración equivalente.

<a id="advanced_vulnignore"></a>

## Evitar que se reporte una vulnerabilidad

Para suprimir hallazgos específicos, cree un archivo `.vulnignore` en la raíz del repositorio o del directorio que se escanea. Escriba un ID o una regla de exclusión por línea.

![](../../images/code_vulnignore.png)

Cada entrada de vulnerabilidad de un informe termina con su ID de exclusión. Los ID de exclusión son la forma más sencilla y recomendada de suprimir un hallazgo. Para escenarios más amplios, puede escribir [reglas de exclusión](ignore-rules.md).

<a id="related"></a>
<a id="sysreq_begin"></a>

## Guías relacionadas

- [Métodos de Escaneo](hunt-methods.md): elija el método de escaneo adecuado.
- [Programación de Escaneos](scheduling.md): ejecute escaneos automáticamente.
- [Informes](reporting.md): personalice los informes.
- [Especificaciones Técnicas](../reference/technical-specifications.md#specsbegin): requisitos del sistema.
