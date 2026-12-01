# Escaneo Autenticado

> **Se aplica a:** Syhunt Dynamic 7.2.0.24

**Contenido**

- [Introducción](#intro)
- [Métodos de autenticación disponibles](#methods)
- [Novedades de la versión 7.2](#whatsnew)
- [Configuración y prueba de la autenticación](#auth_various)
- [Grabación de una secuencia de inicio de sesión (Recorder)](#auth_recorder)
- [Escaneo con inicio de sesión manual (Sandcat)](#auth_manual)
- [Autenticación basada en Selenium](#auth_selenium)
- [Escaneos programados con autenticación](#auth_scheduled)
- [Escaneos autenticados desde la línea de comandos](#auth_cli)
- [Personalización del autocompletado de formularios](#autocomplete)
- [Cómo evitar un cierre de sesión accidental](#prevlogout)
- [Uso de certificados SSL de cliente](#clientcerts)

<a id="intro"></a>

## Introducción

Desde la versión 7.2, Syhunt Dynamic admite una amplia variedad de métodos de autenticación: **Standard**, **Recorder**, **Selenium-Auto**, **Selenium-JS**, **Smart**, **Basic**, **Bearer**, **Digest**, **NTLM** y **Manual**.

La mayoría de los métodos están automatizados: Syhunt Dynamic inicia sesión con las credenciales y la configuración definidas en la pantalla Target Preferences. Según el método, detecta automáticamente el formulario de inicio de sesión, reproduce un inicio de sesión grabado en el navegador, ejecuta un script de Selenium o utiliza un mecanismo de autenticación HTTP. Cuando el método lo admite, Syhunt Dynamic supervisa la sesión autenticada y vuelve a iniciar sesión automáticamente si se pierde.

La **autenticación manual** inicia un escaneo a partir de una sesión de navegador en la que ya ha iniciado sesión en Edge o Chrome, utilizando la extensión de navegador Syhunt Sandcat. Syhunt Dynamic supervisa esa sesión durante todo el escaneo e informa si se perdió antes de que terminara.

<a id="methods"></a>

## Métodos de autenticación disponibles

| Método | Descripción |
|---|---|
| **None** | La autenticación está desactivada. |
| **Standard** | Inicio de sesión clásico mediante formulario, con solicitudes HTTP directas y sin sesión de navegador. |
| **Smart** | Prueba primero Selenium-Auto y, si es necesario, recurre a Standard. |
| **[Recorder](#auth_recorder)** | Reproduce una secuencia de inicio de sesión grabada en Edge, Chrome u otro navegador basado en Chromium. |
| **[Pre (Manual)](#auth_manual)** | Utiliza una sesión de navegador en la que inició sesión en Edge o Chrome, mediante la extensión Syhunt Sandcat. A diferencia de los demás métodos, se inicia desde Sandcat en lugar de configurarse en la pantalla Target Preferences. |
| **[Selenium-Auto](#auth_selenium)** | Genera y ejecuta automáticamente un script de inicio de sesión de Selenium. No requiere programación. |
| **[Selenium-JS](#auth_selenium)** | Ejecuta un script de inicio de sesión personalizado en Node.js que usted proporciona. Por motivos de seguridad, los scripts solo pueden introducirse mediante la CLI. |
| **Bearer** | Autentica las solicitudes con un token bearer. Habitual en servicios REST, API web, aplicaciones móviles y aplicaciones web modernas. |
| **Basic** | Autenticación HTTP Basic. |
| **Digest** | Autenticación HTTP Digest. |
| **NTLM** | Autenticación NTLM, habitual en entornos Windows y Active Directory. |

<a id="whatsnew"></a>

## Novedades de la versión 7.2

La versión 7.2 presenta **Syhunt Authenticator 2.0**, un rediseño importante del marco de autenticación de Syhunt Dynamic.

- **Un único módulo para todos los métodos.** Antes, el autenticador gestionaba principalmente los inicios de sesión basados en Selenium. Ahora gestiona todos los métodos de autenticación, lo que ofrece una experiencia de configuración más coherente.
- **Un único lugar para configurarlo.** Las opciones que antes estaban repartidas entre la autenticación mediante formulario web y los métodos del lado del servidor (Basic, Digest, NTLM) están ahora juntas en la pantalla Target Preferences.
- **Nuevos métodos:**
  - **Recorder**: graba y reproduce secuencias de inicio de sesión en el navegador.
  - **Smart**: combina Selenium-Auto y Standard para una mayor compatibilidad.
  - **Selenium-Auto**: genera y ejecuta scripts de inicio de sesión de Selenium sin necesidad de escribir código.
  - **Selenium-JS**: ejecuta scripts de inicio de sesión personalizados escritos en Node.js.
- **Métodos eliminados.** Los métodos heredados **Selenium-Python** y **AI-Powered** ya no existen. Ya no es necesario instalar y mantener un entorno de Python independiente ni dependencias de terceros, lo que además reduce la exposición a componentes externos y a ataques a la cadena de suministro de software. Selenium-Auto sustituye al inicio de sesión AI-Powered y funciona de forma muy similar, sin requerir Python ni una integración de IA.

El resultado es una configuración de autenticación más sencilla, más segura y mejor integrada con el flujo de trabajo de escaneo de Syhunt Dynamic.

<a id="auth_various"></a>

## Configuración y prueba de la autenticación

1. Abra la pantalla **Targets** en la Web UI.<br>![](../../images/menu_targets.png)
2. Agregue la URL a la lista de destinos, si aún no está.<br>![](../../images/target_add.png)
3. Abra el destino y vaya a la pestaña **Authentication**.<br>![](../../images/target_auth_tab.png)
4. Seleccione el método de autenticación.
5. Introduzca las credenciales.
6. Haga clic en **Run Test** para comprobar que la autenticación funciona.<br>![](../../images/webui_runtest_button.png)
   - Si tiene éxito, verá un mensaje **Success** y una captura de pantalla de la página después del inicio de sesión.<br>![](../../images/target_auth_success.png)
   - Si falla, verá un mensaje **Failed** y un registro de depuración.

Para ver instrucciones específicas de cada método, consulte [Recorder](#auth_recorder), [Selenium](#auth_selenium) o [Inicio de sesión manual](#auth_manual).

<a id="auth_recorder"></a>

## Grabación de una secuencia de inicio de sesión (Recorder)

Con el método **Recorder**, Syhunt Dynamic inicia sesión reproduciendo un inicio de sesión que usted grabó en Edge, Chrome u otro navegador basado en Chromium. En lugar de escribir un script, usted se graba iniciando sesión, exporta la grabación como JSON y la pega en la pantalla Target Preferences. Syhunt Dynamic reproduce los pasos grabados cada vez que necesita iniciar sesión durante un escaneo.

> [!NOTE]
> **Usuarios de Linux:** no utilicen la tecla Retroceso para corregir errores de escritura durante la grabación. Si se equivoca, vuelva a empezar la grabación. En nuestras pruebas, las grabaciones que contenían pulsaciones de Retroceso a veces no se reproducían correctamente en Linux.

**1. Grabe el inicio de sesión**

1. En Edge, Chrome u otro navegador basado en Chromium, vaya al sitio web que desea escanear.
2. Haga clic con el botón derecho en la página y elija **Inspect** (al final del menú).<br>![](../../images/recorder_inspect.png)
3. Abra la pestaña **Recorder**.<br>![](../../images/recorder_inspectrecorder.png)
4. Haga clic en **Create recording**.<br>![](../../images/recorder_create.png)
5. Introduzca un nombre para la grabación y haga clic en el botón rojo **Start recording**.<br>![](../../images/recorder_start.png)
6. Inicie sesión como de costumbre.
7. Cuando termine, haga clic en **End recording**.<br>![](../../images/recorder_end.png)
8. Cierre la sesión y haga clic en **Replay** en la parte superior para confirmar que la grabación se reproduce correctamente.<br>![](../../images/recorder_replay.png)
9. Haga clic en **Show code** en el lado derecho de la pantalla.<br>![](../../images/recorder_showcode.png)
10. Seleccione manualmente el código JSON, haga clic con el botón derecho sobre él y elija **Copy**.

    > [!TIP]
    > No utilice *Seleccionar todo* seguido de *Copiar*: un pequeño error de la interfaz de Chrome impide que se seleccione todo el JSON.

**2. Agregue la grabación a Syhunt**

1. Abra la pantalla **Targets** en la Web UI.<br>![](../../images/menu_targets.png)
2. Agregue la URL de inicio de sesión a la lista de destinos, si aún no está.<br>![](../../images/target_add.png)
3. Abra el destino y vaya a la pestaña **Authentication**.<br>![](../../images/target_auth_tab.png)
4. Seleccione **Recorder**.
5. Pegue el JSON en el campo **Recorded Login Sequence**.<br>![](../../images/recorder_jsonenter.png)
6. Haga clic en **Run Test** para confirmar que Syhunt puede reproducir la grabación.<br>![](../../images/recorder_runtest.png)

<a id="auth_manual"></a>

## Escaneo con inicio de sesión manual (Sandcat)

Con la extensión Syhunt Sandcat instalada en su navegador (Edge, Chrome, Brave u otro navegador basado en Chromium), puede iniciar un escaneo directamente desde el navegador, utilizando la sesión que estableció al iniciar sesión en el sitio web de destino.

1. Asegúrese de que la extensión [Syhunt Sandcat](../installation/install-windows.md#sandcat) esté instalada y habilitada.
2. En el navegador, vaya al sitio web que desea escanear.
3. Inicie sesión con sus credenciales.
4. Haga clic en el icono de Sandcat en la barra de herramientas del navegador y luego en **Scan This Site**.<br>![](../../images/sandcat_scanthissite.png)
5. Se abre una nueva pantalla. Un mensaje verde **Session Ready** confirma que se capturó la sesión.
6. Haga clic en **Start Scan**.

La sección de detalles de la sesión del informe indica si la sesión iniciada manualmente se mantuvo desde el principio hasta el final del escaneo (**Authenticated Session Maintained: Yes**).

<a id="auth_selenium"></a>

## Autenticación basada en Selenium

**1. Configure el destino**

1. Abra **Targets** en el menú superior.<br>![](../../images/menu_targets.png)
2. Agregue la URL a la lista de destinos, si aún no está.<br>![](../../images/target_add.png)
3. Haga clic en la URL. Se abre la pantalla Target Preferences.
4. En la pestaña **Authentication**, seleccione **Selenium-Auto** o **Selenium-JS**. Selenium-Auto genera el script por usted; Selenium-JS ejecuta un script que usted escribe.
5. Introduzca el nombre de usuario y la contraseña.
6. Haga clic en **Save**. Se cierra la ventana Target Preferences.
7. Si eligió **Selenium-JS**, introduzca su script mediante la [CLI](../integrations/command-line.md), por ejemplo:

   ```
   scancore -tg:http://yourtargetapp.com -prefset:dynamic.formauth.script.seleniumjs.encrypted -fromfile:path/to/myseleniumscript.js
   ```

   Al escribir el script:
   - Comience en la parte que rellena y envía el formulario de inicio de sesión.
   - No llame a `driver.get()` al principio ni a `driver.quit()` al final; Syhunt se encarga de ambos.
   - Utilice los marcadores `@user@` y `@pass@` para el nombre de usuario y la contraseña introducidos en la pestaña Authentication, por ejemplo `username_field.sendKeys('@user@')` y `password_field.sendKeys('@pass@')`.

**2. Pruébelo**

1. Vuelva a hacer clic en la URL configurada y haga clic en **Run Test**.<br>![](../../images/webui_runtest_button.png)
2. Si ve **Successful login** y una captura de pantalla de la página con la sesión iniciada en la parte superior de la pantalla, la configuración está lista para futuros escaneos.
3. Si sigue fallando después de varios intentos, ajuste su script de Selenium y vuelva a intentarlo.

Los informes de los escaneos autenticados incluyen, en la parte superior, una captura de pantalla del destino después del inicio de sesión y una indicación de si la sesión se mantuvo de principio a fin.

<a id="auth_scheduled"></a>

## Escaneos programados con autenticación

1. Abra la pantalla **Scans** y haga clic en **Scheduled Scans**.
2. Haga clic en un escaneo dinámico programado y luego en el botón **Preferences** junto al campo del destino.
3. En la pestaña **Authentication**, elija el método de autenticación e introduzca las credenciales.

<a id="auth_cli"></a>

## Escaneos autenticados desde la línea de comandos

Hay dos enfoques:

- **A.** Pasar las credenciales a `scanurl` al iniciar el escaneo.
- **B.** Almacenar previamente las credenciales con `scancore`.

El método B es más seguro, porque la contraseña no queda expuesta en la línea de comandos de `scanurl`.

```lua
-- Method A: form authentication specified when launching the scan.
-- The credentials are not stored in the Dynamic settings.
scanurl http://127.0.0.1 -atype:Form -auser:yourusername -apass:yourpassword

-- Method B: authentication stored for a specific website.
-- The credentials are saved in the Dynamic settings and reused in every scan of this target.
-- Available types: None, Smart, Standard, Basic, Bearer, Digest and Selenium-Auto.
-- None disables authentication.
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.type -v:Standard
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.username -v:myuser
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.password -vsecret
-- For Bearer authentication, set the token instead:
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.token -vsecret
scanurl http://127.0.0.1
```

`-vsecret` le solicita el valor (dos veces, con entrada oculta), de modo que nunca aparece en la línea de comandos. Consulte [Preferencias](../reference/preferences.md).

<a id="autocomplete"></a>

## Personalización del autocompletado de formularios

> [!NOTE]
> Esto se aplica a los métodos **Standard**, **Smart** y **Selenium-Auto**, y está pensado principalmente para escenarios avanzados.

Syhunt Dynamic detecta y rellena automáticamente los campos de los formularios de inicio de sesión en la mayoría de las aplicaciones. Solo necesita configurar los campos manualmente cuando un formulario utiliza nombres de campo no estándar, controles personalizados o campos adicionales que no pueden identificarse automáticamente.

Por ejemplo, este formulario tiene un campo oculto adicional y nombres no estándar:

```html
<input name="ClientUTBox" id="ClientUTBox" type="hidden" value="1234">
<input name="ClientUNBox" id="ClientUNBox" type="text" class="InputBox"/>User Name
<input name="ClientPWBox" id="ClientPWBox" type="password" class="InputBox">Password
```

Para indicar a Syhunt cómo rellenarlo:

1. Abra **Targets** en el menú superior.<br>![](../../images/menu_targets.png)
2. Haga clic en la URL del destino (ya debe estar en la lista). Se abre la pantalla Target Preferences.
3. En la pestaña **Authentication**, haga clic en **Optional** para mostrar las opciones adicionales.
4. Haga clic en **Custom Fields** y agregue estas líneas:

   ```
   ClientUTBox=1234
   ClientUNBox=@syhunt_web_form_username
   ClientPWBox=@syhunt_web_form_password
   ```
5. Haga clic en **Save** para guardar los campos personalizados y luego en **Save** en la parte inferior de la pantalla.

También puede establecer los mismos campos desde la línea de comandos:

```
scancore -tg:"[targeturl]" -prefset:dynamic.formauth.fields.encrypted -v:[ClientUTBox=1234],[ClientUNBox=@syhunt_web_form_username],[ClientPWBox=@syhunt_web_form_password]
```

Los valores que empiezan por `@` son variables internas: insertan en esos campos el nombre de usuario y la contraseña introducidos en la pantalla Target Preferences. Cuando termine, haga clic en **Run Test** para confirmar que el inicio de sesión funciona con las credenciales y los campos personalizados configurados.

<a id="prevlogout"></a>

## Cómo evitar un cierre de sesión accidental

Syhunt Dynamic detecta la mayoría de las páginas de cierre de sesión y las evita durante el rastreo. Si llega a alcanzar una, normalmente puede volver a iniciar sesión automáticamente y continuar.

Para aplicaciones con URL de cierre de sesión personalizadas o mecanismos de cierre de sesión poco habituales, puede enumerar las páginas de cierre de sesión para que el rastreador las evite por completo:

1. Abra la pantalla **Targets**.<br>![](../../images/menu_targets.png)
2. Abra el destino.
3. Vaya a la pestaña **Crawling**.
4. En **Exclusions**, haga clic en **Logout URLs** y agregue su URL de cierre de sesión, por ejemplo `/getmeout.php`.
5. Haga clic en **Save**. Se cierra el cuadro de diálogo.

<a id="clientcerts"></a>

## Uso de certificados SSL de cliente

Si el destino requiere certificados SSL de cliente, configúrelos de la siguiente manera:

1. Abra **Admin → Connectors**.
2. Haga clic en **Add**.
3. Establezca **Type** en **Web Certificate**, introduzca un nombre para el certificado y haga clic en **Create**.
4. Haga clic en el nuevo certificado de la lista. Se abre la pantalla Web Certificate.
5. Seleccione los archivos del certificado y haga clic en **Save**.
6. Abra la pantalla **Targets** y haga clic en el sitio web que necesita el certificado. Se abre la pantalla Target Preferences.
7. En la pestaña **Advanced**, en **Certificate**, seleccione el certificado de la lista.
