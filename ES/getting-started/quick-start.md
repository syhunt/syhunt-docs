# Inicio Rápido

> **Se aplica a:** Syhunt Hybrid 7.2

Syhunt Hybrid es una suite multilenguaje de evaluación de seguridad de aplicaciones web. Busca las fallas más comunes de las aplicaciones web desde la perspectiva de un atacante: inyecta datos en las aplicaciones web y analiza sus respuestas para determinar si el código es vulnerable a ataques específicos, como inyección SQL, cross-site scripting (XSS) y muchos otros. Cuando se le solicita, Syhunt también escanea el código fuente de la aplicación en busca de problemas de seguridad.

## ¿Qué puede escanear Syhunt?

Syhunt está diseñado para cubrir una amplia variedad de plataformas:

- **Cualquier plataforma de servidor web** (mediante el escaneo dinámico), ya sea que se ejecute en Unix, Linux o Windows.
- **Dispositivos que sirven páginas web**, como enrutadores y firewalls.
- **Aplicaciones web escritas en** ASP.NET, Java, Node.js, Lua, Perl, PHP, Python, Ruby y muchos otros lenguajes (mediante el escaneo de código fuente).
- **Firewalls de aplicaciones web y sistemas de detección de intrusiones** (mediante sus técnicas de evasión).

<a id="proactivescanner"></a>

## Un enfoque proactivo

Los escáneres de aplicaciones web suelen considerarse similares a un antivirus: reactivos y dependientes de actualizaciones frecuentes de firmas, diarias o al menos semanales. Eso es cierto para los escáneres tradicionales. Sin embargo, desde 2008 Syhunt ha adoptado un enfoque proactivo para crear sus verificaciones y su escáner híbrido, centrándose en las debilidades comunes (CWE) en lugar de en las vulnerabilidades divulgadas individualmente (CVE).

| Escáneres tradicionales y reactivos | El enfoque proactivo de Syhunt |
|---|---|
| Dependen en gran medida de actualizaciones periódicas de firmas orientadas a CVE (**vulnerabilidades conocidas y divulgadas** en aplicaciones de terceros). | No depende de actualizaciones frecuentes. El desarrollo se centra en [una lista de CWE](../reference/vulnerability-checks.md) (**debilidades comunes**). Las verificaciones específicas de CVE se incluyen en las versiones menores y mayores como **complemento** de las verificaciones proactivas. |
| No pueden detectar vulnerabilidades no divulgadas en aplicaciones de terceros. | Detecta **vulnerabilidades tanto divulgadas como no divulgadas** en aplicaciones de terceros: detectar con precisión una sola CWE significa identificar cientos de CVE a la vez. |
| No detectan la mayoría, si no todas, las vulnerabilidades de sus aplicaciones propias. | Es mucho más adecuado para encontrar vulnerabilidades en sus aplicaciones propias. |
| No pueden analizar código fuente. | Realiza **análisis híbrido**: el análisis dinámico complementa el análisis de código fuente (DAST + SAST). |

## Próximos pasos

| Tarea | Guía |
|---|---|
| Ejecutar su primer escaneo dinámico (de caja negra) | [Escaneo Dinámico](../scanning/dynamic-scanning.md) |
| Ejecutar su primer escaneo de código fuente (de caja blanca) | [Escaneo de Código Fuente](../scanning/code-scanning.md) |
| Elegir el método de escaneo adecuado | [Métodos de Escaneo](../scanning/hunt-methods.md) |
| Programar escaneos recurrentes | [Programación de Escaneos](../scanning/scheduling.md) |
| Personalizar los informes | [Informes](../scanning/reporting.md) |
| Comprobar lo que necesita antes de un escaneo dinámico | [Requisitos previos al escaneo](../scanning/dynamic-scanning.md#dynscanreq) |
| Comprobar los requisitos de hardware y software | [Especificaciones Técnicas](../reference/technical-specifications.md#specsbegin) |

<a id="redefineseverity_begin"></a>

## Redefinir la severidad de una vulnerabilidad

Si no está de acuerdo con la severidad asignada a una vulnerabilidad reportada, puede establecer una nueva severidad que se aplicará a todos los escaneos futuros:

1. En la Web UI, abra la pantalla de conectores (![](../../images/menu.png) **Menu → Connectors**).
2. Agregue un conector de tipo **List** llamado `VULNSEVERITY`.
3. Introduzca el ID único de verificación de la vulnerabilidad, seguido de `=` y la nueva severidad. Por ejemplo: `C-1603660271-7241=low`
4. Haga clic en **Add** para agregar la entrada a la lista.
5. Haga clic en **Save** para guardar la lista.
