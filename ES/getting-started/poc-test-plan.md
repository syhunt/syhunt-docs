# Plan de Pruebas de Concepto

> **Se aplica a:** Syhunt Hybrid 7.2

> [!NOTE]
> Este plan de pruebas se escribió para **Syhunt Hybrid**, la edición completa. Syhunt Community tiene funciones y verificaciones de vulnerabilidades restringidas, por lo que algunos casos de prueba no pueden realizarse con ella y no se detectarán todas las vulnerabilidades.

## Introducción

Este plan de pruebas verifica la funcionalidad, la precisión y el correcto funcionamiento de cada parte clave de Syhunt Hybrid. Está pensado para llevarse a cabo en las instalaciones del cliente después de implementar y activar Syhunt Hybrid, y consiste en escaneos dinámicos y estáticos ejecutados en diversas condiciones que simulan un uso real. Al final, estará familiarizado con las funciones principales del producto y con las opciones de integración, y Syhunt podrá recopilar sus comentarios sobre la usabilidad.

### Casos de prueba

| Fase | Caso de prueba |
|---|---|
| **1. Auditoría dinámica** | [D1: Escanear un sitio web en funcionamiento en busca de vulnerabilidades](#D1) |
| | [D2: Iniciar sesión manualmente en el navegador y escanear un sitio web restringido](#D2) |
| | [D3: Iniciar sesión automáticamente y escanear un sitio web restringido](#D3) |
| | [D4: Solo mapear un sitio web (prueba de rastreo con ejecución de JavaScript)](#D4) |
| | [D5: Realizar un escaneo dinámico incremental](#D5) |
| | [D6: Realizar escaneos dinámicos simultáneos](#D6) |
| **2. Auditoría de código fuente** | [S1: Escanear archivos de código fuente locales](#S1) |
| | [S2: Escanear repositorios Git remotos](#S2) |
| **3. Integración** | [N1: Iniciar un escaneo de código desde la línea de comandos](#N1) |
| | [N2: Iniciar un escaneo dinámico desde la línea de comandos](#N2) |
| | [N3: Crear una incidencia en un gestor a partir de una vulnerabilidad reportada](#N3) |
| | [N4: Generar una exportación compatible con F5 BIG-IP ASM](#N4) |
| **4. Informes** | [R1: Generar un informe HTML estándar](#R1) |
| | [R2: Generar un informe HTML completo](#R2) |
| | [R3: Exportar los resultados del escaneo en XML](#R3) |
| | [R4: Editar una vulnerabilidad reportada](#R4) |
| | [R5: Generar un informe comparativo entre escaneos](#R5) |

<a id="envreq"></a>

## Requisitos del entorno

Los resultados de este plan se obtuvieron en Windows 11 x64 con un Intel Core i9, 64 GB de RAM, un SSD de 1 TB y acceso a Internet. Asegúrese de disponer de un SSD rápido y de acceso a Internet, y de cumplir al menos los [requisitos mínimos del sistema](../reference/technical-specifications.md#specsbegin).

El plan supone que Syhunt Hybrid ya está instalado en la máquina Windows que ejecutará las pruebas y que la Web UI está habilitada. Si no es así:

1. Descargue el ejecutable de instalación desde el enlace proporcionado por Syhunt, haga doble clic en él y siga el instalador (*Next → Next → Finish*). Syhunt Hybrid se abre al hacer clic en **Finish**.
2. [Habilite la Web UI de Syhunt](../installation/web-ui.md#firststeps).
3. En la página de inicio de la Web UI, introduzca la clave Pen-Tester Key del correo electrónico que contenía su enlace de descarga y haga clic en **Apply**. Un mensaje de éxito confirma que Syhunt está listo para las pruebas.

<a id="preyserver"></a>

### Prey Server

Prey Server es un servidor web Apache/PHP portátil que incluye un conjunto de aplicaciones web intencionalmente vulnerables con fines de demostración.

1. Descárguelo desde <https://syhunt.fra1.cdn.digitaloceanspaces.com/tools/hybrid_xtras/syhunt-vulnphpserver.zip>.
2. Descomprímalo en la carpeta que prefiera.
3. Ejecute `PreyServer.exe`.
4. Ejecute `mysql\start.exe` para iniciar el servidor MySQL.
5. Abra <http://127.0.0.1/syhunt/vulndemo> en su navegador. Debería ver la página de bienvenida:

![](../../images/preyserverwin_welcome.png)

### Git para Windows

Los casos de prueba relacionados con Git requieren [Git for Windows](https://gitforwindows.org/). Instálelo con la configuración predeterminada y luego confirme que el comando `git` funciona desde el Símbolo del sistema.

<a id="scantime"></a>

## Tiempos de escaneo estimados

- **Los escaneos dinámicos (fase 1)** tardan unos **5 minutos** cada uno contra los destinos recomendados. El escaneo incremental de [D5](#D5) tarda aproximadamente la mitad.
- **Los escaneos de código (fase 2)** tardan unos **10 segundos** contra los destinos recomendados. Como referencia, un proyecto Java + JavaScript más grande, de unas 200.000 líneas, tarda alrededor de 4 minutos, y un nuevo escaneo incremental del mismo código tarda aproximadamente la mitad. Es decir, Syhunt analiza unos 6 millones de líneas de código por hora, y unos 12 millones por hora en escaneos recurrentes de los mismos destinos.

## Fase 1: Auditoría dinámica

<a id="D1"></a>

### D1. Escanear un sitio web en funcionamiento en busca de vulnerabilidades

**Acción:** Escanear <http://127.0.0.1/syhunt/vulndemo> en busca de vulnerabilidades.

**Resultado esperado:** Al finalizar el escaneo, la pestaña **Vulnerabilities** muestra todos los casos de prueba, del 001 al 012.

[![](../../images/poctestplan_d1.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d1.png)

**Pasos:**

1. Asegúrese de que Prey Server esté en ejecución (consulte [Prey Server](#preyserver)).
2. Abra la página de inicio de Syhunt Hybrid, `https://127.0.0.1:8018/syhunt/`, y haga clic en el botón **New Scan** de Dynamic.<br>![](../../images/dynamic_icon.png)
3. Introduzca `http://127.0.0.1/syhunt/vulndemo` como URL de destino.<br>![](../../images/vulndemo_target.png)
4. Seleccione el método de escaneo **Application Scan (Default)**, que busca todas las vulnerabilidades con la configuración recomendada.
5. Haga clic en **Start Scan**.

<a id="D2"></a>

### D2. Iniciar sesión manualmente en el navegador y escanear un sitio web restringido

**Acción:** Escanear <http://127.0.0.1/syhunt/restricted>, que utiliza autenticación mediante formulario web.

**Resultado esperado:** Al finalizar el escaneo, la pestaña **Vulnerabilities** muestra todos los casos de prueba, del 001 al 003.

[![](../../images/poctestplan_d2.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d2.png)

**Pasos:**

1. Asegúrese de que Prey Server esté en ejecución (consulte [Prey Server](#preyserver)).
2. Asegúrese de que la extensión de navegador [Syhunt Sandcat](../installation/install-windows.md#sandcat) esté habilitada.
3. En su navegador, vaya a <http://127.0.0.1/syhunt/restricted>.
4. Inicie sesión con el usuario **test** y la contraseña **CUBPzjVy**.
5. Haga clic en el icono de Syhunt Sandcat en la barra de herramientas del navegador y luego en **Scan This Site**.<br>![](../../images/sandcat_scanthissite.png)
6. Aparece una pantalla con una captura del sitio web y un mensaje verde **Session Ready**.
7. Seleccione el método de escaneo **Application Scan (Default)**.
8. Haga clic en **Start Scan**.

<a id="D3"></a>

### D3. Iniciar sesión automáticamente y escanear un sitio web restringido

**Acción:** Escanear <http://127.0.0.1/syhunt/restricted_b>, que utiliza autenticación HTTP Basic.

**Resultado esperado:** Al finalizar el escaneo, los resultados muestran todos los casos de prueba, del 001 al 003.

[![](../../images/poctestplan_d3.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d3.png)

**Pasos:**

1. Asegúrese de que Prey Server esté en ejecución (consulte [Prey Server](#preyserver)).
2. Abra `https://127.0.0.1:8018/syhunt/` y haga clic en el botón **New Scan** de Dynamic.<br>![](../../images/dynamic_icon.png)
3. Introduzca `http://127.0.0.1/syhunt/restricted_b` como URL de destino.<br>![](../../images/poctestplan_d3b.png)
4. Seleccione el método de escaneo **Application Scan (Default)**.
5. Haga clic en **Preferences**.<br>![](../../images/poctestplan_d3c.png)
6. En la pestaña **Authentication**, establezca **Authentication** en **Basic**.
7. Introduzca el usuario **test** y la contraseña **test**, y luego haga clic en **Save**.
8. Haga clic en **Start Scan**.

<a id="D4"></a>

### D4. Solo mapear un sitio web (prueba de rastreo con ejecución de JavaScript)

**Acción:** Rastrear <http://test.syhunt.com/spider>.

**Resultado esperado:** Al finalizar el escaneo, al expandir el árbol del sitio en la barra lateral izquierda se muestra la estructura del sitio, incluidos todos los casos de prueba del 001 al 009 dentro del directorio `/passed/`.

![](../../images/spidertest_sitetree.png)

**Pasos:**

1. Abra `https://127.0.0.1:8018/syhunt/` y haga clic en el botón **New Scan** de Dynamic.<br>![](../../images/dynamic_icon.png)
2. Introduzca `http://test.syhunt.com/spider` como URL de destino.<br>![](../../images/spidertest_target.png)
3. Seleccione el método de escaneo **Spider Only**.
4. Haga clic en **Start Scan**.

<a id="D5"></a>

### D5. Realizar un escaneo dinámico incremental

**Acción:** Escanear <http://127.0.0.2/syhunt/vulndemo> dos veces.

**Resultado esperado:** El primer escaneo tarda unos 4 minutos; el segundo, aproximadamente la mitad (unos 2 minutos). Después de cada escaneo, los resultados muestran todos los casos de prueba, del 001 al 012.

[![](../../images/poctestplan_d5.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d5.png)

**Pasos:**

1. Siga los pasos de [D1](#D1), pero utilice `127.0.0.2` en lugar de `127.0.0.1` como destino, ya que el escaneo incremental no está habilitado para `127.0.0.1`.
2. Repita los mismos pasos para escanear `127.0.0.2` por segunda vez.

<a id="D6"></a>

### D6. Realizar escaneos dinámicos simultáneos

**Acción:** Ejecutar dos escaneos simultáneos contra <http://127.0.0.1/syhunt/vulndemo>.

**Resultado esperado:** Al finalizar los escaneos, la pestaña **Vulnerabilities** de cada escaneo muestra todos los casos de prueba, del 001 al 012. La barra lateral derecha muestra el estado de cada escaneo, marcado en rojo.

[![](../../images/poctestplan_d6.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d6.png)

**Pasos:**

1. Siga los pasos de [D1](#D1).
2. Antes de que termine el escaneo, vuelva a la pantalla de inicio de Syhunt Hybrid y repita los pasos 2 a 5 de [D1](#D1) para iniciar un segundo escaneo contra el mismo destino.

## Fase 2: Auditoría de código fuente

<a id="S1"></a>

### S1. Escanear archivos de código fuente locales

**Acción:** Iniciar un escaneo de código contra un archivo comprimido local desde la interfaz de usuario.

**Resultado esperado:** Al finalizar el escaneo, la pestaña **Vulnerabilities** muestra todos los casos de prueba, del 001 al 009.

**Pasos:**

1. Descargue <https://github.com/syhunt/vulnphp/archive/master.zip> con su navegador.
2. Abra la página de inicio de Syhunt Hybrid y haga clic en el botón **New Scan** de Code.<br>![](../../images/code_icon.png)
3. En la pestaña **File**, haga clic en **Choose File** y seleccione el archivo `master.zip` que descargó.
4. Asegúrese de que esté seleccionado el método de escaneo **Code Scan (Default)**.
5. Haga clic en **Start Scan**.

Puede repetir esta prueba con muestras vulnerables en otros lenguajes (el número de casos de prueba varía según el archivo):

| Lenguaje | Archivo |
|---|---|
| Java | <https://github.com/syhunt/vulnjava-wavsep/archive/master.zip> |
| Lua | <https://github.com/syhunt/vulnlua/archive/master.zip> |
| PHP | <https://github.com/syhunt/vulnphp/archive/master.zip> |

<a id="S2"></a>

### S2. Escanear repositorios Git remotos

**Acción:** Iniciar un escaneo de código contra un repositorio Git remoto.

**Resultado esperado:** Al finalizar el escaneo, los resultados muestran todos los casos de prueba, del 001 al 009.

**Pasos:**

1. Abra la página de inicio de Syhunt Hybrid y haga clic en el botón **New Scan** de Code.<br>![](../../images/code_icon.png)
2. Introduzca `https://github.com/syhunt/vulnphp.git` como URL del proyecto.
3. Asegúrese de que esté seleccionado el método de escaneo **Code Scan (Default)**.
4. Haga clic en **Start Scan**.

Puede repetir esta prueba con repositorios en otros lenguajes (el número de casos de prueba varía según el repositorio):

| Lenguaje | Repositorio |
|---|---|
| Java | `https://github.com/syhunt/vulnjava-wavsep.git` |
| Lua | `https://github.com/syhunt/vulnlua.git` |
| PHP | `https://github.com/syhunt/vulnphp.git` |

## Fase 3: Integración

<a id="N1"></a>

### N1. Iniciar un escaneo de código desde la línea de comandos

**Acción:** Escanear <https://github.com/syhunt/vulnphp> desde la interfaz de línea de comandos.

**Resultado esperado:** Al finalizar el escaneo, los resultados muestran todos los casos de prueba, del 001 al 009.

**Pasos:**

1. Abra un Símbolo del sistema en la carpeta de instalación de Syhunt Hybrid (consulte [Línea de Comandos](../integrations/command-line.md#intro)).
2. Ejecute:

   ```
   scancode https://github.com/syhunt/vulnphp.git
   ```

<a id="N2"></a>

### N2. Iniciar un escaneo dinámico desde la línea de comandos

**Acción:** Escanear <http://127.0.0.1/syhunt/vulndemo> desde la interfaz de línea de comandos.

**Resultado esperado:** Al finalizar el escaneo, los resultados muestran todos los casos de prueba, del 001 al 012.

**Pasos:**

1. Asegúrese de que Prey Server esté en ejecución (consulte [Prey Server](#preyserver)).
2. Abra un Símbolo del sistema en la carpeta de instalación de Syhunt Hybrid (consulte [Línea de Comandos](../integrations/command-line.md#intro)).
3. Ejecute:

   ```
   scanurl 127.0.0.1/syhunt/vulndemo
   ```

<a id="N3"></a>

### N3. Crear una incidencia en un gestor a partir de una vulnerabilidad reportada

**Acción:** Crear una incidencia de GitHub a partir de una vulnerabilidad reportada.

**Resultado esperado:** Después de agregar un conector de GitHub y enviar una vulnerabilidad, la vulnerabilidad aparece como una incidencia en su repositorio de GitHub.

**Pasos:**

1. Cree una cuenta de GitHub si no tiene una y cree un repositorio de prueba.
2. Agregue un conector de GitHub en Syhunt como se describe en [Gestores de Incidencias](../integrations/issue-trackers.md).
3. Abra **Scans** en el menú.<br>![](../../images/menu_scans.png)
4. Haga clic en un escaneo con estado **Vulnerable** y cambie a la pestaña **Vulnerabilities**.
5. Seleccione la vulnerabilidad que desea enviar a GitHub.
6. Haga clic en **Send To → *nombre de su conector*** para enviarla.<br>![](../../images/trackers_sendto.png)

<a id="N4"></a>

### N4. Generar una exportación compatible con F5 BIG-IP ASM

**Acción:** Generar un archivo de exportación ASM para un escaneo.

**Resultado esperado:** Después de hacer clic en **Download**, el navegador abre el archivo XML compatible, que luego puede importar en BIG-IP ASM.

**Pasos:**

1. Abra **Scans** en el menú.<br>![](../../images/menu_scans.png)
2. Haga clic con el botón derecho en un escaneo con estado **Vulnerable** y elija **Generate Report**.
3. Seleccione la plantilla de informe **Complete**.
4. Establezca **Format** en **XML ASM generic scanner format**.
5. Haga clic en **Generate** y luego en **Download**.

## Fase 4: Informes

<a id="R1"></a>

### R1. Generar un informe HTML estándar

**Acción:** Generar un informe de un escaneo, ordenando las vulnerabilidades por CVSS 3.

**Resultado esperado:** Después de hacer clic en **Generate**, el navegador le permite descargar el informe HTML.

![](../../images/report.png)

**Pasos:**

1. Abra **Scans** en el menú.<br>![](../../images/menu_scans.png)
2. Haga clic en un escaneo con estado **Vulnerable**, cambie a la pestaña **Vulnerabilities** y haga clic en **Export**.
3. Seleccione la plantilla de informe **Standard**, si aún no está seleccionada.
4. Seleccione el método de ordenación **CVSS**, si aún no está seleccionado.
5. Haga clic en **Generate** (esquina inferior izquierda de la pestaña) y luego en **Download**.

<a id="R2"></a>

### R2. Generar un informe HTML completo

**Acción:** Generar un informe completo de un escaneo, ordenando las vulnerabilidades por CVSS 3.

**Resultado esperado:** Después de hacer clic en **Generate**, el navegador le permite descargar el informe HTML.

**Pasos:**

1. Abra **Scans** en el menú.<br>![](../../images/menu_scans.png)
2. Haga clic en un escaneo con estado **Vulnerable**, cambie a la pestaña **Vulnerabilities** y haga clic en **Export**.
3. Seleccione la plantilla de informe **Complete**.
4. Seleccione el método de ordenación **CVSS**, si aún no está seleccionado.
5. Haga clic en **Generate** (esquina inferior izquierda de la pestaña) y luego en **Download**.

<a id="R3"></a>

### R3. Exportar los resultados del escaneo en XML

**Acción:** Generar un archivo de resultados XML para un escaneo.

**Resultado esperado:** Después de hacer clic en **Download**, el navegador le permite descargar el archivo de resultados XML.

![](../../images/xmlexport.png)

**Pasos:**

1. Abra **Scans** en el menú.<br>![](../../images/menu_scans.png)
2. Haga clic en un escaneo con estado **Vulnerable**, cambie a la pestaña **Vulnerabilities** y haga clic en **Export**.
3. Seleccione la plantilla de informe **Complete**.
4. Establezca el formato de salida en **XML**.
5. Haga clic en **Generate** y luego en **Download**.

<a id="R4"></a>

### R4. Editar una vulnerabilidad reportada

**Acción:** Editar los detalles de una vulnerabilidad reportada.

**Resultado esperado:** Se abre la pantalla de edición de la vulnerabilidad. Después de guardar los cambios, cualquier informe que genere incluirá la información editada.

![](../../images/hybrid_vulnerability_edit.png)

**Pasos:**

1. Abra **Scans** en el menú.<br>![](../../images/menu_scans.png)
2. Haga clic en un escaneo con estado **Vulnerable** y vaya a la pestaña **Vulnerabilities**.
3. Haga clic en una vulnerabilidad. Se abre su pantalla de detalles.
4. En la pestaña **Notes**, agregue algunas notas.
5. Haga clic en **Save**.

<a id="R5"></a>

### R5. Generar un informe comparativo entre escaneos

**Acción:** Generar un informe que compare dos escaneos.

**Resultado esperado:** El informe generado coincide con la pantalla de comparación y muestra los casos de prueba 007 a 009 como eliminados.

[![](../../images/poctestplan_r5.png)](https://www.syhunt.com/pub/screenshots/poctestplan/r5.png)

**Pasos:**

1. Siga los pasos de [S1](#S1), pero extraiga el archivo comprimido en una carpeta y escanee la carpeta.
2. Al finalizar el escaneo, elimine los casos de prueba 007 a 009 de esa carpeta.
3. Vuelva a escanear la carpeta.
4. Abra **Scans** en el menú.<br>![](../../images/menu_scans.png)
5. Seleccione los dos escaneos más recientes y haga clic en **Compare** en la parte superior de la pantalla.<br>![](../../images/sesman_comparison2.png)
