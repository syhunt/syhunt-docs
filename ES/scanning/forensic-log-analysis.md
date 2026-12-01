# Análisis Forense de Registros

> **Se aplica a:** Syhunt Forensic 7.0.13

> [!IMPORTANT]
> En Syhunt Hybrid 7.2, Forensic solo está disponible desde la línea de comandos (el comando `scanlog`; consulte la [guía de Línea de Comandos](../integrations/command-line.md)). Una actualización futura volverá a ponerlo a disposición desde la Web UI. Los pasos de la interfaz que se describen a continuación se aplican a versiones anteriores.

<a id="begin"></a>
<a id="forensic_begin"></a>

## Introducción

Syhunt Forensic (anteriormente Syhunt Insight) investiga los compromisos de aplicaciones web y ayuda a prevenir futuras brechas. Identifica de forma rápida y precisa el origen, el tipo y los métodos de un ataque, para que las organizaciones puedan cerrar las brechas y defenderse de nuevas amenazas.

Syhunt Forensic no es un producto independiente. Complementa las herramientas de pruebas dinámicas (DAST) y estáticas (SAST) de Syhunt centrándose en el análisis posterior a incidentes y la investigación de brechas: mientras que DAST y SAST encuentran y corrigen vulnerabilidades durante el desarrollo y la implementación, Forensic muestra en detalle lo que ocurrió en ataques que ya se han producido. Juntos cubren tanto la prevención como la respuesta.

## Formatos de registro compatibles

Syhunt Forensic reconstruye las sesiones de ataque a partir de los registros de los servidores web más populares. Se basa en los detalles que registran estos registros para distinguir el tráfico legítimo del malicioso, y los ataques automatizados de los manuales, por lo que necesita acceso a ellos:

- Apache
- Nginx
- Microsoft IIS
- Lighttpd

## Ejecución de un escaneo forense

1. Abra Syhunt Hybrid y haga clic en el icono de Syhunt Forensic, o en **New Scan**, en la página de bienvenida.<br>![](../../images/forensic_icon.png)
2. Seleccione el archivo de registro del servidor web que desea analizar. Suele ser un archivo con la extensión `.log`, como `access.log`, o un archivo cuyo nombre empieza por `access_log` y no tiene extensión.
3. Espere a que termine el escaneo.

Al finalizar el escaneo, el registro recibe uno de estos estados:

| Estado | Significado |
|---|---|
| 🟢 **No attacks** | No se encontraron ataques de seguridad de aplicaciones en el registro. |
| 🟠 **Attack Attempts Found** | Hay indicios de posibles ataques, pero no de una brecha confirmada. |
| 🔴 **Breached** | Hay indicios de posibles ataques **y** de una brecha exitosa. |

Haga clic en **Save Results** ![](../../images/hybrid_save_icon.png) en la barra de herramientas para guardar la lista de intentos de ataque.

## Reconstrucción de la sesión de un atacante

Syhunt Forensic puede reconstruir sesiones de ataque completas a partir del registro, separando el tráfico legítimo del malicioso y los ataques automatizados de los manuales. Esto le ayuda a comprender el alcance completo de un incidente.

1. Haga doble clic en un ataque de la lista.
2. En la barra inferior, haga clic en **View All Requests**.
3. Se abre una nueva pestaña. Espere a que termine la reconstrucción.

## Exportación de la lista de atacantes

Puede exportar las direcciones IP identificadas como atacantes y utilizar la lista para reforzar las reglas de su firewall, bloqueando esas direcciones de forma proactiva para evitar nuevos ataques desde los mismos orígenes.

Cuando haya terminado el escaneo, haga clic en el icono de archivo que se muestra a continuación y elija **Save Attacker List**.

![](../../images/forensic_saveattackerlist.png)

## Exclusión de direcciones IP del análisis

1. Haga clic en **Preferences**.<br>![](../../images/forensic_preferencesbtn.png)
2. Vaya a la pestaña **Exclusions**.
3. Haga clic en **Source IPs**.
4. Agregue las direcciones IP que desea ignorar o impórtelas desde un archivo.
5. Haga clic en **OK** para guardar la lista y luego de nuevo en **OK** para cerrar el cuadro de diálogo de preferencias.
6. Vuelva a ejecutar el escaneo.
