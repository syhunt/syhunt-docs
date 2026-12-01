# Programación de Escaneos

> **Se aplica a:** Syhunt Hybrid 7.2

<a id="begin"></a>
<a id="scheduling_begin"></a>

## Cómo programar un escaneo

1. [Habilite la Web UI](../installation/web-ui.md#firststeps), si aún no lo ha hecho.
2. En la Web UI de Syhunt, haga clic en **New → Scheduled Scan**.<br>![](../../images/scheduler_new.png)
3. Se abre la pantalla **Schedule New**.
4. En la pestaña **General**, introduzca un nombre para el escaneo programado (por ejemplo, `MyScan`), complete los datos del destino y elija un método de escaneo.
5. En la pestaña **Report**, configure las opciones de generación de informes.
6. En la pestaña **Schedule**, defina cuándo debe ejecutarse el escaneo.<br>![](../../images/scheduler_scheduletab.png)
7. Haga clic en **Save**.
8. Confirme que la nueva programación aparece en la lista de escaneos programados en `https://127.0.0.1:8018/syhunt/?n=scanschedule`.

## Envío de informes por correo electrónico

**1. Cree un conector de correo electrónico**

1. Haga clic en **Connectors** en el menú superior de la Web UI.<br>![](../../images/menu_connectors.png)
2. Haga clic en **Add**. Se abre la pantalla **New Connector**.
3. Introduzca un nombre para el conector (por ejemplo, `MyEmail`).
4. Establezca **Type** en **Email**.
5. Haga clic en **Create** y, después del mensaje de éxito, en **Close**.

**2. Configure el conector**

1. Haga clic en el conector que acaba de crear. Se abre su pantalla de preferencias.
2. Introduzca las direcciones de correo electrónico del remitente y del destinatario.
3. Introduzca el host SMTP y las credenciales de autenticación.
4. Haga clic en **Save**.

**3. Asocie el conector a un escaneo programado**

1. Abra **Scans** en el menú superior y haga clic en **Scheduled Scans**.
2. Haga clic en el escaneo programado cuyos informes desea recibir por correo electrónico. Se abre su cuadro de diálogo de preferencias.
3. En la pestaña **Notifications**, seleccione **Email the report when the scan is finished**.<br>![](../../images/scheduler_emailtab.png)
4. Elija su conector de correo electrónico en la lista (`MyEmail` en la captura de pantalla anterior).
5. Haga clic en **Save**.

## Revisión de resultados

Puede revisar en cualquier momento los resultados de los escaneos anteriores y en curso: abra la página de inicio de Syhunt Hybrid y haga clic en **Scans** en el menú superior.


<a id="end"></a>
