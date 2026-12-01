# Preferencias

Esta página enumera las principales preferencias de Syhunt Hybrid que puede establecer desde la [línea de comandos](../integrations/command-line.md#cli_prefs). Las preferencias son **globales** (afectan a todos los escaneos y destinos) o **específicas de un sitio** (se aplican a la URL de una aplicación web).

> [!NOTE]
> Los cambios no afectan a los escaneos que ya están en ejecución; se aplican a los escaneos que se inicien después. Las preferencias establecidas con `scancore` son persistentes y afectan a todos los escaneos futuros.

**Contenido**

- [Establecer valores desde la CLI](#values)
- [Preferencias de sitio](#prefs_site)
- [Preferencias de Dynamic](#prefs_dynamic)
- [Preferencias de Code](#prefs_code)
- [Preferencias de Forensic](#prefs_forensic)
- [Otras preferencias de Hybrid](#prefs_hybrid)
- [Preferencias de los gestores de incidencias](#prefs_tracker)

<a id="values"></a>

## Establecer valores desde la CLI

Con `scancore -prefset` y `scancore -tracker:set`, establezca el valor según el tipo de la preferencia:

| Tipo | Cómo establecerlo |
|---|---|
| **boolean** | `-v:true` o `-v:false` |
| **string** | `-v:value`, `-v:"my value"` o `-vsecret` (para contraseñas) |
| **integer** | `-v:1000` |
| **stringlist** | `-fromfile:mylistfile.lst` para leer los valores de un archivo; `-v:[string1],[string2],[etc]` para indicar varias cadenas; o `-v:value` / `-v:"my value"` para una sola línea |

Establecer un valor del tipo incorrecto produce un error, lo que protege las preferencias de cambios accidentales:

```
scancore -prefset:hybrid.report.company.logo.urldark -v:true
Error: Invalid type (provided boolean, must be string)

scancore -tg:http://127.0.0.1 -prefset:enabled -v:1
Error: Invalid type (provided integer, must be boolean)
```

Algunos detalles:

- **Listas de cadenas:** en `-v:[value1],[value2],[value3]`, cada valor entre corchetes se convierte en una línea independiente, por lo que se almacena así:
  ```
  value1
  value2
  value3
  ```
- **Espacios:** escriba entre comillas dobles los valores que contienen espacios, por ejemplo `-v:"my value"` o `-v:"[my value1],[my value2]"`. No utilice comillas simples.
- **Secretos:** `-vsecret` pide el valor dos veces, ocultando lo que escribe, de modo que los valores sensibles, como las contraseñas, quedan confirmados y nunca aparecen en la línea de comandos.
- **Archivos:** en Windows, el archivo que se pasa a `-fromfile` puede estar en la carpeta actual o indicarse con su ruta completa. En Linux, indique siempre la ruta completa, por ejemplo `-fromfile:/path/to/mylistfile.lst`.

Utilice `-prefprint` para mostrar el valor actual de cualquier preferencia. Para ver ejemplos de cómo establecer preferencias globales y específicas de un sitio, consulte [Línea de Comandos: modificación de las preferencias](../integrations/command-line.md#cli_prefs_exbegin).

---

<a id="prefs_site"></a>

## Preferencias de sitio

Las preferencias específicas de un sitio se establecen con `scancore -prefset` más el parámetro `-tg`, que indica el destino ([ejemplos](../integrations/command-line.md#cli_prefs)). Se aplican solo a ese destino, pero a todos sus escaneos DAST, independientemente de cómo se inicien: el comando `scanurl`, la Web UI, la API REST, la API Lua, el módulo de PowerShell o la interfaz clásica.

Cómo se distinguen los destinos:

- **Las rutas distintas son destinos distintos.** Por ejemplo, `scancore -tg:http://127.0.0.1 -prefset:enabled -v:true` y `scancore -tg:http://127.0.0.1/demo/ -prefset:enabled -v:true` se almacenan por separado, aunque la URL base sea la misma. Cuando ejecuta `scanurl <url>`, se utilizan las preferencias que coinciden con la ruta de esa URL.
- **Los protocolos y puertos distintos son destinos distintos.** `https://example.com`, `http://example.com` y `http://example.com:8080` tienen cada uno sus propias preferencias.
- **¿Necesita varios perfiles para la misma URL?** Agregue un parámetro marcador, como `?syhunt_ref=1`, `?syhunt_ref=2`, etc. La aplicación escaneada lo ignora, pero Syhunt trata cada variante como un destino independiente.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `enabled` | boolean | **true** (predeterminado): habilita las preferencias de sitio para la URL de destino. Es un interruptor general.<br>**false**: desactiva todas las preferencias de sitio y utiliza solo la configuración predeterminada. |
| `name` | string | Nombre descriptivo del sitio web de destino (por ejemplo, Sitio web de mi empresa). Este nombre se muestra en la interfaz de usuario de Syhunt y no afecta a los escaneos. |
| `critlevel` | string | Nivel de criticidad. Los valores válidos son: **undefined** (no definido), **none** (no crítico), **low**, **medium**, **high**, **critical**. Esta información se muestra en la interfaz de usuario de Syhunt y no afecta a los escaneos. Predeterminado: **undefined**. |
| `dynamic.augmented.detectoob` | boolean | **true** (predeterminado): habilita la ejecución de [OAST](technical-specifications.md#OAST) con Syhunt Signal (recomendado). Esto permite a Syhunt detectar vulnerabilidades fuera de banda (out-of-band).<br>**false**: desactiva todas las pruebas OAST. |
| `dynamic.augmented.scanclisource` | boolean | **true** (predeterminado): habilita la ejecución de SAST contra el JavaScript del lado del cliente con Syhunt Code.<br>**false**: desactiva todas las pruebas SAST dentro del DAST. |
| `dynamic.advanced.performdos` | boolean | **true** (predeterminado): habilita la ejecución de pruebas de DoS (denegación de servicio) contra la aplicación web de destino. Los ataques DoS buscan interrumpir el funcionamiento normal de una aplicación web explotando vulnerabilidades o saturando sus recursos, de modo que quede inaccesible para los usuarios legítimos.<br>**false**: desactiva todas las pruebas de DoS. |
| `dynamic.advanced.performauthforce` | boolean | **true** (predeterminado): realiza fuerza bruta contra la autenticación. Si está habilitado, Syhunt probará automáticamente nombres de usuario y contraseñas de uso común en todas las áreas de la aplicación web que soliciten credenciales.<br>**false**: desactiva la fuerza bruta contra la autenticación. |
| `dynamic.advanced.forcewebrootstruct` | boolean | **true** (predeterminado): incluye siempre la raíz web en la fuerza bruta de la estructura.<br>**false**: excluye la raíz web de la fuerza bruta de la estructura. Esto significa que, si la URL de destino es `https://example.com/demo/`, la fuerza bruta se dirigirá a `https://example.com/demo/*`, pero no a `https://example.com/*` |
| `dynamic.advanced.incrementalscan` | string | Escaneo incremental. Valores aceptados: **auto** (predeterminado) o **disabled**. Desactivar el escaneo incremental hace que los escaneos futuros sean más lentos, porque el escáner no aprovechará los datos de escaneos anteriores para acelerar los siguientes. |

### Tecnologías web

Syhunt Dynamic puede ejecutar pruebas adaptadas a las tecnologías que utiliza una aplicación web, lo que acelera las pruebas. De forma predeterminada, detecta estas tecnologías automáticamente, por lo que la mayoría de estas opciones tienen el valor predeterminado `auto`.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.webtech.slang` | string | El principal lenguaje de scripting del lado del servidor de la aplicación web de destino. Conocer de antemano el lenguaje de programación permite a Syhunt optimizar el escaneo y realizar solo las verificaciones relevantes para el lenguaje que utiliza la aplicación de destino. El valor predeterminado es: **auto**. |

Valores aceptados para `dynamic.webtech.slang`:

| Valor | Significado |
|---|---|
| `auto` | Syhunt determinará automáticamente el lenguaje que utiliza el destino mediante sus capacidades de identificación (fingerprinting). |
| `lang.asp` | La aplicación de destino utiliza ASP clásico. |
| `lang.aspx` | La aplicación de destino utiliza ASP.NET. |
| `lang.java` | La aplicación de destino utiliza Java o JSP (Java Server Pages). |
| `lang.kotlin` | La aplicación de destino utiliza Kotlin. |
| `lang.ssjs` | La aplicación de destino utiliza JavaScript del lado del servidor, como NodeJS o similar. |
| `lang.lua` | La aplicación de destino utiliza Lua o LuaJIT. |
| `lang.perl` | La aplicación de destino utiliza Perl. |
| `lang.php` | La aplicación de destino utiliza PHP. |
| `lang.python` | La aplicación de destino utiliza Python. |
| `lang.ruby` | La aplicación de destino utiliza Ruby o RoR. |

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.webtech.server` | string | El software de servidor web de la aplicación web de destino. Conocer de antemano el software del servidor permite a Syhunt optimizar el escaneo y realizar solo las verificaciones relevantes para el servidor que utiliza la aplicación de destino. El valor predeterminado es: **auto**. |

Valores aceptados para `dynamic.webtech.server`:

| Valor | Significado |
|---|---|
| `auto` | Syhunt determinará automáticamente el software de servidor que utiliza el destino mediante sus capacidades de identificación (fingerprinting). |
| `server.apache` | La aplicación de destino utiliza Apache. |
| `server.tomcat` | La aplicación de destino utiliza Apache Tomcat. |
| `server.iis` | La aplicación de destino utiliza Microsoft IIS. |
| `server.nginx` | La aplicación de destino utiliza Nginx u OpenResty. |

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.webtech.os` | string | El sistema operativo de la aplicación web de destino. Conocer de antemano el sistema operativo permite a Syhunt optimizar el escaneo y realizar solo las verificaciones relevantes para el sistema operativo que utiliza la aplicación de destino. El valor predeterminado es: **auto**. |

Valores aceptados para `dynamic.webtech.os`:

| Valor | Significado |
|---|---|
| `auto` | Syhunt determinará automáticamente el sistema operativo del destino mediante sus capacidades de identificación (fingerprinting). |
| `os.bsd` | La aplicación de destino se ejecuta sobre BSD. |
| `os.linux` | La aplicación de destino se ejecuta sobre una distribución Linux. |
| `os.solaris` | La aplicación de destino se ejecuta sobre Solaris. |
| `os.unix` | La aplicación de destino se ejecuta sobre Unix. |
| `os.windows` | La aplicación de destino se ejecuta sobre Windows. |

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.webtech.datsql` | string | La principal base de datos SQL o NoSQL que utiliza la aplicación web de destino. Conocer de antemano la base de datos permite a Syhunt optimizar el escaneo y realizar solo las verificaciones relevantes para la base de datos que utiliza la aplicación de destino. El valor predeterminado es: **auto**. |

Valores aceptados para `dynamic.webtech.datsql`:

| Valor | Significado |
|---|---|
| `auto` | Syhunt determinará automáticamente la base de datos del destino mediante sus capacidades de identificación (fingerprinting). |
| `db.sql.access` | La aplicación de destino utiliza una base de datos Microsoft Access. |
| `db.sql.db2` | La aplicación de destino utiliza DB2. |
| `db.sql.informix` | La aplicación de destino utiliza Informix. |
| `db.nosql.mongodb` | La aplicación de destino utiliza MongoDB. |
| `db.sql.mysql` | La aplicación de destino utiliza MariaDB o MySQL. |
| `db.sql.oracle` | La aplicación de destino utiliza una base de datos Oracle. |
| `db.sql.postgresql` | La aplicación de destino utiliza PostgreSQL. |
| `db.sql.sqlserver` | La aplicación de destino utiliza Microsoft SQL Server. |
| `db.sql.sqlite` | La aplicación de destino utiliza una base de datos SQLite. |

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.webtech.haswaf` | string | El estado de presencia de un WAF en la aplicación web de destino. El valor predeterminado es: **auto**. |

Valores aceptados para `dynamic.webtech.haswaf`:

| Valor | Significado |
|---|---|
| `auto` | Syhunt determinará automáticamente si hay un WAF. |
| `inactive` | No hay ningún WAF. |
| `active` | Hay un WAF. |
| `ipbypass` | Hay un WAF con una regla de omisión por IP. |

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.webtech.waf` | string | El fabricante del WAF activo. El valor predeterminado es: **auto**. |

Valores aceptados para `dynamic.webtech.waf`:

| Valor | Significado |
|---|---|
| `auto` | Syhunt intentará determinar automáticamente el fabricante del WAF. |
| `waf.akamai` | Akamai |
| `waf.aws` | AWS |
| `waf.barracuda` | Barracuda |
| `waf.cloudflare` | CloudFlare |
| `waf.f5` | F5 |
| `waf.fortinet` | Fortinet |
| `waf.imperva` | Imperva |
| `waf.msazureappgat` | Microsoft Azure Application Gateway |
| `waf.modsecurity` | ModSecurity |
| `waf.nginx` | Nginx |
| `waf.ogasec` | OGASEC |
| `waf.radware` | Radware |
| `waf.sucuri` | Sucuri |
| `waf.unknown` | Otro |

### Deducción de versiones de tecnologías

Syhunt Dynamic también puede deducir qué tecnologías y versiones de componentes ejecuta un servidor web, analizando diversos aspectos de la aplicación y de sus respuestas. Esto le permite conocer la pila tecnológica sin que usted tenga que indicarla, para realizar pruebas más exhaustivas.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.webtech.guess.enabled` | boolean | **true** (predeterminado): intenta detectar las versiones del software del servidor web mediante Syhunt HunterSense, incluso si el banner y las firmas están ocultos (recomendado). Es un interruptor general.<br>**false**: desactiva la deducción del software del servidor web. |
| `dynamic.webtech.guess.apache` | boolean | **true** (predeterminado): detecta la versión de Apache.<br>**false**: desactiva la deducción de la versión de Apache. |
| `dynamic.webtech.guess.nginx` | boolean | **true** (predeterminado): detecta la versión de Nginx.<br>**false**: desactiva la deducción de la versión de Nginx. |
| `dynamic.webtech.guess.php` | boolean | **true** (predeterminado): detecta la versión de PHP.<br>**false**: desactiva la deducción de la versión de PHP. |
| `dynamic.webtech.guess.phusion` | boolean | **true** (predeterminado): detecta la versión de Phusion Passenger.<br>**false**: desactiva la deducción de la versión de Phusion Passenger. |
| `dynamic.webtech.guess.modssl` | boolean | **true** (predeterminado): detecta la versión de ModSSL.<br>**false**: desactiva la deducción de la versión de ModSSL. |
| `dynamic.webtech.guess.openssl` | boolean | **true** (predeterminado): detecta la versión de OpenSSL.<br>**false**: desactiva la deducción de la versión de OpenSSL. |

### Alcance del rastreo

Estas opciones restringen hasta dónde explora el rastreador de Syhunt Dynamic. De forma predeterminada no hay límites de rastreo, por lo que el escáner puede explorar un sitio en profundidad; aun así, aplica reglas integradas (Syhunt las llama *optimizaciones*) que lo guían por la estructura y el contenido del sitio y aceleran el mapeo.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.crawling.limitdepth` | boolean | **true**: utiliza un límite de profundidad. Es un interruptor general.<br>**false** (predeterminado): desactiva el límite de profundidad. |
| `dynamic.crawling.maxdepth` | integer | Profundidad máxima (requiere que el límite de profundidad esté habilitado). Predeterminado: **0**, que significa sin límite. |
| `dynamic.crawling.limittobase` | boolean | **true**: limita el rastreo a la ruta de la URL de inicio y a las URL permitidas específicamente. Es un interruptor general.<br>**false** (predeterminado): desactiva la limitación del rastreo a la ruta de la URL de inicio y a las rutas permitidas específicamente. Si habilita esta opción y, por ejemplo, su destino es `https://example.com/demo/` y la aplicación enlaza a `https://example.com/test/`, /test/ se ignorará. Como las rutas de las aplicaciones web suelen estar entrelazadas, esto restringiría demasiado el escaneo; por eso esta opción está desactivada de forma predeterminada. |
| `dynamic.lists.ignore.allowedpaths` | stringlist | Rutas cuyo rastreo está permitido (por ejemplo, /store/login.php). Predeterminado: lista vacía. |

Las siguientes listas no requieren que se habilite ningún interruptor general:

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.lists.starturls` | stringlist | URL de inicio adicionales (por ejemplo, /url1.php,/url2.php). De forma predeterminada, Syhunt Dynamic utiliza como punto de partida del escaneo la ruta que forma parte de la URL de destino que usted proporciona. Sin embargo, esta clave permite incluir rutas de inicio adicionales. Por ejemplo, si su destino es `https://example.com/demo/` y también desea incluir **/demov2/** y **/demov3/** en el escaneo, aunque no estén enlazadas directamente desde **/demo/**, agregar estas rutas a esta lista garantiza que también se escaneen. Predeterminado: lista vacía. |
| `dynamic.lists.ignore.urls` | stringlist | Rutas que se ignorarán (por ejemplo, /about1.php,/about2.php). Predeterminado: lista vacía. |
| `dynamic.lists.ignore.logoutpaths` | stringlist | Rutas de cierre de sesión que se ignorarán (por ejemplo, /logout.php). Predeterminado: lista vacía. Syhunt Dynamic ya viene preconfigurado para detectar las rutas de cierre de sesión más comunes. |
| `dynamic.lists.ignore.form.names` | stringlist | Formularios que se ignorarán por nombre (por ejemplo, search1,search2). Predeterminado: lista vacía. |

### Autenticación

Estas opciones habilitan la autenticación mediante formulario web, los métodos de autenticación del servidor como Basic y Bearer, o ambos. Consulte [Escaneo Autenticado](../scanning/authenticated-scanning.md).

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.formauth.type` | string | Tipo de autenticación mediante formulario. Los valores aceptados son: **None**, **Standard**, **Smart**, **Recorder**, **Selenium-Auto**, **Selenium-JS**, **Basic**, **Bearer**, **Digest** y **NTLM**. El valor predeterminado es Standard, lo que significa que la autenticación mediante formulario está habilitada. La autenticación mediante formulario permanece habilitada siempre que los campos de usuario y contraseña del formulario no estén vacíos. |
| `dynamic.formauth.username` | string | Usuario del formulario. Predeterminado: vacío. |
| `dynamic.formauth.password` | string | Contraseña del formulario. Predeterminado: vacío. |
| `dynamic.formauth.token.encrypted` | string | Token para la autenticación Bearer. Predeterminado: vacío. |
| `dynamic.formauth.script.recorderjson.encrypted` | stringlist | [JSON de Recorder para la autenticación](../scanning/authenticated-scanning.md#auth_recorder). Predeterminado: vacío. Este JSON solo se utiliza si el tipo de autenticación mediante formulario es Recorder. |
| `dynamic.formauth.script.seleniumjs.encrypted` | stringlist | [Script de Selenium en Node.JS para la autenticación](../scanning/authenticated-scanning.md#auth_selenium). Predeterminado: vacío. Este script solo se utiliza si el tipo de autenticación mediante formulario es Selenium-JS. |
| `dynamic.lists.cookies` | stringlist | Cookies de sesión (por ejemplo, ck1=value;ck=value). Predeterminado: vacío. |
| `dynamic.lists.cookiesforced` | stringlist | Cookies forzadas (por ejemplo, ck1=value;ck=value). Predeterminado: vacío. |

### Lista de vulnerabilidades ignoradas

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.lists.ignore.vulnsbyrules` | stringlist | Vulnerabilidades que se ignorarán (por ID o regla) (por ejemplo, vuln:v1:dast-my.js-xss-748). Predeterminado: vacío. |

<a id="prefs_dynamic"></a>

## Preferencias de Dynamic

Las preferencias de Dynamic son globales: se aplican a todos los escaneos DAST, independientemente de cómo se inicien (el comando `scanurl`, la Web UI, la API REST, la API Lua, el módulo de PowerShell o la interfaz clásica).

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.checks.dos` | boolean | **true** (predeterminado): realiza pruebas de DoS (denegación de servicio).<br>**false**: desactiva las pruebas de DoS. |

### Emulación del navegador

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.emulation.redirect.autofollowinstarturl` | boolean | **true** (predeterminado): gestiona automáticamente las redirecciones a otro dominio en la URL de inicio.<br>**false**: desactiva el procesamiento de redirecciones a otro dominio. |
| `dynamic.emulation.mode` | string | Modo de emulación del navegador. Opciones válidas: **Chrome**, **Edge**, **Firefox**, **MSIE**, **Opera**, **Safari**. El valor predeterminado es Chrome. |
| `dynamic.emulation.javascript.execution` | boolean | **true** (predeterminado): habilita la emulación de JavaScript.<br>**false**: desactiva por completo la ejecución y la emulación de JavaScript. |
| `dynamic.emulation.javascript.simuser` | boolean | **true** (predeterminado): simula la interacción del usuario (pulsaciones de teclas, clics del ratón, etc.).<br>**false**: desactiva por completo la simulación de la interacción del usuario. |
| `dynamic.emulation.doxhrcalls` | boolean | **true** (predeterminado): realiza llamadas XHR.<br>**false**: desactiva por completo la compatibilidad con llamadas XHR. |
| `dynamic.emulation.javascript.analyzejs` | boolean | **true** (predeterminado): analiza el código JavaScript.<br>**false**: desactiva el análisis del código JS. |
| `dynamic.emulation.javascript.analyzexhr` | boolean | **true** (predeterminado): analiza las llamadas XHR.<br>**false**: desactiva el análisis de las llamadas XHR. |
| `dynamic.emulation.cookies.accept` | boolean | **true** (predeterminado): acepta cookies.<br>**false**: desactiva por completo la compatibilidad con cookies. |
| `dynamic.emulation.cookies.maxsize` | integer | Tamaño máximo de las cookies (kb). Predeterminado: **4**, es decir, 4 kb. |
| `dynamic.emulation.cookies.maxnumber` | integer | Número máximo de cookies por sitio. Predeterminado: **50**. |
| `dynamic.emulation.autofill.forms` | boolean | **true** (predeterminado): rellena automáticamente los formularios web (nombre, dirección, teléfono, correo electrónico, etc.).<br>**false**: desactiva el autocompletado de formularios. |
| `dynamic.emulation.autofill.loginforms` | boolean | **true** (predeterminado): rellena automáticamente los formularios web de inicio de sesión.<br>**false**: desactiva el autocompletado de los formularios de inicio de sesión. |
| `dynamic.emulation.redirect.autofollow` | boolean | **true** (predeterminado): sigue automáticamente las redirecciones.<br>**false**: desactiva el seguimiento automático de redirecciones. |
| `dynamic.emulation.intelparser` | boolean | **true** (predeterminado): utiliza el análisis inteligente de HTML (gestiona HTML mal formado).<br>**false**: desactiva el análisis inteligente de HTML. |
| `dynamic.emulation.usenavbehavior` | boolean | **true** (predeterminado): utiliza el comportamiento de un navegador.<br>**false**: desactiva el comportamiento de navegador. |
| `dynamic.emulation.referer.send` | boolean | **true** (predeterminado): envía el encabezado Referer.<br>**false**: desactiva el envío del Referer. |
| `dynamic.emulation.useragent` | string | User Agent. El valor predeterminado es el user agent de un navegador Chrome. |
| `dynamic.emulation.forceuseragent` | boolean | **true** (predeterminado): fuerza el user agent proporcionado en todas las situaciones.<br>**false**: no fuerza el user agent proporcionado en todas las situaciones. |

### Alcance del rastreo y límite de tiempo

Estas opciones globales limitan hasta dónde llega el rastreador y cuánto tiempo puede durar cada escaneo.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.crawling.max.linkspersite` | integer | Número máximo de enlaces por servidor. Predeterminado: **10000**. |
| `dynamic.crawling.max.linksnumber` | integer | Número máximo de enlaces por página. Predeterminado: **250**. |
| `dynamic.crawling.max.urlsize` | integer | Longitud máxima de las URL (bytes). Predeterminado: **16384**. |
| `dynamic.crawling.max.filesize` | integer | Tamaño máximo de las respuestas (kb). Predeterminado: **1024**. |
| `dynamic.crawling.analyze.robots` | boolean | **true** (predeterminado): analiza robots.txt (si está disponible).<br>**false**: desactiva el análisis del archivo robots.txt. |
| `dynamic.options.logout.prevent` | boolean | **true** (predeterminado): impide que Syhunt Dynamic visite sin querer la página de cierre de sesión de la aplicación web durante el rastreo o las pruebas. Esto ayuda a evitar la finalización involuntaria de la sesión.<br>**false**: desactiva los mecanismos de prevención del cierre de sesión. |
| `dynamic.options.logout.detect` | boolean | **true** (predeterminado): vuelve a iniciar sesión, cuando es necesario, tras una finalización prematura de la sesión.<br>**false**: desactiva el reinicio de sesión. |

| Preferencia | Tipo | Descripción |
|---|---|---|
| `syhunt.dynamic.options.timelimit.enabled` | boolean | **false** (predeterminado): no utiliza ningún límite de tiempo.<br>**true**: habilita el límite de tiempo. Es un interruptor general. |
| `syhunt.dynamic.options.timelimit.value` | integer | El parámetro de límite de tiempo determina la duración máxima de un escaneo. Predeterminado: vacío, lo que indica que no hay límite. Los límites de tiempo admiten formatos como: **1d** para un día, **3h** para tres horas, **2h30m** para dos horas y treinta minutos, o **50m** para cincuenta minutos. Al alcanzar esta duración máxima, el escaneo se cancela automáticamente. |

### Retardo

Establece un retardo, en milisegundos, entre las solicitudes. Lo desaconsejamos para el DAST, que normalmente implica millones de solicitudes: cualquier retardo puede hacer que los escaneos tarden mucho más.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.options.delay.enabled` | boolean | **false** (predeterminado): no utiliza retardo entre las solicitudes.<br>**true**: habilita el retardo entre las solicitudes. Es un interruptor general. |
| `dynamic.options.delay.value` | integer | Retardo (ms). Predeterminado: **3000**. |
| `dynamic.options.delay.userandom` | boolean | **false** (predeterminado): no utiliza un retardo aleatorio.<br>**true**: habilita un retardo aleatorio entre las solicitudes. |

### Evasión

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.evasion.detection.honeypot` | boolean | **true** (predeterminado): detecta si la aplicación de destino es un honeypot.<br>**false**: desactiva la detección de honeypots. |
| `dynamic.evasion.detection.waf` | boolean | **true** (predeterminado): intenta detectar si la aplicación está detrás de un WAF (firewall de aplicaciones web).<br>**false**: desactiva la detección de WAF. |
| `dynamic.evasion.reqdistrand` | boolean | **true**: distribuye las solicitudes de forma aleatoria durante el rastreo (experimental).<br>**false** (predeterminado): desactiva la distribución aleatoria de las solicitudes. |
| `dynamic.evasion.evadeflt` | boolean | **true** (predeterminado): utiliza la evasión de filtros.<br>**false**: desactiva la evasión de filtros. Es un interruptor general. |
| `dynamic.checks.sub.xssev` | boolean | **true** (predeterminado): técnica de evasión: técnicas comunes de evasión de filtros XSS.<br>**false**: desactiva las técnicas comunes de evasión de filtros XSS. |
| `dynamic.checks.sub.utf8dev` | boolean | **true** (predeterminado): técnica de evasión: decodificación UTF-8.<br>**false**: desactiva la técnica de evasión de decodificación UTF-8. |

### Protocolo

Se recomiendan los valores predeterminados siguientes: están optimizados para gestionar el tráfico web de forma eficiente y ofrecen el mejor rendimiento de escaneo.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.protocol.version` | string | Versión del protocolo. Acepta: HTTP/1.1 y HTTP/1.0. Predeterminado: **HTTP/1.1**. Este es también el valor recomendado. |
| `dynamic.protocol.ssl.type` | string | Tipo de SSL. Acepta: all, SSLv2, SSLv3, TLSv1, TLSv1_1, TLSv1_2, TLSv1_3, SSHv2. Predeterminado: **all**. Este es también el valor recomendado, ya que funciona con todos los tipos de SSL compatibles en lugar de limitarse a uno concreto. |
| `dynamic.protocol.keepalive` | boolean | **true** (predeterminado): habilita la compatibilidad con Keep-Alive (recomendado).<br>**false**: desactiva la compatibilidad con Keep-Alive. Esto afecta negativamente a la velocidad del escaneo, ya que Keep-Alive acelera las conexiones. |
| `dynamic.protocol.usegzip` | boolean | **true** (predeterminado): habilita la compatibilidad con la compresión GZIP (recomendado).<br>**false**: desactiva la compatibilidad con la compresión GZIP. Esto afecta negativamente a la velocidad del escaneo, ya que la compresión GZIP acelera las conexiones. |
| `dynamic.protocol.mknocache` | boolean | **true** (predeterminado): realiza solicitudes no-cache.<br>**false**: desactiva las solicitudes no-cache. |
| `dynamic.protocol.timeout.value` | integer | Tiempo de espera (ms). Predeterminado: **10000**. |
| `dynamic.protocol.retries` | integer | Número de reintentos tras agotarse el tiempo de espera. Predeterminado: **2**. |
| `syhunt.dynamic.options.augmented.jndiserver` | string | Servidor JNDIExploit (host sin puerto) para la detección de Log4Shell. Predeterminado: vacío. |
| `dynamic.lists.protocol.customhdr` | stringlist | Encabezados de solicitud personalizados (por ejemplo, X-Custom:AValue). Predeterminado: vacío. |

### Lista de vulnerabilidades ignoradas

Cada entrada de vulnerabilidad DAST de un informe termina con su ID de exclusión, que es la forma más sencilla y recomendada de suprimir un hallazgo. Para escenarios más amplios, utilice [reglas de exclusión](../scanning/ignore-rules.md).

| Preferencia | Tipo | Descripción |
|---|---|---|
| `dynamic.lists.ignore.vulnsbyrules` | stringlist | Vulnerabilidades que se ignorarán (por regla o ID). Predeterminado: lista vacía. |

---
<a id="prefs_code"></a>

## Preferencias de Code

Las preferencias de Code son globales: se aplican a todos los escaneos SAST, independientemente de cómo se inicien (el comando `scancode`, el SAST dentro del DAST, la Web UI, la API REST, la API Lua, el módulo de PowerShell o la interfaz clásica).

| Preferencia | Tipo | Descripción |
|---|---|---|
| `code.checks.inflt` | boolean | **true** (predeterminado): analiza el filtrado de entradas en el código fuente de la aplicación. Esto es fundamental para eliminar falsos positivos, ya que verifica que las entradas del usuario se gestionen correctamente y reduce la probabilidad de detecciones incorrectas.<br>**false**: desactiva el análisis del filtrado de entradas. |
| `code.options.target.tfsver` | string | Compatibilidad con versiones de TFS. Acepta: latest, 2017, 2015, 2013, 2012, 2010. Predeterminado: **latest**, que significa 2018 o posterior. |

### Lista de vulnerabilidades ignoradas

Cada entrada de vulnerabilidad SAST de un informe termina con su ID de exclusión, que es la forma más sencilla y recomendada de suprimir un hallazgo; para escenarios más amplios, utilice [reglas de exclusión](../scanning/ignore-rules.md). Para SAST, en lugar de `code.lists.ignore.vulnsbyrules`, la práctica recomendada es un [archivo `.vulnignore`](../scanning/code-scanning.md#advanced_vulnignore) en el repositorio escaneado.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `code.lists.ignore.vulnsbyrules` | stringlist | Vulnerabilidades que se ignorarán (por regla o ID). Predeterminado: lista vacía. |

### Límite de tiempo

| Preferencia | Tipo | Descripción |
|---|---|---|
| `syhunt.code.options.timelimit.enabled` | boolean | **false** (predeterminado): no utiliza ningún límite de tiempo.<br>**true**: habilita el límite de tiempo. Es un interruptor general. |
| `syhunt.code.options.timelimit.value` | integer | El parámetro de límite de tiempo determina la duración máxima de un escaneo. Predeterminado: vacío, lo que indica que no hay límite. Los límites de tiempo admiten formatos como: **1d** para un día, **3h** para tres horas, **2h30m** para dos horas y treinta minutos, o **50m** para cincuenta minutos. Al alcanzar esta duración máxima, el escaneo se cancela automáticamente. |

---

<a id="prefs_forensic"></a>

## Preferencias de Forensic

Las preferencias de Forensic son globales: se aplican a todos los escaneos FAST, ya se inicien con el comando `scanlog` o desde la interfaz clásica.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `insight.lists.ignorelist.paths` | stringlist | Lista de rutas ignoradas (por ejemplo, /robots.txt,robots2.txt). Predeterminado: lista vacía. |
| `insight.lists.ignorelist.srcips` | stringlist | Lista de IP ignoradas (por ejemplo, 1.1.1.1,2.2.2.2). Predeterminado: lista vacía. |
| `insight.options.logformat` | string | Formato del registro. Acepta: auto, common, apache, iis, ncsa, nginx. Predeterminado: **auto**, que indica que debe detectarse automáticamente el formato del registro. |
| `insight.options.profileatk` | boolean | **true** (predeterminado): crea un perfil del atacante.<br>**false**: desactiva la creación de perfiles de atacantes. |
| `insight.options.resolveip` | boolean | **true**: resuelve las direcciones IP de los atacantes (más lento).<br>**false** (predeterminado): desactiva la resolución de IP (más rápido). |

---

<a id="prefs_hybrid"></a>

## Otras preferencias de Hybrid

Estas preferencias globales se aplican a todos los escaneos, independientemente de cómo se inicien (los comandos `scancode` o `scanurl`, la Web UI, la API REST, la API Lua, el módulo de PowerShell o la interfaz clásica).

| Preferencia | Tipo | Descripción |
|---|---|---|
| `hybrid.report.defaultlanguage` | string | ID del idioma de los informes. Consulte la lista de [idiomas de informe disponibles](../integrations/command-line.md#report). Predeterminado: **EN**, para informes en inglés. |
| `hybrid.report.company.logo.urldark` | string | URL del logotipo de la organización para fondos oscuros (por ejemplo, `http://www.mycompany.com/logo.png`). Predeterminado: vacío. |
| `hybrid.lists.riskfine` | stringlist | Redefinición del riesgo. Cada línea debe tener el formato [ID único de verificación=severidad] (por ejemplo, C-1603660271-7241=low). Predeterminado: lista vacía. |
| `syhunt.hybrid.advanced.ai.openai.apikey.encrypted` | string | Clave de OpenAI para habilitar las capacidades de Syhunt impulsadas por IA. Predeterminado: vacío. |
| `syhunt.hybrid.advanced.ai.options.exrepsolut` | boolean | **true** (predeterminado): comparte fragmentos del código vulnerable para obtener ejemplos de corrección. Requiere `ai_reviewconsent: true` en un archivo `.syhunt-ci.yml` en la raíz de cada repositorio de destino.<br>**false**: deja de compartir fragmentos del código vulnerable para obtener ejemplos de corrección, aunque existan archivos de consentimiento. |

---

<a id="prefs_tracker"></a>

## Preferencias de los gestores de incidencias

Las preferencias de los gestores se establecen con `scancore -tracker:set`, usando `-to` para indicar el gestor y `-v` para el valor ([ejemplos](../integrations/command-line.md#cli_trackers)). Se aplican solo a ese gestor.

Para ver ejemplos de cómo crear gestores y establecer sus preferencias, consulte [Línea de Comandos: uso de gestores de incidencias](../integrations/command-line.md#clitrackerexbegin).


Las claves aplicables dependen del tipo de gestor: por ejemplo, un gestor de correo electrónico utiliza `smtp.targetport`, mientras que un gestor de GitHub lo ignora. Las secciones que siguen a la tabla enumeran las claves que normalmente necesita cada tipo de gestor.

| Preferencia | Tipo | Descripción |
|---|---|---|
| `project.name` | string | Nombre del proyecto (por ejemplo, owner/repo). Predeterminado: vacío. |
| `auth.username` | string | Nombre de usuario. Predeterminado: vacío. |
| `auth.password` | string | Contraseña. Predeterminado: vacío. |
| `auth.token.encrypted` | string | Token de autenticación. Puede utilizarse para establecer un PAT (Personal Access Token) de un servicio. Predeterminado: vacío. |
| `auth.targethost` | string | Nombre de host. Predeterminado: vacío. |
| `api.url` | string | URL de la API o del servidor. Predeterminado: vacío. |
| `custom.fields` | stringlist | Campos personalizados. Predeterminado: lista vacía. |
| `custom.labels` | stringlist | Etiquetas personalizadas. Predeterminado: lista vacía. |
| `scan.minseverity` | string | Severidad mínima. Valores aceptados: Info, Low, Medium o High. Predeterminado: **Info**. |
| `notifyonfailonly` | boolean | **true**: notifica solo cuando se cumple una condición de fallo.<br>**false** (predeterminado): notifica siempre (sin depender de ninguna condición de aprobación/fallo preconfigurada). |

### Claves por tipo de gestor

| Gestor | Claves que deben establecerse |
|---|---|
| **Email** | `auth.targethost` (host SMTP), `auth.username` y `auth.password` (credenciales), además de las claves de correo electrónico siguientes. |
| **GitHub** | `project.name` (`owner/repo`), `auth.token.encrypted` (token de acceso personal) y, opcionalmente, `custom.labels` (por ejemplo, `Vulnerability`). |
| **GitLab** | `project.name` (`owner/repo`), `api.url` (URL del servidor GitLab), `auth.token.encrypted` (token de acceso personal) y, opcionalmente, `custom.labels`. |
| **Jira** | `project.name` (proyecto de Jira), `api.url` (URL del servidor Jira), `auth.username` y `auth.password` y, opcionalmente, `custom.labels`, `custom.fields` y `jira.defitname`. |
| **DefectDojo** | `api.url` (URL del servidor), `auth.token.encrypted` (token de API) y, opcionalmente, `scan.minseverity`, `custom.labels` (etiquetas, por ejemplo `scan`) y las claves de DefectDojo siguientes. |
| **Faraday** | `api.url` (URL del servidor), `project.name` (espacio de trabajo; de forma predeterminada `my_workspace`), `auth.username` y `auth.password`. |

### Correo electrónico

| Preferencia | Tipo | Descripción |
|---|---|---|
| `smtp.targetport` | integer | Puerto SMTP. Predeterminado: **587**. |
| `message.from` | string | Dirección del remitente. Predeterminado: vacío. |
| `message.tolist` | string | Dirección del destinatario, o una lista de direcciones separadas por comas. Predeterminado: vacío. |
| `message.subject` | string | Asunto del mensaje. Predeterminado: vacío. |

### Jira

| Preferencia | Tipo | Descripción |
|---|---|---|
| `jira.defitname` | string | Tipo de incidencia predeterminado. Predeterminado: **Task**. |

Utilice `custom.fields` para hacer referencia a los campos personalizados por su nombre en lugar de por su ID. Para un campo personalizado de tipo SelectList, declárelo como `customfield_10100.value=ACustomValue`.

### DefectDojo

| Preferencia | Tipo | Descripción |
|---|---|---|
| `scan.testtitle` | string | Contexto: título de la prueba. Predeterminado: vacío. |
| `scan.engagementname` | string | Contexto: nombre del engagement. Predeterminado: vacío. |
| `scan.producttypename` | string | Contexto: nombre del tipo de producto. Predeterminado: vacío. |
| `scan.productname` | string | Contexto: nombre del producto. Predeterminado: vacío. |
| `scan.active` | boolean | **true** (predeterminado): marca los hallazgos como activos.<br>**false**: los marca como inactivos. |
| `scan.verified` | boolean | **true** (predeterminado): marca los hallazgos como verificados.<br>**false**: los marca como no verificados. |
| `scan.skipduplicates` | boolean | **true**: omite los duplicados.<br>**false** (predeterminado): no omite los duplicados. |
| `scan.closeoldfindings` | boolean | **true**: cierra los hallazgos antiguos.<br>**false** (predeterminado): no cierra los hallazgos antiguos. |
| `scan.pushtojira` | boolean | **true**: envía los hallazgos a Jira.<br>**false** (predeterminado): no los envía a Jira. |
