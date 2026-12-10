# Escaneo Dinámico (DAST)

> **Se aplica a:** Syhunt Dynamic 7.2

**Contenido**

- [Cómo realizar un escaneo dinámico](#dynamic_begin)
- [Iniciar sesión manualmente en el navegador](#manuallogin)
- [Escanear desde la línea de comandos](#cli)
- [Escanear direcciones IPv6](#ipv6)
- [Evitar que se reporte una vulnerabilidad](#advanced_vulnignore)
- [Requisitos previos al escaneo](#dynscanreq)
- [Guías relacionadas](#related)

<a id="begin"></a>
<a id="dynamic_begin"></a>

## Cómo realizar un escaneo dinámico

En un escaneo dinámico estándar (también llamado escaneo de caja negra), Syhunt inyecta datos en la aplicación web y luego analiza las respuestas para determinar si el código es vulnerable a ataques específicos contra aplicaciones web.

<a id="languages"></a>

### Principales lenguajes compatibles

ASP (Classic) · ASP.NET · Java / JSP · JavaScript · Lua · Perl · PHP · Python · Ruby

<a id="languagesend"></a>

### Ejecución del escaneo

Siga estos pasos para ejecutar un escaneo dinámico y generar un informe de vulnerabilidades:

1. ⚠️ Asegúrese de cumplir los [requisitos previos al escaneo](#dynscanreq) y de estar autorizado para escanear el destino.
2. [Habilite la Web UI](../installation/web-ui.md#firststeps), si aún no lo ha hecho.
3. En la Web UI de Syhunt, haga clic en el botón **New Scan** de Dynamic.<br>![](../../images/dynamic_icon.png)
4. Introduzca la URL del sitio web que desea escanear.<br>![](../../images/dynamic_targetdef.png)
5. Seleccione un método de escaneo. Recomendamos **Application Scan (Default)**, que busca todas las vulnerabilidades con la configuración recomendada. Los métodos se explican en [Métodos de Escaneo](hunt-methods.md).
6. *(Opcional)* Haga clic en **Preferences**. En la pestaña **Technologies**, seleccione las tecnologías que utiliza el sitio web de destino. En la misma pantalla puede cambiar otras preferencias específicas del sitio. Revise la configuración y haga clic en **Save**.
7. Seleccione un modo de motor o mantenga seleccionado el modo predeterminado. Consulte [Modos del Motor](engine-modes.md).
8. Haga clic en **Start Scan**.

Al finalizar el escaneo, haga clic en **View Report** para abrir los resultados como informe HTML, o en **Export** para descargarlos en el formato que prefiera.

![](../../images/dynamic_genreport.png)

<a id="manuallogin"></a>

### Iniciar sesión manualmente en el navegador

Consulte [Cómo realizar un escaneo autenticado manual con Syhunt Sandcat](authenticated-scanning.md#auth_manual).

<a id="cli"></a>

### Escanear desde la línea de comandos

Consulte [Línea de Comandos: escaneos dinámicos](../integrations/command-line.md#cli_dynamic_begin).

<a id="ipv6"></a>

### Escanear direcciones IPv6

Syhunt Dynamic es totalmente compatible con destinos IPv6. Escriba la dirección entre corchetes, por ejemplo:

```
http://[2001:4860:0:2001::68]/index.php
```

<a id="advanceddyn"></a>
<a id="advanced_vulnignore"></a>

## Evitar que se reporte una vulnerabilidad

Puede impedir que se reporten vulnerabilidades específicas mediante ID de exclusión o reglas de exclusión:

1. Abra **Targets** en el menú<br>![](../../images/menu_targets.png)<br>y haga clic en el destino de la lista.
2. Vaya a la pestaña **Manage**.
3. En el grupo **Exclusions**, haga clic en **Vulnerabilities**.
4. Escriba el ID o la regla de exclusión y haga clic en **Add**.

![](../../images/dynamic_ignorelist.png)

Cada entrada de vulnerabilidad de un informe termina con su ID de exclusión. Los ID de exclusión son la forma más sencilla y recomendada de suprimir un hallazgo. Para escenarios más amplios, puede escribir [reglas de exclusión](ignore-rules.md).

Para preguntas comunes, consulte las [Preguntas Frecuentes](../getting-started/faq.md#dynamic_begin).

<a id="dynscanreq"></a>
<a id="dynscanreq_begin"></a>

## Requisitos previos al escaneo

1. ⚠️ **Solo los administradores del sistema, u otras personas responsables del destino, deben usar este software. No escanee sitios web que no estén bajo su control directo.**
   - Si necesita escanear un sitio web que no controla, obtenga primero un permiso por escrito de su propietario o administrador.
   - Como buena práctica, haga una copia de seguridad del código fuente y de la base de datos del sitio web antes de escanear. En casos excepcionales, las pruebas de inyección contra un sitio web inseguro y frágil pueden contaminar la base de datos o alterar archivos de forma que afecte al funcionamiento del sitio.
2. Asegúrese de cumplir los [requisitos de conexión a Internet](../installation/install-windows.md#sysreq_net).
3. Lea y acepte el [EULA de Syhunt](https://www.syhunt.com/en/?n=Legal.EULA) antes de iniciar cualquier escaneo.

<a id="dynscanreq_end"></a>
<a id="related"></a>

## Guías relacionadas

- [Métodos de Escaneo](hunt-methods.md): elija el método de escaneo adecuado.
- [Escaneo Autenticado](authenticated-scanning.md): escanee áreas protegidas por inicio de sesión.
- [Programación de Escaneos](scheduling.md): ejecute escaneos automáticamente.
- [Informes](reporting.md): personalice los informes.
- [Especificaciones Técnicas](../reference/technical-specifications.md#specsbegin): requisitos del sistema.
