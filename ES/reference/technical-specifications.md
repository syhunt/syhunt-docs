# Especificaciones Técnicas

> **Se aplica a:** Syhunt Hybrid 7.2.1

**Contenido**

- [A. Derechos de licencia](#License)
- [B. Arquitectura y base de datos de vulnerabilidades](#Architecture)
- [C. Análisis de código fuente (SAST)](#SAST)
- [C2. Análisis móvil y de APK (MAST)](#MAST)
- [D. Análisis dinámico (DAST)](#DAST)
- [D2. Análisis aumentado (OAST)](#OAST)
- [D3. Análisis híbrido aumentado (HAST)](#HAST)
- [D4. Análisis de API (AAST)](#AAST)
- [D5. Análisis forense de registros (FAST)](#FAST)
- [E. Consola de administración](#Console)
- [F. Funciones de escaneo](#Features)
- [G. Requisitos del sistema](#Specs)
- [H. Glosario](#Glossary)

Este documento describe las especificaciones técnicas de **Syhunt Hybrid**, una herramienta de pruebas de seguridad de aplicaciones de alta precisión y cobertura profunda. Combina HAST aumentado (pruebas híbridas de seguridad de aplicaciones), DAST (dinámicas), SAST (estáticas) y MAST (móviles) para identificar vulnerabilidades y debilidades en las aplicaciones.

<a id="License"></a>

## A. Derechos de licencia

- Las licencias de Syhunt Hybrid suelen tener una validez de **12 meses**.
- Las licencias incluyen actualizaciones de versión y soporte técnico, así como documentación técnica en inglés.
- Las licencias permiten un número ilimitado de escaneos contra un número ilimitado de activos al año, iniciados desde un único dispositivo (o más, si se contratan puestos adicionales). Cada licencia incluye dos usuarios de la Web UI, un administrador y otro usuario; pueden adquirirse más.
- Algunas licencias cubren todos los lenguajes de programación compatibles; otras cubren al menos uno. Pueden adquirirse más lenguajes según sea necesario.

<a id="Architecture"></a>

## B. Arquitectura

Syhunt Hybrid es una herramienta de evaluación de la seguridad de aplicaciones que es:

- **Híbrida:** combina varias técnicas de análisis (DAST, OAST, SAST, MAST y FAST, descritas más abajo).
- **Local (on-premises):** se implementa en las instalaciones del cliente, por lo que el código fuente analizado y los resultados nunca salen de la red interna.
- **Modular:** una única consola de administración reúne la configuración y los resultados de todos los módulos.
- **Asíncrona:** ejecuta varios escaneos al mismo tiempo, sin esperar a que termine cada uno.
- **Multiproceso:** cada escaneo se ejecuta como un proceso independiente del sistema operativo.
- **Accesible desde la web y la línea de comandos:** dispone de una interfaz web adaptable y de una CLI para iniciar escaneos dinámicos y de código, entre otras tareas.

<a id="typoftest"></a>

### Tipos de pruebas

| Tipo | Descripción |
|---|---|
| **[SAST](#SAST)** | Análisis estático del código fuente de aplicaciones web. |
| **[MAST](#MAST)** | Análisis estático del código fuente de aplicaciones móviles (Android e iOS) y de archivos APK de Android. |
| **[DAST](#DAST)** | Análisis dinámico de aplicaciones web, con rastreo profundo e inyección de parámetros. |
| **[OAST](#OAST)** | Análisis dinámico aumentado de aplicaciones web mediante técnicas fuera de banda (OOB). |
| **[HAST](#HAST)** | Análisis híbrido aumentado: los resultados del análisis estático se utilizan automáticamente para mejorar el análisis dinámico aumentado. |
| **[AAST](#AAST)** | Análisis dinámico de API web, guiado por una especificación de API. |
| **[FAST](#FAST)** | Análisis forense de archivos de registro de servidores web. |

<a id="typoftestend"></a>
<a id="vdb"></a>

### Base de datos de vulnerabilidades

Syhunt incluye una base de datos interna de vulnerabilidades que cubre las listas públicas de vulnerabilidades y los estándares siguientes. Se actualiza periódicamente, de modo que la herramienta se mantiene al día con las nuevas vulnerabilidades publicadas por las bases de datos internacionales.

| Estándar | Cobertura |
|---|---|
| **CWE/SANS Top 25** | Most Dangerous Software Errors, 2023 o posterior |
| **OWASP Top 10** | Web Application Security Risks, 2021 o posterior |
| **OWASP Mobile Top 10** | Mobile Risks, 2024 o posterior (PLUS) |
| **OWASP PHP Top 5** | |
| **CWE** | Common Weakness Enumeration |
| **CVE** | Common Vulnerabilities and Exposures |
| **ISO/IEC 27001** | |
| **WASC** | Web Application Security Consortium Threat Classification |
| **WAVSEP** | Web Application Vulnerability Scanner Evaluation Project |
| **NIST SAMATE** | Software Assurance Metrics and Tool Evaluation project |
| **PCI DSS** | Payment Card Industry Data Security Standard, 3.2, 3.2.1 o posterior |

<a id="integrations"></a>

### Integraciones

| Categoría | Sistemas |
|---|---|
| **Seguimiento de incidencias** | Jira 7.13.0 o posterior<br>GitHub<br>GitLab |
| **Control de versiones** | Repositorios Git públicos y privados<br>Repositorios de Azure DevOps y TFS (TFVC y Git)<br>GitHub y GitLab<br>Ramas |
| **API y scripting** | API Lua 5.1<br>API Web (REST)<br>PowerShell<br>JSON y XML<br>Selenium |
| **Paneles de seguridad** | OWASP DefectDojo<br>GitLab Security Dashboard<br>Faraday |
| **Gestión de vulnerabilidades de aplicaciones (WAF)** | F5 BIG-IP Application Security Manager (ASM)<br>Imperva SecureSphere<br>ModSecurity CRS<br>OGASEC WAF |
| **CI/CD** | GitHub Actions<br>GitLab CI y Security Dashboard<br>Bitbucket Pipelines<br>Jenkins Pipeline |
| **Navegadores** | Extensión Syhunt Sandcat (navegadores basados en Chromium)<br>Google Chrome<br>Mozilla Firefox |
| **Correo electrónico** | SMTP |

Los ejemplos siguientes muestran cómo escanear un repositorio Git mediante cada integración:

```lua
-- Command prompt
scancode git://sub.domain.com/repo.git
scancode https://github.com/user/repo.git -rb:master
scancode https://dev.azure.com/user/projectname

-- GitLab CI script
- Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf' -outputex 'gl-sast-report.json'

-- GitHub Actions script
- Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf'

-- Jenkins pipeline script
syhunt.scanCode([target: 'https://github.com/someuser/somerepo.git', branch: 'master', pfcond: 'fail-if:risk=mediumup'])

-- PowerShell
$MyScan = @{
  target = 'https://github.com/someuser/somerepo.git';
  branch = 'master';
  pfcond = 'fail-if:risk=mediumup';
  output = 'report.pdf'
}
Start-CodeScan @MyScan

-- Lua script
code:scanurl('https://github.com/someuser/somerepo.git', 'master')

-- Web API (REST, raw JSON), POST /syhunt/launch.lua
{
  "sourcetarget": "https://github.com/someuser/somerepo.git",
  "sourcebranch": "master",
  "apikey": "YOUR_API_KEY"
}
```

<a id="Languages"></a>

### Lenguajes y entornos compatibles

| Lenguaje | Entornos y frameworks |
|---|---|
| **C#** | ASP.NET Web Forms (ASPX)<br>ASP.NET Core MVC<br>.NET MAUI (iOS y Android)<br>Xamarin (iOS y Android)<br>Blazor<br>Razor Pages |
| **Dart** | Flutter (iOS y Android)<br>Lado del servidor |
| **Java** | JEE<br>JSP<br>Android<br>Spring Framework |
| **JavaScript** | Lado del cliente<br>Lado del servidor<br>Node.js (puro, Express.js y Koa.js)<br>Angular (2 o posterior)<br>AngularJS<br>JScript (ASP clásico)<br>Electron (escritorio) |
| **Kotlin** | Ktor |
| **Lua** | ngx_lua<br>mod_lua<br>CGILua<br>Lua Pages |
| **Objective-C, C y C++** | iOS |
| **Object Pascal** | Delphi<br>Delphi XE<br>Lazarus<br>DWS |
| **Perl** | |
| **PHP** | |
| **Python** | CGI<br>mod_python<br>PSP<br>WSGI<br>Django |
| **Ruby** | Rails<br>ERB<br>mod_ruby |
| **Swift** | iOS |
| **TypeScript** | |
| **VB** | VB.NET (ASP.NET)<br>VBScript (ASP clásico) |

<a id="SAST"></a>

## C. Análisis de código fuente (SAST)

| | |
|---|---|
| **Módulos** | Syhunt Code; Syhunt Mobile |
| **Descripción** | Analiza el código fuente de aplicaciones web y móviles en busca de vulnerabilidades de seguridad. |
| **Tipos de análisis** | SAST (Static Application Security Testing)<br>MAST (Mobile Application Security Testing) |
| **Aplicaciones de destino** | Aplicaciones web (incluidos los servicios web)<br>Aplicaciones móviles (Android e iOS)<br>Aplicaciones de escritorio |
| **Lenguajes y plataformas de destino** | APK (Android)<br>ASP.NET y ASP clásico<br>.NET MAUI / Xamarin (iOS y Android)<br>Blazor / Razor Pages<br>Dart (Android e iOS)<br>HTML<br>Java (incluido Android)<br>JavaScript<br>Kotlin (incluido Android)<br>Lua<br>Objective-C, C y C++ (iOS)<br>Object Pascal (Delphi)<br>Perl<br>PHP<br>Python<br>Ruby<br>Swift (iOS)<br>TypeScript |
| **Integración con Git** | Sí |

Capacidades:

- Detecta vulnerabilidades conocidas de aplicaciones en todos los lenguajes y entornos compatibles.
- Admite código incrustado en HTML, abreviaturas de impresión e interpolación de cadenas.
- Encuentra vulnerabilidades tanto del lado del cliente como del lado del servidor.
- Detecta scripts obsoletos y vulnerables, locales o remotos, como versiones vulnerables de AngularJS, jQuery, fullPage, Bootstrap y Moment.js.
- Analiza bases de código completas, fragmentos de código y archivos de configuración.
- Realiza análisis incrementales: los resultados y datos clave de los escaneos de un código se almacenan automáticamente y se utilizan para acelerar los escaneos posteriores.
- Audita varios lenguajes de programación en el mismo escaneo.
- Es compatible con TypeScript y detecta vulnerabilidades antes de que el código se compile a JavaScript (lado del cliente y del servidor, Node.js y Angular).
- Identifica áreas clave del código, como marcadores HTML específicos, JavaScript, solicitudes XHR, puntos de entrada y palabras clave de interés, y permite navegar entre ellas.
- Encuentra vulnerabilidades causadas por código mal diseñado, es decir, errores de programación que exponen el sistema a ataques.
- Detecta **IA en la sombra (shadow AI)**, incluido el uso de DeepSeek, OpenAI, endpoints compatibles con OpenAI y otros endpoints de API de IA emergentes.
- Analiza archivos de configuración para evaluar amenazas e identificar contramedidas a nivel de configuración del servidor, del entorno o de la aplicación.
- Reconoce el filtrado y la validación de entradas, para obtener resultados precisos y sin falsos positivos.

### Vista del escaneo en tiempo real

![](../../images/code_scan2.png)

La interfaz muestra en tiempo real el estado de los escaneos de código en curso, incluidos:

- el árbol de archivos analizados y vulnerables;
- la duración del escaneo;
- el número de scripts analizados y vulnerables;
- el número de vulnerabilidades encontradas, en total y por severidad;
- el número de líneas analizadas;
- la lista de vulnerabilidades encontradas.

![](../../images/javacodescan3.png)

También resalta los puntos del código en los que una sola corrección resolvería varias de las vulnerabilidades encontradas.

<a id="MAST"></a>

## C2. Análisis móvil y de APK (MAST)

Syhunt Code realiza pruebas de seguridad de aplicaciones móviles sobre el código fuente de Android e iOS y sobre archivos APK de Android, cubriendo los principales riesgos de OWASP Mobile Top 10 y CWE/SANS Top 25, como:

1. Uso inadecuado de credenciales
2. Seguridad insuficiente de la cadena de suministro
3. Autenticación/autorización insegura
4. Validación insuficiente de entradas/salidas
5. Comunicación insegura
6. Controles de privacidad inadecuados
7. Protecciones insuficientes del binario
8. Configuración de seguridad incorrecta
9. Almacenamiento de datos inseguro
10. Criptografía insuficiente

<a id="DAST"></a>

## D. Análisis dinámico (DAST)

| | |
|---|---|
| **Módulo** | Syhunt Dynamic Augmented |
| **Descripción** | Detecta vulnerabilidades de seguridad en aplicaciones web dinámicas y servidores web. |
| **Tipos de análisis** | DAST (Dynamic Application Security Testing)<br>OAST (Out-of-Band Application Security Testing) |
| **Aplicaciones de destino** | Aplicaciones web y servidores web |
| **Lenguajes y plataformas de destino** | ASP.NET y ASP clásico<br>HTML y JavaScript<br>Java<br>Lua<br>Perl<br>PHP<br>Python<br>Ruby |
| **Optimizado para los servidores HTTP** | Apache<br>Apache Tomcat<br>Microsoft IIS<br>NGINX<br>OpenResty |
| **Protocolos** | HTTP 1.0 y 1.1<br>HTTPS (SSL 2, SSL 3, TLS 1 a TLS 1.3)<br>IPv6<br>Proxies (HTTP, SOCKS 4 y SOCKS 5) |
| **Funciones HTTP** | Keep-Alive<br>Compresión GZIP<br>Autenticación: Basic, Bearer, Digest (MD5/SHA-256/SHA-512), mediante formulario y NTLM\* |

\* NTLM solo está disponible en Windows. Está prevista la compatibilidad con Kerberos.

Capacidades:

- Detecta vulnerabilidades conocidas de aplicaciones web en todos los lenguajes y entornos compatibles.
- Realiza **análisis dinámico aumentado**, combinando DAST y OAST.
- Realiza **análisis híbrido aumentado**, combinando DAST, OAST y SAST.
- Realiza análisis incrementales: los resultados y datos clave de los escaneos de una URL de destino se almacenan automáticamente y se utilizan para acelerar los escaneos posteriores.
- Admite una amplia variedad de [métodos de autenticación](../scanning/authenticated-scanning.md#methods), incluidos la detección automática del formulario de inicio de sesión (Smart y Standard), los inicios de sesión grabados en el navegador (Recorder), los inicios de sesión basados en Selenium (Selenium-Auto y scripts en Node.js), la autenticación HTTP y el inicio de sesión manual mediante la extensión Sandcat.
- Informa si una sesión autenticada se mantuvo desde el principio hasta el final de un escaneo autenticado.
- Detecta scripts, software de servidor y otros componentes obsoletos y vulnerables.
- Encuentra vulnerabilidades tanto del lado del cliente como del lado del servidor.
- Encuentra vulnerabilidades en banda, inferenciales y fuera de banda (OOB).
- Detecta aplicaciones con vulnerabilidades conocidas en todos los lenguajes compatibles, incluidos ColdFusion, Flash y Server-Side Includes (SSI).
- Detecta **IA en la sombra (shadow AI)** mediante técnicas de inyección, incluido el uso de DeepSeek, OpenAI y otros sistemas de IA emergentes.
- Realiza automáticamente ataques de fuerza bruta contra la estructura, los formularios de inicio de sesión y la autenticación HTTP.
- Detecta automáticamente las páginas de cierre de sesión y las evita durante el escaneo, con una configuración manual opcional.
- Admite escaneos tanto invasivos como no invasivos.
- Permite desactivar las pruebas de denegación de servicio (DoS) que podrían afectar a la disponibilidad de la aplicación.
- Permite configurar el número de reintentos y el tiempo de espera para conectarse a la aplicación.
- Es compatible con aplicaciones creadas con sistemas de gestión de contenidos como Drupal, Joomla, Wix y WordPress.
- Es compatible con aplicaciones de una sola página (SPA).
- Identifica las tecnologías que utiliza la aplicación y optimiza el tiempo de escaneo en consecuencia.
- Identifica versiones ocultas de software de servidor y componentes (Hunter-Sense™), como Apache, NGINX, PHP, mod_ssl, OpenSSL y Phusion Passenger.
- Inyecta datos y manipula parámetros en URL y formularios (GET y POST).
- Aplica mutaciones de inyección para cubrir todos los lenguajes y plataformas compatibles.
- Realiza verificaciones de inyección basadas en tiempo con una tasa de falsos positivos del 0 % para la inyección de código, la inyección de expression language, la inyección NoSQL, la ejecución remota de comandos y la inyección SQL.
- Encuentra vulnerabilidades como la inyección SQL, la inyección NoSQL, la inyección de comandos del sistema operativo, la divulgación y la inyección de código mediante técnicas inferenciales (tiempo de respuesta), en banda (mensaje de error o impresión), fuera de banda (OOB) y pasivas.
- Incluye un rastreador AJAX opcional para el rastreo profundo de aplicaciones con uso intensivo de AJAX creadas con frameworks populares como Angular, AngularJS y React, con compatibilidad con el prerrenderizado y el almacenamiento local.

### Navegación y rastreo

Syhunt mapea la estructura de la aplicación de destino, incluidos todos los enlaces y puntos de entrada, emulando un navegador moderno con compatibilidad con:

| Área | Compatibilidad |
|---|---|
| **Estándares web** | HTML5<br>CSS3 |
| **Análisis de HTML** | Rutas relativas<br>HTML estándar<br>HTML no estándar o mal formado<br>Reconocimiento de formularios |
| **Emulación del navegador** | Google Chrome<br>Mozilla Firefox<br>Microsoft Edge<br>Envío del Referer<br>Prerrenderizado<br>Almacenamiento local |
| **JavaScript** | Análisis y ejecución de JavaScript<br>Emulación del DOM<br>Comportamiento del navegador<br>Llamadas XHR (XMLHttpRequest) / AJAX<br>Archivos JavaScript externos |
| **Simulación de la interacción del usuario** | Pulsaciones de teclas<br>Clics del ratón<br>Autocompletado de formularios<br>Inicio de sesión automático<br>Prevención del cierre de sesión accidental |
| **Cookies** | Gestión de cookies<br>Gestión de sesiones |
| **Redirecciones** | HTTP<br>Meta refresh<br>JavaScript |
| **Aislamiento de procesos** | Cada escaneo se ejecuta como un proceso independiente |
| **robots.txt** | Se analiza cuando está disponible |

Syhunt gestiona sitios web grandes y complejos con contenido generado dinámicamente y evita los bucles al mapear la aplicación. También puede limitar la profundidad del escaneo, incluidos:

- el número máximo de enlaces por servidor y por página;
- el tamaño máximo de las URL (bytes) y de las respuestas HTTP (kilobytes).

### Preferencias de sitio

![](../../images/technologies_tab.png)

Syhunt Dynamic permite crear perfiles de escaneo para los activos, especificando:

- las tecnologías que utiliza la aplicación (lenguaje del lado del servidor, servidor web, sistema operativo y base de datos), para optimizar el tiempo de escaneo;
- las URL de inicio;
- los certificados SSL y las credenciales de autenticación, para escanear con la sesión iniciada en el destino;
- los objetos que se excluirán del escaneo, como rutas, formularios y vulnerabilidades específicos;
- los límites de profundidad y de capas;
- las firmas para detectar páginas de error 404 personalizadas;
- las cookies y los tokens de sesión configurados manualmente.

### Vista del escaneo en tiempo real

![](../../images/dynamic_scan.png)

La interfaz muestra en tiempo real el estado de los escaneos dinámicos en curso, incluidos:

- el árbol del sitio con las rutas encontradas y vulnerables (mapa y estructura del sitio);
- la duración del escaneo;
- el número de URL vulnerables;
- el número de URL que utilizan POST, autenticación y JavaScript;
- el número de puntos de entrada;
- el número de tiempos de espera agotados;
- el número de vulnerabilidades encontradas, en total y por severidad;
- el número de verificaciones de seguridad realizadas;
- las tecnologías web detectadas;
- el tipo de sistema operativo del destino;
- los lenguajes de programación del destino;
- la profundidad alcanzada;
- la lista de vulnerabilidades encontradas.

### Pruebas manuales y asistidas por el navegador

![](../../images/liveheaders2.png)

Syhunt Dynamic admite pruebas manuales y asistidas por el navegador. Desde la versión 7.2 se realizan mediante la [extensión de navegador Syhunt Sandcat](../installation/install-windows.md#sandcat); las versiones 7.1 y anteriores incluían el navegador integrado Sandcat Browser. Las capacidades incluyen:

- inicio de sesión manual en aplicaciones web;
- escaneo después de iniciar sesión con CAPTCHA, tokens y otros mecanismos de autenticación de dos factores;
- escaneo después de un rastreo/navegación manual;
- captura de URL y puntos de entrada.

El Sandcat Browser clásico (7.1 y anteriores) también ofrecía encabezados HTTP en vivo; vistas previas de formatos de archivo web comunes (CSS, Flash, HTML, BMP, GIF, ICO, JPG, PNG, SVG, JavaScript, JSON, texto y XML); desofuscación automática de JavaScript; repetición de solicitudes; un fuzzer; un ejecutor de scripts; y editores HTTP/XHR con un cargador de solicitudes.

<a id="OAST"></a>

## D2. Análisis aumentado (OAST)

| | |
|---|---|
| **Módulo** | Syhunt Signal |
| **Descripción** | Detecta vulnerabilidades de seguridad fuera de banda en aplicaciones web dinámicas. |
| **Tipo de análisis** | OAST (Out-of-Band Application Security Testing) |
| **Aplicaciones de destino** | Aplicaciones web |

Syhunt Dynamic Augmented trabaja con el servicio en línea **Syhunt Signal** para realizar pruebas fuera de banda automatizadas. Syhunt Signal:

- permite al escáner detectar variantes de vulnerabilidades fuera de banda (OOB) de alto riesgo que, de otro modo, serían invisibles;
- escucha las solicitudes forzadas desde un servidor de destino vulnerable durante el escaneo y se las notifica al escáner;
- correlaciona automáticamente las alertas que recibe con las solicitudes de ataque que las desencadenaron;
- agrega las vulnerabilidades OOB encontradas al informe y a la interfaz de usuario;
- no devuelve falsos positivos;
- exfiltra automáticamente datos de un destino vulnerable, utilizando comandos y técnicas específicos del entorno y del sistema operativo, y los agrega a los resultados del escaneo;
- requiere una conexión a Internet activa.

Tipos de vulnerabilidades fuera de banda que detecta Syhunt Signal:

- Ejecución de comandos
- Inclusión de archivos remotos (RFI)
- Falsificación de solicitudes del lado del servidor (SSRF)
- Inyección SQL
- Inyección de entidades externas XML (XXE)

<a id="HAST"></a>

## D3. Análisis híbrido aumentado (HAST)

Syhunt Hybrid combina los resultados de Syhunt Dynamic, Syhunt Signal y Syhunt Code para realizar un **análisis híbrido aumentado** (HAST aumentado), en el que los resultados del análisis estático se utilizan automáticamente para mejorar el análisis dinámico aumentado. Este análisis:

- combina SAST, DAST y OAST;
- realiza un análisis híbrido del código JavaScript del lado del cliente (SAST dentro del DAST);
- detecta y confirma vulnerabilidades de forma dinámica simulando ataques inferenciales, en banda y fuera de banda, utilizando puntos de entrada y otra información obtenida del código fuente.

<a id="AAST"></a>

## D4. Análisis de API (AAST)

| | |
|---|---|
| **Módulo** | Syhunt API |
| **Descripción** | Detecta vulnerabilidades de seguridad en API web. |
| **Tipos de análisis** | AAST (API Application Security Testing)<br>OAST (Out-of-Band Application Security Testing) |
| **Aplicaciones de destino** | API web |
| **Formatos de especificación** | API Blueprint, OpenAPI 2 y 3, Swagger 1 a 3, Postman Collection 1 a 2.1, GraphQL (con anotaciones REST), I/O Docs, Google Discovery, RAML, WADL |

Un escaneo de API parte de una especificación de API en lugar de una URL de inicio. Syhunt mapea la API a partir de la especificación, valida que la API se comporte según lo especificado y luego prueba sus endpoints con las mismas técnicas de inyección que se utilizan en los escaneos dinámicos, cubriendo tanto el OWASP Top 10 como el OWASP API Security Top 10. Consulte [Escaneo de API Web](../scanning/api-scanning.md).

<a id="FAST"></a>

## D5. Análisis forense de registros (FAST)

| | |
|---|---|
| **Módulo** | Syhunt Forensic |
| **Descripción** | Detecta ataques contra aplicaciones web dinámicas. |
| **Tipo de análisis** | FAST (Forensic Application Security Testing) |
| **Aplicaciones de destino** | Aplicaciones web |

Syhunt Forensic realiza bajo demanda un análisis heurístico de seguridad de los registros de servidores web para detectar ataques, que incluye:

- identificar el origen (dirección IP), el país, el tipo y los métodos de los intentos de comprometer aplicaciones web;
- reconstruir las sesiones de ataque, separando con precisión el tráfico legítimo del malicioso y los ataques automatizados de los manuales;
- detectar intrusiones, la instalación de puertas traseras y las herramientas de intrusión utilizadas;
- detectar intentos de explotar vulnerabilidades del OWASP Top 10 y el uso de técnicas de evasión de defensas;
- compatibilidad con registros de Apache, Microsoft IIS y NGINX, con detección automática del formato.

Consulte [Análisis Forense de Registros](../scanning/forensic-log-analysis.md).

<a id="Console"></a>

## E. Consola de administración

![](../../images/webui_v7.1.1.png)

La consola de administración reúne la configuración de los módulos y los resultados de los escaneos SAST, DAST y FAST. La consola:

- da acceso a los resultados almacenados de los escaneos finalizados y en curso;
- puede utilizarse sin conocimientos previos de seguridad de la información ni de programación segura;
- requiere poca o ninguna intervención del usuario antes y durante los escaneos;
- muestra gráficamente el progreso y el nivel de riesgo de cada análisis en curso;
- muestra la información de la licencia: tipo de licencia, fecha de vencimiento y lenguajes de programación compatibles;
- permite desactivar reglas de detección de vulnerabilidades y ver qué reglas están desactivadas;
- permite ignorar una o varias vulnerabilidades específicas;
- permite pausar, reanudar y cancelar escaneos de inmediato;
- permite buscar, eliminar, exportar e importar resultados de escaneos;
- permite agregar y administrar activos;
- permite exportar e importar listas de destinos como archivos CSV o de lista;
- permite exportar e importar la configuración de la herramienta;
- muestra en tiempo real la lista de vulnerabilidades encontradas;
- genera informes resumidos de los escaneos por método de escaneo;
- enumera todas las sesiones de un mes determinado;
- resalta la sintaxis de todos los lenguajes de programación compatibles;
- *(interfaz clásica)* incluye un bloc de notas para pruebas manuales, con generadores de cadenas de inyección comunes, generadores de hash, codificadores y decodificadores, funciones HTML y manipulación de texto;
- incluye un kit de desarrollo de extensiones (EDK) para agregar nuevas funciones.

### Control de acceso de usuarios

- La Web UI aplica una [política estricta de contraseñas](../installation/web-ui.md#passwords):
  - longitudes mínimas para las contraseñas de administradores y de los demás usuarios;
  - no se permite reutilizar contraseñas recientes;
  - reglas de complejidad: sin el nombre de usuario ni partes del nombre completo del usuario; al menos una letra mayúscula, una letra minúscula, un dígito y un carácter no alfanumérico; sin tres o más caracteres idénticos seguidos (como `AAA`) ni tres caracteres consecutivos ascendentes o descendentes (como `123`, `321`, `ABC`, `CBA`).
- La Web UI incluye protección contra la fuerza bruta, genera los ID de sesión de forma segura y cifra las contraseñas de forma segura.
- [Acceso basado en roles](../installation/web-ui.md#roles): Administrator, Operator, Restricted Operator y Viewer.

### Programación de escaneos

Los escaneos programados admiten:

- hora, fecha o día de la semana;
- tipo de escaneo (dinámico o de código);
- destino del escaneo;
- límite de tiempo del escaneo;
- generación de informes, con elección de la plantilla de informe;
- envío del informe por correo electrónico al finalizar el escaneo;
- notificaciones a gestores de incidencias o paneles de seguridad;
- una condición de fallo basada en la severidad mínima;
- escaneos ocultos (sin ventana);
- exportación de la línea de comandos para su uso en programadores de terceros y otras herramientas.

### Alertas de vulnerabilidades

La consola de administración permite ver y editar las alertas de vulnerabilidades, lo que incluye cambiar su estado y su severidad y agregar comentarios.

![](../../images/hybrid_vulnerability_edit.png)

Cada alerta incluye:

- nombre y descripción de la vulnerabilidad;
- ubicación (una URL o un archivo);
- referencias a bases de datos de vulnerabilidades conocidas, como CVE, CWE, NVD y OSVDB, si las hay;
- puntuación CVSS (versiones 2 y 3);
- severidad (High, Medium, Low o Informational);
- un ID único de verificación de Syhunt;
- un ID de seguimiento, único para la vulnerabilidad en cada escaneo;
- una guía de corrección;
- los parámetros y variables afectados;
- los números de línea afectados;
- un breve extracto del código vulnerable, cuando corresponda;
- ejemplos de código de corrección, cuando corresponda;
- la solicitud, los encabezados y la respuesta HTTP, para el análisis dinámico;
- los datos exfiltrados, si los hay;
- las notas del usuario.

<a id="Features"></a>

## F. Funciones de escaneo

### Informes y resultados

![](../../images/report2022b.png)

Syhunt presenta los resultados de los escaneos y genera informes sobre las vulnerabilidades encontradas. Syhunt:

- realiza pruebas de aprobación/fallo según la severidad de las vulnerabilidades encontradas;
- compara dos escaneos del mismo destino o código, mostrando las vulnerabilidades nuevas, sin cambios y eliminadas en un informe y en la consola de administración;
- genera informes en inglés, alemán, español, francés, italiano, japonés, coreano y portugués, con las descripciones y soluciones de las vulnerabilidades traducidas;
- envía automáticamente los resultados por correo electrónico a la dirección elegida;
- genera una alerta por cada tipo único de vulnerabilidad encontrado;
- confirma a partir de rastros si una aplicación ha sido comprometida;
- es compatible con CVSS 2.0 y 3.0, incluida la puntuación base y otras métricas, para comunicar la severidad y ayudar a priorizar la respuesta;
- genera informes en PDF y HTML (para su lectura) y en XML, JSON y CSV (para otras herramientas);
- genera informes HTML adaptables para móviles, tabletas y equipos de escritorio;
- agrupa en un único elemento las instancias similares de una vulnerabilidad;
- ordena las vulnerabilidades por CVSS 3, CVSS 2 (de 0.0 None a 10.0 Critical) o por cuatro niveles de severidad (High, Medium, Low, Informational);
- crea informes personalizados con su propio título, logotipo, notas y pie de página, y con la elección de plantillas y secciones;
- genera informes que abarcan varias sesiones seleccionadas;
- agrega automáticamente a los informes capturas de pantalla de las páginas autenticadas.

### Plantillas de informe

| Plantilla | Contenido |
|---|---|
| **Standard** | Informe de gestión estándar. |
| **Comparison** | Compara los resultados de un escaneo con los de escaneos anteriores, con gráficos y tablas que dejan claras las diferencias. |
| **Compliance** | Informe de aprobación/fallo frente al OWASP Top 10, el CWE/SANS Top 25 Most Dangerous Software Errors y PCI DSS, en sus versiones actuales. |
| **Compliance (Mobile)** | Informe de aprobación/fallo frente al OWASP Mobile Top 10, el CWE/SANS Top 25 Most Dangerous Software Errors y PCI DSS, en sus versiones actuales. |
| **Complete** | Comparación, cumplimiento y todos los detalles técnicos y de las vulnerabilidades. |

Los informes incluyen:

- los detalles generales del escaneo: fecha de inicio, destino, estado, duración y método de escaneo;
- gráficos y estadísticas: total de vulnerabilidades y totales por severidad;
- los detalles de las vulnerabilidades: todo lo que se muestra para cada alerta en la consola de administración;
- los detalles de cobertura: la estructura mapeada, listas de formularios, correos electrónicos, archivos JavaScript y otros recursos encontrados, y las tecnologías y plataformas detectadas;
- la versión y una breve descripción de la licencia activa.

<a id="huntmethods"></a>

### Métodos de escaneo

| Método | Enfoque |
|---|---|
| **Application Scan (Dynamic)** | Mapea la estructura del sitio web y realiza análisis pasivos y ataques activos. |
| **Application Code Scan** | Todos los tipos de vulnerabilidades en el código fuente. |
| **Application Scan (Server-Side Focused)** | Solo vulnerabilidades del lado del servidor (dinámicas o de código). |
| **Spider Only** | Solo mapea la estructura del sitio web, sin análisis pasivo ni ataques. |
| **Passive Scan** | Mapea la estructura del sitio web con análisis pasivo, sin ataques. |
| **CWE Top 25** | Los CWE Top 25 Most Dangerous Software Errors. |
| **OWASP Top 10** | Los OWASP Top 10 Web Application Security Risks. |
| **PHP Top 5** | El OWASP PHP Top 5, aunque no se limita a PHP. |
| **Fault Injection** | Fallas de inyección de datos como XSS, inyección SQL, inclusión de archivos y ejecución de comandos. |
| **Structure Brute Force** | Archivos de copia de seguridad comunes, páginas de administración y exposiciones similares. |
| **Backup Files** | Archivos de copia de seguridad, ocultos y obsoletos, de forma menos agresiva que Structure Brute Force. |
| **Complete Penetration Test** | Todas las pruebas dinámicas, de forma exhaustiva; lleva mucho tiempo. |
| **SQL Injection** | Inyección SQL y NoSQL. |
| **XSS** | Cross-site scripting y evasión de filtros anti-XSS. |
| **File Inclusion** | Inclusión de archivos locales y remotos (LFI y RFI). |
| **Malicious Content** | Malware, puertas traseras, puntos de entrada ocultos e indicios de intrusión. |
| **Unvalidated Redirects** | Vulnerabilidades de redirección. |

Consulte [Métodos de Escaneo](../scanning/hunt-methods.md) para ver los nombres en la CLI y más detalles.

<a id="SQLI"></a>

### Detección de inyección SQL

Syhunt encuentra inyecciones SQL y NoSQL mediante análisis dinámico, utilizando técnicas inferenciales (basadas en tiempo), en banda (basadas en errores) y fuera de banda, y mediante análisis de código fuente:

| Base de datos | DAST (inferencial) | DAST (en banda) | SAST | OAST (OOB) |
|---|---|---|---|---|
| **Inyección NoSQL** | ✅ | ✅ | ✅ | N/A |
| MongoDB | ✅ | ✅ | ✅ | N/A |
| **Inyección SQL** | ✅ | ✅ | ✅ | ✅ |
| Firebird/InterBase | N/A | ✅ | ✅ | N/A |
| IBM Db2 | N/A | ✅ | ✅ | N/A |
| Informix | N/A | ✅ | ✅ | N/A |
| MariaDB / MySQL | ✅ | ✅ | ✅ | N/A |
| Microsoft Access | N/A | ✅ | ✅ | N/A |
| Microsoft SQL Server | ✅ | ✅ | ✅ | ✅ |
| Oracle | ✅ | ✅ | ✅ | ✅ |
| PostgreSQL | ✅ | ✅ | ✅ | N/A |
| SQLite | ✅ | ✅ | ✅ | N/A |
| Sybase | ✅ | ✅ | ✅ | N/A |

<a id="CodeInj"></a>

### Detección de inyección y divulgación de código

Syhunt encuentra la inyección y la divulgación de código mediante análisis dinámico, utilizando técnicas inferenciales (basadas en tiempo), en banda (basadas en impresión) y pasivas, y mediante análisis de código fuente:

| Lenguaje o entorno | DAST (inferencial) | DAST (divulgación) | DAST (en banda) | SAST (inyección) |
|---|---|---|---|---|
| ASP clásico | ✅ | ✅ | ✅ | ✅ |
| ASP.NET | ✅ | ✅ | ✅ | ✅ |
| Java | ✅ | ✅ | ✅ | ✅ |
| JavaScript | ✅ | N/A | ✅ | ✅ |
| Lua (NGINX, Apache, CGILua y otros) | ✅ | ✅ | ✅ | ✅ |
| Object Pascal (incluido DWS) | ✅ | N/A | ✅ | ✅ |
| Perl | ✅ | ✅ | ✅ | ✅ |
| PHP | ✅ | ✅ | ✅ | ✅ |
| Python | ✅ | N/A | ✅ | ✅ |
| Ruby | ✅ | N/A | ✅ | ✅ |
| Server-Side Includes (SSI) | N/A | ✅ | N/A | N/A |

<a id="CmdInj"></a>

### Detección de inyección de comandos del sistema operativo

Syhunt encuentra la inyección de comandos del sistema operativo mediante análisis dinámico, utilizando técnicas inferenciales (basadas en tiempo), en banda (basadas en impresión) y fuera de banda, y mediante análisis de código fuente:

| Sistema operativo | DAST (inferencial) | DAST (en banda) | SAST | OAST (OOB) |
|---|---|---|---|---|
| Unix/Linux | ✅ | ✅ | ✅ | ✅ |
| Windows | ✅ | ✅ | ✅ | ✅ |
| BSD | ✅ | ✅ | ✅ | ✅ |
| Solaris | ✅ | ✅ | ✅ | ✅ |
| macOS | ✅ | ✅ | ✅ | ✅ |
| iOS | N/A | N/A | ✅ | N/A |
| Android | N/A | N/A | ✅ | N/A |

<a id="Checks"></a>

### Categorías de vulnerabilidades

Syhunt detecta los siguientes tipos de vulnerabilidades, debilidades y exposiciones en aplicaciones web y, cuando corresponde, en aplicaciones móviles. Para ver la lista detallada de verificaciones, consulte [Verificaciones de Vulnerabilidades](vulnerability-checks.md).

- Abuso y uso indebido de API
- Manipulación arbitraria de archivos
- Puertas traseras (web)
- Malas prácticas
- Autenticación defectuosa
- Criptografía defectuosa
- Desbordamiento de búfer
- Inyección de código, inyección de expression language (EL) e inyección de expresiones regulares
- Ejecución de comandos
- Archivos y carpetas de copia de seguridad comunes, y copias de seguridad con extensiones comunes o dobles
- Debilidades comunes en formularios, incluidos el secuestro de formularios de correo electrónico, los campos de precio ocultos, el autocompletado habilitado y las transacciones con tarjeta de crédito sin cifrar
- Manipulación de cookies
- Cross-site scripting (XSS), incluidos el XSS basado en DOM, el XSS específico de HTML5, los filtros XSS débiles y el cross-frame scripting (XFS)
- Cross-site scripting (XSS) en aplicaciones web basadas en LLM
- Métodos peligrosos
- Puntos de entrada de depuración, incluidos los parámetros de depuración ocultos
- Contenido predeterminado
- Denegación de servicio (DoS), del lado del cliente y del servidor
- Listado de directorios
- Recorrido de directorios
- Divulgación de rutas, código fuente, bases de datos, contraseñas, direcciones IP internas, tecnologías web y más
- Falsificación: falsificación de registros, falsificación de solicitudes entre sitios (CSRF) y falsificación de solicitudes del lado del servidor (SSRF)
- Información sensible codificada de forma fija o registrada en logs
- Inyección de encabezados HTTP y división de respuestas HTTP (HTTP response splitting)
- Contenido inapropiado o malicioso
- Inclusión de archivos locales o remotos
- Fuga de información
- Inyección LDAP
- Inyección JSON, XML, XPath y XXE (entidades externas XML)
- Inyección NoSQL, SQL y HQL
- Inyección SSI (Server-Side Includes)
- Comunicación insegura
- Algoritmos criptográficos y de hash inseguros
- Almacenamiento de datos inseguro: protección de datos ausente o insuficiente
- Aleatoriedad insegura
- Uso inseguro de salt
- Encabezados de seguridad HTTP ausentes o débiles
- Configuración de seguridad incorrecta
- Información sensible en el lado del cliente
- Comentarios sospechosos en el código fuente y en el HTML
- Cadenas de formato no controladas
- Inicio de sesión sin cifrar
- Redirecciones no validadas
- Uso del almacenamiento local y datos confidenciales almacenados en él
- Hash de contraseñas débil
- Protocolos débiles

<a id="Specs"></a>
<a id="specsbegin"></a>

## G. Requisitos del sistema

Syhunt Hybrid se ejecuta en Windows, macOS (Apple Silicon) y Linux de 64 bits, y puede analizar aplicaciones creadas para cualquier plataforma, incluidas Android, iOS, macOS, BSD, Linux, Windows, Solaris y Unix, independientemente de la plataforma en la que se ejecute.

| Requisito | Detalles |
|---|---|
| **CPU** | Mínimo 4 procesadores lógicos (vCPU/hilos); se recomiendan 8 o más. Se requiere la arquitectura Intel/AMD x86-64 para la ejecución nativa. ARM64 también es compatible en Windows 11 mediante la emulación x86/x64 Prism de Microsoft, pero actualmente no es compatible en Linux. |
| **Memoria** | 4 GB de RAM disponible (se recomiendan 8 GB)¹ |
| **Disco** | 2 GB de espacio libre en disco² |
| **Conexión a Internet** | Recomendada para los escaneos de código y dinámicos, y necesaria para algunas funciones (consulte [Requisitos de conexión a Internet](../installation/install-windows.md#sysreq_net)) |
| **Sistema operativo** (64 bits) | Windows 11, o Windows Server 2019/2022/2025 (x64 o ARM64)<br>macOS Sequoia 15.4.1 o posterior (Apple Silicon)<br>Linux: Ubuntu Server/Desktop 22.04 LTS o posterior, Debian 12 o posterior, Kali 2024.3 o posterior<br>Sistemas compatibles extraoficialmente³, como las distribuciones Linux que se enumeran más abajo |
| **Git** | Opcional, para escanear repositorios Git: Git en Linux/macOS, Git for Windows en Windows |
| **Java** | Java o Java Headless, en Linux y macOS |
| **Wine** | Wine64 Stable, cuando aún no hay binarios nativos disponibles para su sistema operativo o distribución |

¹ Sin incluir la RAM adicional que puedan necesitar los escaneos simultáneos.<br>
² Sin incluir el espacio para los datos de las sesiones de escaneo, que depende del sitio web o del código analizado y de la frecuencia de los escaneos.<br>
³ *Compatible extraoficialmente* significa que el producto se ha probado con éxito y que la instalación está documentada, pero Syhunt no ofrece soporte técnico para los problemas específicos de ese sistema operativo. Pueden surgir problemas de compatibilidad, errores o fallos; para obtener el mejor rendimiento y la mejor compatibilidad, utilice un sistema operativo compatible oficialmente.

<a id="linuxcompat_begin"></a>

### Distribuciones Linux compatibles

| Estado | Distribución |
|---|---|
| ✅ Compatible oficialmente | Ubuntu Server/Desktop 22.04 y posteriores<br>Debian 12 y posteriores<br>Kali Linux 2024.3 y posteriores |
| ✅ No compatible oficialmente, aunque ha funcionado en el pasado | Fedora 32 y posteriores<br>CentOS 7.7 y posteriores (Minimal o Everything)<br>Kali Linux 2019 y posteriores<br>Parrot OS 4.1, 4.7 y posteriores<br>Linux Mint 19.2 y posteriores<br>openSUSE Leap 15.1 y posteriores<br>MX Linux 19.1 y posteriores<br>KDE neon 2020.03 y posteriores<br>Deepin 15.9<br>Manjaro 19<br>Arch Linux 2019 y posteriores |
| ❌ No compatible | elementary OS 5.1 (probado con éxito) y 5.0<br>CentOS 6.1 (probado con éxito)<br>Solus 4.1 (inestable) |

Los pasos de instalación para cada distribución se encuentran en la [guía de instalación para Linux](../installation/install-linux.md).

<a id="linuxcompat_end"></a>
<a id="specsend"></a>
<a id="Glossary"></a>

## H. Glosario

| Término | Definición |
|---|---|
| **Ataques activos** | Análisis de seguridad que realiza ataques como fuerza bruta, inyección y denegación de servicio. |
| **Activo** | Una URL, un archivo de código fuente o un repositorio que puede analizarse. |
| **Análisis dinámico aumentado** | La combinación de DAST y OAST. |
| **DAST** | Dynamic Application Security Testing: la herramienta interactúa con una aplicación web en ejecución para encontrar vulnerabilidades y debilidades. También se conoce como prueba de caja negra. |
| **DOM** | Document Object Model. |
| **FAST** | Forensic Application Security Testing. |
| **HAST** | Hybrid Application Security Testing: la combinación de SAST y DAST. |
| **Análisis híbrido aumentado** | La combinación de SAST, DAST y OAST. |
| **Inyección** | Envío de datos a los puntos de entrada de una aplicación y análisis de la respuesta para determinar si su código es vulnerable. |
| **Lua** | Un lenguaje de scripting ligero y extensible creado en Brasil, diseñado para ampliar aplicaciones. |
| **MAST** | Mobile Application Security Testing: la herramienta analiza el código fuente o el paquete de una aplicación para encontrar errores de programación y condiciones que indican vulnerabilidades. |
| **NVD** | National Vulnerability Database, la base de datos de vulnerabilidades del gobierno de EE. UU. |
| **OAST** | Out-of-Band Application Security Testing: la herramienta intenta que una aplicación web se conecte a otros servidores, revelando vulnerabilidades que, de otro modo, serían invisibles. |
| **OOB** | Fuera de banda (out-of-band). |
| **OSVDB** | Open Source Vulnerability Database. |
| **OWASP** | Open Worldwide Application Security Project. |
| **Análisis pasivo** | Análisis de seguridad que encuentra vulnerabilidades y exposiciones sin realizar ataques ni llamar la atención. |
| **PLUS** | Una función disponible solo con la licencia Hybrid Platinum Plus. |
| **Prueba de concepto (PoC)** | Un conjunto de acciones que demuestran que un producto funciona según lo previsto. |
| **Regla** | Una opción que habilita o desactiva una o varias verificaciones de vulnerabilidades. |
| **SAST** | Static Application Security Testing: la herramienta analiza el código fuente de una aplicación para encontrar errores de programación y condiciones que indican vulnerabilidades. También se conoce como prueba de caja blanca. |
| **XHR** | XMLHttpRequest, una API para enviar solicitudes HTTP o HTTPS desde JavaScript. |
