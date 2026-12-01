# Reporte de Errores y Soporte

> **Se aplica a:** Syhunt Hybrid 6.8.20

**Contenido**

- [Escaneos DAST largos](#lenghtyscans)
- [Reportar un falso positivo](#falsepositivereport)
- [Reportar un falso negativo](#falsenegativereport)
- [Reportar un problema de rastreo](#crawlingissuereport)
- [Reportar otros errores](#bugreport)
- [Crear un registro de depuración](#debuglogcreation)
- [Abrir un ticket de soporte](#supportticketcreation)

<a id="lenghtyscans"></a>

## Escaneos DAST largos

Escanear un sitio web con una gran cantidad de contenido generado dinámicamente puede llevar mucho tiempo. Consulte [Ajuste de Rendimiento](../installation/performance-tuning.md) para entender por qué y cómo puede abordarse.

<a id="falsepositivereport"></a>

## Reportar un falso positivo

Un *falso positivo* es un hallazgo que, tras una revisión manual, resulta no ser una vulnerabilidad ni una debilidad. Para reportarlo y que pueda corregirse:

1. Describa cada falso positivo con el mayor detalle posible.
2. [Cree un registro de depuración](#debuglogcreation).
3. [Abra un ticket de soporte](#supportticketcreation) y adjunte los archivos de depuración y su descripción.

<a id="falsenegativereport"></a>

## Reportar un falso negativo

Un *falso negativo* es una vulnerabilidad que existe en el sitio web o en el código de destino, pero que no se detectó. Para reportarlo y que pueda corregirse:

1. Describa el tipo de vulnerabilidad (por ejemplo, inyección SQL).
2. **Escaneos de código:** incluya los **fragmentos relevantes** del código fuente que contienen la vulnerabilidad no detectada.
3. **Escaneos dinámicos:** describa el caso con el mayor detalle posible, incluyendo:
   - la URL afectada, si la hay;
   - los pasos que siguió para confirmar la vulnerabilidad;
   - en el caso de fallas de inyección, el parámetro afectado, los datos inyectados y una muestra de la respuesta de la aplicación.
4. [Cree un registro de depuración](#debuglogcreation).
5. [Abra un ticket de soporte](#supportticketcreation) y adjunte los archivos de depuración, su descripción y los fragmentos de código.

<a id="crawlingissuereport"></a>

## Reportar un problema de rastreo

1. Indíquenos si la URL de destino está protegida por una barrera, como la autenticación mediante formulario de inicio de sesión. Esto nos ayuda a revisar el procedimiento, la configuración o el método utilizados y a sugerir o realizar ajustes en la herramienta.
2. Si la URL que no se rastrea correctamente es accesible, envíenosla junto con credenciales de prueba (si es necesario), para que podamos probarla directamente desde nuestro laboratorio.
3. Si no es posible, [cree un registro de depuración](#debuglogcreation).
4. [Abra un ticket de soporte](#supportticketcreation) y adjunte los archivos de depuración y una descripción del problema.

<a id="bugreport"></a>

## Reportar otros errores

1. Describa el problema con el mayor detalle posible, para que podamos investigarlo y reproducirlo en nuestro laboratorio.
2. Tome una captura de pantalla del problema.
3. [Cree un registro de depuración](#debuglogcreation).
4. [Abra un ticket de soporte](#supportticketcreation) y adjunte los archivos de depuración, su descripción y la captura de pantalla.

<a id="debuglogcreation"></a>

## Crear un registro de depuración

1. Abra la pantalla de sesiones desde **Menu → Past Sessions**.

   ![](../../images/pastsessions.jpg)

2. Haga clic con el botón derecho en la sesión que desea depurar y elija **Debug → Export Full Data** para guardar el archivo.

   ![](../../images/session_debuglog.png)

Esto crea un archivo de depuración con la extensión `.sse`. Envíelo a Syhunt para su análisis.

<a id="supportticketcreation"></a>

## Abrir un ticket de soporte

Un ticket de soporte es la mejor forma de reportar un error o pedir ayuda.

1. Vaya al [área de tickets de soporte](https://syhunt.ladesk.com/my_tickets#My-Tickets) y haga clic en **Submit Ticket**.
2. Si aún no tiene una cuenta, haga clic en **Register**, introduzca una dirección de correo electrónico válida y su nombre, y haga clic en **Register**. Consulte su correo electrónico para obtener sus datos de inicio de sesión; luego vuelva a la página de inicio de sesión, inicie sesión y haga clic en **Submit Ticket**.
3. Complete el formulario: escriba su mensaje, adjunte los archivos que necesite y haga clic en **Send**.

Un agente de soporte de Syhunt revisará el problema, y usted recibirá una copia de cada respuesta por correo electrónico. Espere una respuesta en un plazo de 1 a 2 días hábiles. Puede seguir el estado de sus tickets en [My Tickets](https://syhunt.ladesk.com/my_tickets#My-Tickets) y responder por correo electrónico o desde el área de tickets.
