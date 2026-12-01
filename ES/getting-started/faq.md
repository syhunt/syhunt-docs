# Preguntas Frecuentes

> **Se aplica a:** Syhunt Hybrid 7.2

<a id="dynamic_begin"></a>

## Syhunt Dynamic

**¿Cuánto tarda Syhunt Dynamic en ejecutar todas las pruebas?**

Depende de cuántas páginas y aplicaciones contenga el sitio web y del método de escaneo que elija. Después del rastreo, las verificaciones de aplicaciones web suelen ser la etapa más larga, y su duración aumenta con el tamaño del sitio.

**¿Puedo volver a abrir un escaneo anterior y generar sus informes de nuevo?**

Sí. Abra **Scans** en el menú, haga clic en el escaneo de la lista y luego haga clic en **View Report**, o en **Export** para guardar los datos en un formato específico.

**¿Existe una lista de las pruebas que realiza la versión actual?**

Sí. Abra **Help → Vulnerability Checks** o consulte [Verificaciones de Vulnerabilidades](../reference/vulnerability-checks.md).

**¿Alguna de las pruebas puede bloquear el host de destino?**

Algunas verificaciones de denegación de servicio pueden bloquear el destino. Puede desactivarlas eligiendo un método de escaneo sin pruebas de DoS, como **Complete Scan, No DoS** (consulte [Métodos de Escaneo](../scanning/hunt-methods.md)).

**¿Tiene Syhunt Dynamic problemas con los firewalls personales?**

Deberá permitir que Syhunt realice conexiones salientes. Además, algunos firewalls de software no manejan bien el tráfico intenso, por lo que no recomendamos ejecutar un firewall personal en la misma máquina que Syhunt.

Si la máquina de escaneo ejecuta un firewall con filtrado de salida, intente desactivarlo. En ocasiones hemos visto firewalls que bloquean silenciosamente las conexiones de un programa sin consultar antes al usuario.

**¿Puede Syhunt escanear los puertos 21 (FTP) o 23 (Telnet)?**

No. Syhunt Dynamic no es un escáner de red de propósito general; está especializado en aplicaciones web y API web.

<a id="dynamic_end"></a>

## Nombres de productos

**¿Qué pasó con Sandcat Platinum, TrustSight y Collapse?**

Sandcat Platinum pasó a llamarse Sandcat Pro y más tarde se convirtió en Syhunt Dynamic. Las tecnologías TrustSight y Collapse se integraron en Syhunt Dynamic.
