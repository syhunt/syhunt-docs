# Escaneo de API Web

> **Se aplica a:** Syhunt API 7.2

**Contenido**

- [Cómo funciona el escaneo de API](#api_begin)
- [Formatos de especificación compatibles](#specformats)
- [Ejecución de un escaneo de API](#running)
- [Especificaciones de demostración](#demospecs)
- [Evitar que se reporte una vulnerabilidad](#advanced_vulnignore)
- [Métodos de escaneo para API](#huntmethods_begin)
- [Programación de escaneos de API](#scheduling_begin)
- [Requisitos previos al escaneo](#apiscanreq)
- [Alojamiento y carga de especificaciones](#specsources)
- [Salvaguardas contra el escaneo accidental](#safeguards)
- [Requisitos del formato de la especificación](#specreqs)

<a id="begin"></a>
<a id="api_begin"></a>

## Cómo funciona el escaneo de API

Un escaneo de API funciona de forma muy parecida a un [escaneo dinámico tradicional](dynamic-scanning.md): Syhunt inyecta datos de prueba en los endpoints de la API y analiza las respuestas para averiguar si la API es vulnerable a ataques específicos a nivel de aplicación.

La diferencia está en el punto de partida. Un escaneo dinámico parte de una URL y rastrea el sitio; un escaneo de API parte de una **especificación de API** (una URL o un archivo). En lugar de rastrear, Syhunt mapea la API a partir de la especificación y luego ejecuta un paso de **validación del esquema**, una forma de prueba funcional que confirma que la API existe y se comporta según lo especificado antes de que comiencen las pruebas de seguridad. Si encuentra una discrepancia importante, el escaneo se detiene automáticamente y muestra una advertencia, para que no obtenga resultados engañosos.

<a id="specformats"></a>

## Formatos de especificación compatibles

- API Blueprint
- OpenAPI 2 y 3
- Swagger 1, 2 y 3
- Postman Collection 1, 2 y 2.1
- GraphQL (con anotaciones REST)
- I/O Docs
- Google Discovery
- RAML
- WADL

<a id="specformatsend"></a>

Antes de escanear, Syhunt comprueba que la URL de la especificación sea válida y esté en un formato compatible, y rechaza cualquier especificación incompatible o no válida. La licencia básica admite los formatos principales (OpenAPI 2 y 3, Swagger 1 a 3 y API Blueprint), que en conjunto cubren más del 95 % de las especificaciones de API que se usan hoy en día. Otras licencias pueden agregar GraphQL, I/O Docs, Google Discovery, RAML y WADL.

Como las API son cajas negras, Syhunt necesita una especificación para escanear una: proporciona la estructura y las definiciones de los endpoints que guían las pruebas. Syhunt es ampliamente compatible, pero recomendamos [API Blueprint](https://apiblueprint.org/). Su sintaxis Markdown clara y legible, sus sólidas funciones de documentación y su fácil integración en los flujos de trabajo de desarrollo y pruebas encajan con el enfoque de Syhunt en la facilidad de uso.

<a id="running"></a>

## Ejecución de un escaneo de API

1. ⚠️ Asegúrese de cumplir los [requisitos previos al escaneo](#apiscanreq) y de estar autorizado para escanear la API de destino. Syhunt incluye [salvaguardas](#safeguards) contra el escaneo de API que no están bajo su control directo.
2. [Habilite la Web UI](../installation/web-ui.md#firststeps), si aún no lo ha hecho.
3. En la Web UI, haga clic en el botón **New Scan** de API.<br>![](../../images/newscanbutton_api.png)
4. Introduzca la URL de la especificación de la API, por ejemplo `http://mysite/api/openapi.json`. Para probarlo, utilice una de las [especificaciones de demostración](#demospecs).

   > [!NOTE]
   > Obtendrá un error **Invalid target** si introduce la URL de la propia API en lugar de la URL de su especificación, o si la especificación no es válida.
5. Seleccione un método de escaneo. Recomendamos **Application Scan (Default)**, que busca todas las vulnerabilidades con la configuración recomendada. Consulte [Métodos de Escaneo](hunt-methods.md).
6. Seleccione un modo de motor o mantenga seleccionado el modo predeterminado. Consulte [Modos del Motor](engine-modes.md).
7. *(Opcional)* Haga clic en **Preferences** junto a la URL de destino para personalizar la configuración de la API.
8. Haga clic en **Start Scan**.

Puede hacer clic en **View Report** en cualquier momento durante el escaneo para ver los resultados obtenidos hasta ese momento en un informe HTML.

Para escanear desde la línea de comandos, consulte [Línea de Comandos: escaneos de API](../integrations/command-line.md#cli_api_begin).

<a id="demospecs"></a>

## Especificaciones de demostración

La Web UI incluye API vulnerables simuladas para demostraciones y pruebas. Dirija el escáner a una de las URL de especificación siguientes. Estas especificaciones solo hacen referencia a endpoints accesibles localmente y no contienen vulnerabilidades reales; simplemente simulan un comportamiento vulnerable para que pueda probar y aprender de forma segura.

| Formato | URL de la especificación |
|---|---|
| API Blueprint | `http://spec.syhunt.test/vulnapisim.apib` |
| OpenAPI 3 | `http://spec.syhunt.test/vulnapisim_openapi3.json` |
| Swagger 2 | `http://spec.syhunt.test/vulnapisim_swagger2.json` |
| Postman 2.1 | `http://spec.syhunt.test/vulnapisim_postman2.1.json` |
| Postman 1 | `http://spec.syhunt.test/vulnapisim_postman1.json` |

<a id="advanced_vulnignore"></a>

## Evitar que se reporte una vulnerabilidad

Los hallazgos de los escaneos de API pueden suprimirse [de la misma forma que en los escaneos dinámicos](dynamic-scanning.md#advanced_vulnignore), utilizando los ID de exclusión que aparecen en los informes.

<a id="huntmethods_begin"></a>

## Métodos de escaneo para API

La mayoría de los [métodos de escaneo](hunt-methods.md) disponibles para los escaneos dinámicos también funcionan para los escaneos de API, con una diferencia importante en el método **Top 10**:

- Para aplicaciones web, cubre el **OWASP Top 10 for Web Applications**: inyección, autenticación defectuosa, cross-site scripting, etc.
- Para API, cubre **tanto** el OWASP Top 10 for Web Applications **como** el **OWASP API Security Top 10**, que agrega riesgos específicos de las API, como la autorización defectuosa a nivel de objeto (BOLA), la exposición excesiva de datos, la falta de limitación de solicitudes y las configuraciones incorrectas específicas de las API.

Esto refleja un principio de Syhunt: el OWASP Top 10 clásico sigue siendo muy relevante para las API, porque muchos riesgos de las aplicaciones web también aparecen a nivel de API. Aplicar ambas listas proporciona una evaluación Top 10 realmente completa, que cubre tanto los riesgos que las API heredan de las aplicaciones web como los que son exclusivos de las API.

Los métodos que no se aplican a las API no están disponibles. Si inicia un escaneo de API con uno de ellos, Syhunt lo cancela y muestra una advertencia.

<a id="scheduling_begin"></a>

## Programación de escaneos de API

Los escaneos de API se programan de la misma forma que los escaneos dinámicos. Consulte [Programación de Escaneos](scheduling.md).

<a id="apiscanreq"></a>

## Requisitos previos al escaneo

1. ⚠️ **Se requiere una especificación de API (URL o archivo).** Como las API son cajas negras, es imposible realizar un escaneo preciso y completo sin ella: la especificación define los endpoints, los parámetros y el comportamiento esperado que guían las pruebas.
   - Los equipos de seguridad no siempre tienen acceso a las especificaciones de las API. Si es su caso, solicítelas al equipo de desarrollo antes de empezar. Trate cualquier API sin documentación adecuada o sin especificación como un riesgo de seguridad, ya que no puede probarse, revisarse ni supervisarse de forma eficaz.
2. ⚠️ **Solo los administradores del sistema, u otras personas responsables del destino, deben usar este software. No escanee API que no estén bajo su control directo.**
   - Si necesita escanear una API que no controla, obtenga primero un permiso por escrito de su propietario o administrador.
   - Syhunt incluye [salvaguardas](#safeguards) para evitar el escaneo accidental de API que no están bajo el control de su organización.
   - Como buena práctica, haga una copia de seguridad del código fuente y de la base de datos de la API antes de escanear. En casos excepcionales, las pruebas de inyección contra una API insegura y frágil pueden contaminar la base de datos o alterar archivos de forma que afecte al funcionamiento de la API.
3. Asegúrese de cumplir los [requisitos de conexión a Internet](../installation/install-windows.md#sysreq_net).
4. Lea y acepte el [EULA de Syhunt](https://www.syhunt.com/en/?n=Legal.EULA) antes de iniciar cualquier escaneo.

<a id="specsources"></a>

## Alojamiento y carga de especificaciones

Desde Syhunt 7.1.11, puede enlazar a una especificación alojada en cualquier lugar o cargar un archivo de especificación.

| Origen | Cómo funciona | Inclusiones (archivos referenciados) |
|---|---|---|
| **Alojada** | Introduzca la URL de la especificación. | Admitidas, siempre que todos los archivos incluidos estén en la misma ruta que la especificación principal o por debajo de ella. |
| **Cargada** | Syhunt sirve el archivo en una URL interna como `http://spec.syhunt.test/<specfilename.ext>`. | No admitidas. El archivo debe ser autónomo. |
| **Local** (solo Windows) | Coloque el archivo en `C:\ProgramData\Syhunt\UserData\Specs`. Pasa a estar disponible en `http://localspec.syhunt.test/<specfilename.ext>`, accesible solo desde la red interna para reducir la exposición. | Admitidas. Syhunt obtiene automáticamente los archivos incluidos. |

<a id="safeguards"></a>

## Salvaguardas contra el escaneo accidental

Syhunt cancela automáticamente un escaneo de API a menos que se cumpla una de estas condiciones:

1. El host de la API referenciado en la especificación está en una red interna (un rango de IP privado o una dirección de loopback).
2. El dominio de la API se ha permitido explícitamente agregándolo a la lista Targets. Por ejemplo, si la especificación apunta a `api.mydomain.com`, agregue `mydomain.com` a la lista Targets, ya sea:
   - en la Web UI, en `http://127.0.0.1:8017/syhunt/?n=targets`, o
   - desde la CLI: `scancore -tg:https://mydomain.com -prefset:enabled -v:true`

Si no se cumple ninguna de las condiciones, un mensaje de error explica el problema.

Esta salvaguarda evita que los usuarios escaneen sin querer API externas o de terceros que su organización no controla. Mantiene los escaneos dentro del alcance autorizado, protegiendo tanto al usuario como a los sistemas externos de pruebas no deseadas o no autorizadas.

<a id="specreqs"></a>

## Requisitos del formato de la especificación

Syhunt hace un esfuerzo considerable por aceptar especificaciones no estándar o redactadas de forma poco rigurosa, pero las especificaciones que se alejan demasiado de su formato oficial pueden ser rechazadas, y Syhunt no se compromete a admitir especificaciones mal formadas o que no cumplan el estándar. Si la suya es rechazada, corríjala o utilice una herramienta de terceros para que cumpla el estándar, o conviértala a API Blueprint para obtener la mejor compatibilidad y estabilidad.

<a id="sysreq_begin"></a>

## Requisitos del sistema

Consulte [Especificaciones Técnicas](../reference/technical-specifications.md#specsbegin).
