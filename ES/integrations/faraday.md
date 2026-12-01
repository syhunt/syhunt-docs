# Faraday

> **Se aplica a:** Syhunt Hybrid 7.2

![](../../images/faraday_screenshot.png)

[Faraday](https://faradaysec.com/) permite a los equipos gestionar su superficie de ataque desde un único lugar, automatizando y agilizando los pasos clave de la gestión de vulnerabilidades. Reúne en un proceso sencillo una cantidad de herramientas y procedimientos de seguridad que, de otro modo, resultaría abrumadora.

Syhunt puede conectarse a la API de un servidor Faraday y enviar automáticamente los resultados de SAST o DAST. Faraday también incluye un plugin de Syhunt, por lo que los resultados de Syhunt pueden cargarse mediante la interfaz web, la CLI y la API REST de Faraday.

## Envío automático de resultados

**1. Cree un conector de Faraday**

1. Haga clic en **Connectors** en el menú superior de la Web UI.<br>![](../../images/menu_connectors.png)
2. Haga clic en **Add**. Se abre la pantalla **New Connector**.
3. Introduzca un nombre para el conector (por ejemplo, `MyFaraday`).
4. Establezca **Type** en **Faraday**.
5. Haga clic en **Create** y, después del mensaje de éxito, en **Close**.

**2. Configúrelo**

1. Haga clic en el conector de la lista. Se abre su pantalla de preferencias.
2. Introduzca la URL del servidor Faraday, por ejemplo `https://yourdashboard.apps.faradaysec.com/`.
3. Introduzca el nombre de su espacio de trabajo (workspace). Si lo deja vacío, se utiliza `my_workspace`.
4. Introduzca su nombre de usuario y su contraseña.
5. Haga clic en **Save**.

**3. Pruébelo**

Haga clic en el conector de la lista y elija **Run Test**. Si todo está configurado correctamente, aparece un escaneo de prueba en su panel de Faraday. De lo contrario, un mensaje de error le sugiere qué corregir.

**4. Asócielo a sus escaneos**

- **CLI:** pase `-tk:<connectorname>`.
- **Escaneos programados:** en las preferencias del escaneo programado, en la pestaña **Notifications**, seleccione el conector en **Issue Tracker #1** o **#2**.

### Creación del conector desde la CLI

```lua
-- Add a Faraday tracker
scancore -tracker:add
-- Enter the type (Faraday) and a name for the tracker, then press Enter.

-- Configure it
scancore -tracker:set to:mytrackername -key:api.url -v:"https://yourdashboard.apps.faradaysec.com/"
scancore -tracker:set to:mytrackername -key:auth.username.encrypted -v:yourusername
scancore -tracker:set to:mytrackername -key:auth.password.encrypted -vsecret

-- Test it
scancore -tracker:send -tid:TEST -to:mytrackername
```
