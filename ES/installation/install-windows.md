# Visión General de la Instalación y Windows

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [Introducción](#intro)
- [Ediciones para Windows frente a Linux/macOS](#versions)
- [Instalación en Windows](#windows)
- [Instalación en macOS](#mac)
- [Instalación en Linux](#linux)
- [Instalación de la extensión de navegador Syhunt Sandcat](#sandcat)
- [Requisitos del sistema](#sysreq)
- [Requisitos de conexión a Internet](#sysreq_net)
- [Actualización de Syhunt](#update)
- [Desinstalación de Syhunt](#uninstall)

<a id="intro"></a>

## Introducción

Syhunt Hybrid 7 es un escáner de seguridad de aplicaciones multiplataforma de 64 bits. Se ejecuta en Windows, macOS y distribuciones Linux como Ubuntu Desktop/Server, Debian y Fedora casi sin esfuerzo de configuración. Syhunt Hybrid realiza pruebas de seguridad de aplicaciones web y móviles (DAST y SAST) y se integra con una variedad de sistemas para la integración y el escaneo continuos.

![](../../images/dynamic_scan_linux.png)

<a id="versions"></a>

### Ediciones para Windows frente a Linux/macOS

| | **Hybrid para Windows** | **Hybrid para Linux/macOS** |
|---|---|---|
| Servidor de la Web UI | OpenResty para HTTPS y HTTP | NGINX para HTTPS, OpenResty como back end |
| Rastreador AJAX profundo | ✅ Motor Chromium | ✅ Motor Firefox |
| Análisis dinámico aumentado (DAST + OAST) | ✅ | ✅ |
| Análisis de API (AAST + OAST) | ✅ | ✅ |
| Análisis de código fuente de aplicaciones web (SAST) | ✅ | ✅ |
| Análisis de código fuente de aplicaciones móviles (MAST) | ✅ | ✅ |
| Análisis forense (FAST) | ✅ (solo CLI) | ✅ (solo CLI) |
| Capacidades impulsadas por IA | ✅ Ejemplos de código corregido<br>✅ Puntuación de confianza de IA | ✅ Ejemplos de código corregido<br>✅ Puntuación de confianza de IA |
| Autenticación avanzada | ✅ Grabador, Selenium | ✅ Grabador, Selenium |
| Integraciones | ✅ Shell ([PowerShell](../integrations/powershell.md))<br>✅ Gestores de incidencias (GitHub, GitLab, Jira…)<br>✅ Herramientas de CI/CD (GitLab, GitHub, Bitbucket, Jenkins)<br>✅ WAF para parches virtuales<br>✅ URL de proyectos de Azure DevOps / TFS (no Git) | ✅ Shell (Bash)<br>✅ Gestores de incidencias (GitHub, GitLab, Jira…)<br>✅ Herramientas de CI/CD (GitLab, GitHub, Bitbucket, Jenkins)<br>✅ WAF para parches virtuales<br>✅ URL de proyectos de Azure DevOps / TFS (no Git) |
| Programador de escaneos | ✅ | ✅ |
| Sistemas operativos compatibles | **Oficialmente:**<br>Windows 11<br>Windows 10<br>Windows Server 2016 a 2025 | **Oficialmente:**<br>macOS Sequoia 15.4.1 o posterior (Apple Silicon)<br>Ubuntu Server/Desktop 18.10 y posteriores<br>Debian 9 y posteriores<br>Fedora 32 y posteriores<br>**Extraoficialmente (probados con éxito):**<br>[Otras distribuciones Linux](../reference/technical-specifications.md#linuxcompat_begin)<br>macOS Monterey |
| Disponibilidad | [Disponible ahora](#windows) (binarios nativos Win64) | [Disponible ahora](#linux) (instalación basada en Wine)<br>[Consulte por binarios nativos](https://www.syhunt.com/en/?n=Syhunt.ContactUs) para su distribución |

<a id="windows"></a>

## Instalación en Windows

**Clientes registrados:** siga los pasos iniciales de la [Guía de Bienvenida](../getting-started/welcome-guide.md) para descargar, instalar y empezar a usar la versión completa de Syhunt Hybrid. Los usuarios no registrados pueden usar Syhunt Community.

1. *(Opcional)* Si planea escanear repositorios Git, instale [Git for Windows](https://gitforwindows.org/).
2. Descargue el instalador de Syhunt Hybrid, `syhunt-hybrid-<version>.exe`.
3. Haga doble clic en el archivo descargado para ejecutarlo.
4. Lea atentamente el EULA antes de aceptarlo.
5. Complete el instalador (*Next → Next → Finish*). Al hacer clic en **Finish**, Syhunt se abre y aparece la pantalla del Launcher.
6. Si es necesario, [habilite la Web UI de Syhunt](web-ui.md#firststeps).

**¿Y ahora qué?** Lea el [Inicio Rápido](../getting-started/quick-start.md) y las [guías de integración](../README.md#integraciones).

<a id="mac"></a>

## Instalación en macOS

Consulte la [guía de instalación para macOS](install-macos.md).

<a id="linux"></a>

## Instalación en Linux

Syhunt Hybrid para Linux es la edición *Carbon*: una instalación basada en Wine compatible con la mayoría de los escritorios y servidores Linux de 64 bits. Consulte la [guía de instalación para Linux](install-linux.md) para ver los pasos específicos de cada distribución.

<a id="sandcat"></a>

## Instalación de la extensión de navegador Syhunt Sandcat

Desde la versión 7.2, Syhunt Hybrid incluye una extensión de navegador para Edge, Chrome, Brave y otros navegadores basados en Chromium. Permite el [inicio de sesión manual](../scanning/authenticated-scanning.md#auth_manual) y las pruebas asistidas por el navegador. El nombre rinde homenaje a Sandcat Browser, el navegador integrado de Syhunt 7.1 y versiones anteriores, que admitía el inicio de sesión manual de forma similar.

1. En su navegador, abra **Menu → Extensions → Manage Extensions**.
2. Active el **Developer mode** (esquina superior derecha).
3. Haga clic en **Load unpacked** y seleccione la carpeta de la extensión Sandcat:
   - Windows: `C:\Program Files\Syhunt Hybrid\Extensions\SandcatExtension`
   - Linux: `/home/<user>/syhunt-hybrid/carbon/sandcat`
   - macOS: `/Applications/Syhunt Hybrid/carbon/sandcat`
4. Syhunt Sandcat aparece ahora en su lista de extensiones.
5. Vuelva a abrir la página de inicio de la Web UI. El mensaje **Extension detected and ready** confirma que todo funciona.

Si accede a la Web UI mediante una dirección IP, un dominio o un subdominio distinto de `localhost`, configure su dirección en la extensión:

1. Haga clic en el botón **Details** de la extensión y luego en **Extension options**.
2. Seleccione **Use custom Syhunt UI origin**.
3. Elija el protocolo (`http` o `https`).
4. Introduzca el host, *sin* el prefijo del protocolo (`http://` o `https://`).
5. Introduzca el puerto que utiliza la Web UI.
6. Haga clic en **Save**.
7. Vuelva a abrir la página de inicio de la Web UI y compruebe que aparece el mensaje **Extension detected and ready**.

<a id="sysreq"></a>

## Requisitos del sistema

Consulte [Especificaciones Técnicas](../reference/technical-specifications.md#specsbegin).

<a id="sysreq_net"></a>

### Requisitos de conexión a Internet

La máquina que ejecuta Syhunt debe poder realizar solicitudes HTTP(S) a las siguientes direcciones:

| Dominio | Puertos | Finalidad |
|---|---|---|
| Su(s) dominio(s) de destino | 80, 443\* | El dominio que aloja la aplicación web o el código que desea escanear. |
| Cualquier dominio de recursos, o dominios específicos | 80, 443 | Opcional pero recomendado: permite que Syhunt analice archivos JavaScript y recursos alojados externamente durante el DAST o el SAST. |
| `syhunt.fra1.cdn.digitaloceanspaces.com` | 443 | Obligatorio: recursos de instalación y de actualización automática. |
| `www.syhunt.net` | 80, 443 | Obligatorio: recursos para informes HTML/PDF, notificaciones de actualización, actualización automática y más. |
| `signal.syhunt.net` | 80, 443 | Obligatorio durante el DAST para realizar OAST (importante). |
| `fonts.googleapis.com` | 80, 443 | Obligatorio: fuentes para informes HTML/PDF. |
| `www.google.com` | 443 | Obligatorio: Google JSAPI para informes HTML/PDF. |
| `www.gstatic.com` | 443 | Obligatorio: Google JSAPI para informes HTML/PDF. |

\* Si su destino utiliza un puerto no estándar (como 8080), o si se conecta a Git mediante SSH u otro protocolo, permita también esos puertos.

> [!WARNING]
> Si utiliza un firewall personal, permita que Syhunt realice conexiones salientes a Internet.

<a id="finishinstall"></a>

En Linux y macOS, el instalador es un instalador Java. Consulte [Ejecución del instalador](install-linux.md#finishinstall).

<a id="update"></a>

## Actualización de Syhunt

Las actualizaciones pueden descargarse e instalarse desde el sitio web de Syhunt. Syhunt Hybrid 6.8.4 y versiones posteriores también anuncian las nuevas versiones en el Launcher y en los informes.

En Linux y macOS, ejecute `scanupdate` para buscar actualizaciones; si hay alguna disponible, Syhunt le pregunta si desea descargarla e instalarla. Ejecute `scanupdate auto` para instalar las actualizaciones disponibles sin pedir confirmación.

No es necesario desinstalar Syhunt antes de instalar una nueva versión, excepto al actualizar Syhunt Community CLI en Windows.

<a id="uninstall"></a>

## Desinstalación de Syhunt

**Windows:** utilice el acceso directo de desinstalación del menú Inicio (en la carpeta *Syhunt Hybrid* o *Syhunt Community*) o elimine Syhunt desde **Panel de control → Programas y características**.

**Linux y macOS:** vaya a la carpeta donde está instalado Syhunt y ejecute:

```
java -jar Uninstall.jar
```
