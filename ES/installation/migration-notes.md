# Notas de Migración

Lea las notas de cada versión comprendida entre su versión actual y la que va a instalar.

## Migración a Syhunt 7.2

- **Se ha retirado la interfaz de escritorio clásica.** La interfaz de escritorio que se muestra a continuación ya no se incluye; ha sido reemplazada por la Web UI rediseñada.

  ![](../../images/screenshot-syhunthybridv6.png)

- **Paridad de funciones en Linux.** Las funciones que antes solo estaban disponibles en Windows, como la autenticación basada en Selenium y el rastreador Deep AJAX, ahora también están disponibles en Linux.
- **Forensic Scanner es solo para CLI.** Utilice el comando `scanlog`. Una actualización futura permitirá ver los resultados de los escaneos forenses en la Web UI.
- **Revise sus destinos.** Abra la [pantalla Targets](https://127.0.0.1:8018/syhunt/?n=targets) y busque iconos de advertencia junto a cualquier destino. Pase el cursor sobre un icono para ver qué preferencias o configuraciones requieren atención. En particular:
  - El método de autenticación **Selenium-Py** está obsoleto. Cambie a uno de los nuevos métodos: Smart, Recorder, Selenium-Auto o Selenium-JS.
  - **AI-Powered Login** se ha discontinuado. Cambie a Smart, Recorder o Selenium-Auto.
- **Las extensiones Plus vienen integradas.** Ya no es necesario instalar el instalador independiente de las extensiones Plus; el instalador de la versión 7.2 incluye todos los componentes necesarios.

## Migración a Syhunt 7.0

En Windows Server, asegúrese de que **WebView2 Runtime** esté instalado. Sin él, Syhunt muestra una advertencia al abrir su interfaz de usuario. Puede obtenerlo con el [Evergreen Standalone Installer](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

## Migración a Syhunt 6.9.26.1

Esta versión cambia el funcionamiento de las preferencias de sitio en Syhunt Dynamic: ahora, distintas rutas de URL de inicio dentro del mismo dominio pueden tener sus propias preferencias. Por ejemplo, `https://mydomain/`, `https://mydomain/admin/` y `https://mydomain/members/` son ahora URL de inicio independientes, cada una con sus propias preferencias de sitio.

El cambio se aplica a las preferencias establecidas al iniciar un escaneo bajo demanda, en los escaneos programados, en la pantalla de destinos dinámicos y mediante la herramienta de CLI `scancore`.

Revise sus preferencias de sitio existentes. Si una URL de inicio incluye una ruta (no es la raíz del sitio), sus preferencias mostrarán ahora los valores predeterminados, y deberá volver a crear cualquier configuración anterior, como las credenciales y las restricciones de rastreo.

## Migración a Syhunt 6.9.9

- En Linux, descargue e instale esta actualización manualmente en lugar de usar `scanupdate`.
- Compruebe que sus escaneos de código programados y de pipeline de repositorios Git apunten a la rama correcta. Las versiones anteriores usaban de forma predeterminada la rama `master`; a partir de la 6.9.9, el nombre de la rama está vacío de forma predeterminada y el cliente Git elige la rama predeterminada del repositorio, a menos que usted establezca una explícitamente.
- Asegúrese de cumplir los nuevos [requisitos de conexión a Internet](install-windows.md#sysreq_net).

## Migración a Syhunt 6.9.7 o posterior

Hasta la versión 6.9.6, Syhunt para Windows almacenaba los datos de usuario en `%AppData%\Local\Syhunt`. Como parte de las mejoras de arquitectura, la versión 6.9.7 y posteriores los almacenan en `%ProgramData%\Syhunt`.

Antes de actualizar, exporte sus preferencias para poder importarlas después:

1. Abra Syhunt Hybrid 6.9.6 (o su versión anterior).
2. Elija ![](../../images/menu.png) **Menu → Import & Export → Export Preferences**.
3. Guarde el archivo de copia de seguridad en un lugar fácil de encontrar y con un nombre fácil de recordar.
4. Instale Syhunt 6.9.7 o posterior.
5. Elija ![](../../images/menu.png) **Menu → Import & Export → Import Preferences**, seleccione el archivo de copia de seguridad y haga clic en **Open**.
6. Todas las configuraciones de la instalación anterior, incluidos los escaneos programados, quedan importadas y activas.

### *(Opcional)* Migración del historial de sesiones y de la salida

- Para conservar sus sesiones anteriores, mueva los archivos y carpetas de `%AppData%\Local\Syhunt\Sessions` a `%ProgramData%\Syhunt\Sessions`. Volverán a aparecer en la pantalla Past Sessions.
- Si es necesario, mueva también `%AppData%\Local\Syhunt\Output` a `%ProgramData%\Syhunt\Output`.
- Las demás carpetas dentro de `%AppData%\Local\Syhunt\` contienen datos temporales y pueden eliminarse con seguridad.

### Modo AppData forzado

En Windows, Syhunt 6.9.7.1 y posteriores pueden forzarse a seguir usando la carpeta AppData local en lugar de ProgramData: cree un archivo vacío llamado `LocalAppData.json` en la ubicación predeterminada de Syhunt (consulte la [guía de Línea de Comandos](../integrations/command-line.md) para conocer las ubicaciones predeterminadas).

> [!WARNING]
> Algunas funciones clave, como el programador de escaneos, **no** funcionan en este modo.
