# Jenkins

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [Introducción](#intro)
- [Activación de un agente de Syhunt](#agents)
- [Antes de instalar Syhunt (Windows)](#preinstall_win)
- [Antes de instalar Syhunt (Linux)](#preinstall_linux)
- [Agregar Syhunt a un pipeline](#pipeline_integration)
- [Función `scanURL`](#scanurl)
- [Función `scanCode`](#scancode)
- [Condiciones de aprobación/fallo](#pfcond)
- [Programación de escaneos](#sched)

<a id="intro"></a>

## Introducción

Puede ejecutar escaneos de Syhunt desde un script de pipeline de Jenkins, incorporando Syhunt Dynamic, Syhunt Code y Syhunt Mobile a su pipeline de entrega continua, programando escaneos y mucho más.

### Dónde instalar Syhunt

Syhunt puede instalarse en:

1. **La propia máquina de Jenkins**, de modo que Syhunt y el servidor Jenkins se ejecuten uno al lado del otro; o
2. **Una máquina independiente que actúa como agente de Jenkins**, a la que el servidor Jenkins principal llama de forma remota mediante SSH.

El uso de agentes de CI es una práctica recomendada habitual en los entornos DevOps, por lo que recomendamos encarecidamente la segunda opción. Por motivos de seguridad y rendimiento, los entornos de producción también deberían utilizar una máquina dedicada como agente.

En Windows o Linux, **instale Syhunt después de implementar y configurar Jenkins**. Así, el instalador de Syhunt detecta Jenkins e instala automáticamente las extensiones necesarias. Si instaló Syhunt primero, simplemente vuelva a ejecutar el instalador de Syhunt.

Recuerde que Syhunt se licencia por dispositivo: cada máquina agente necesita su propia licencia.

<a id="agents"></a>

## Activación de un agente de Syhunt

Una vez implementadas y configuradas las instalaciones de Jenkins principal (controlador) y del agente, ponga el agente a disposición del controlador:

1. En el panel de Jenkins del controlador, haga clic en **Manage Jenkins** en la barra lateral.<br>![](../../images/jenkins_manage.png)
2. En **System Configuration**, haga clic en **Manage Nodes and Clouds**.<br>![](../../images/jenkins_managenodes.png)
3. En la pantalla **Nodes**, haga clic en **New Node** en la barra lateral.<br>![](../../images/jenkins_newnode.png)
   1. Asigne un nombre al nodo.<br>![](../../images/jenkins_nodename.png)
   2. Seleccione **Permanent Agent** y haga clic en **OK**.
   3. Establezca **# of executors** en **2**.<br>![](../../images/jenkins_labels.png)
   4. Establezca **Remote root directory** en el directorio de Jenkins del agente: `/var/lib/jenkins` en Linux. En Windows, utilice el directorio `.jenkins`, normalmente `C:\Users\<youruser>\.jenkins` o `C:\windows\system32\config\systemprofile\AppData\Local\Jenkins\.jenkins`; compruebe cuál existe en el agente.
   5. Asigne al nodo una etiqueta que utilizará más adelante para referirse a él, por ejemplo `Syhunt`.
   6. Deje **Usage** con su valor predeterminado.<br>![](../../images/jenkins_launchmethod.png)
   7. Establezca **Launch method** en **Launch agents via SSH**.
   8. Introduzca el nombre de host o la dirección IP de la máquina agente.
   9. En **Credentials**, haga clic en **Add** e introduzca el nombre de usuario y la contraseña del usuario de Jenkins del agente.
   10. Establezca la **Host Key Verification Strategy**:
       - Si no tiene una credencial SSH, utilice **Non verifying Verification Strategy**.<br>![](../../images/jenkins_hostkey.png)
       - Si creó una credencial SSH de Jenkins en el agente, como se describe en la [documentación de Jenkins](https://www.jenkins.io/doc/book/using/using-agents/), utilice **Manually provided key Verification Strategy**. Se recomienda utilizar una estrategia de verificación para mejorar la seguridad, especialmente en producción.
   11. Deje **Availability** con su valor predeterminado.
   12. Haga clic en **Save**.
4. Si aún no lo ha hecho, instale Syhunt en la máquina agente como se describe a continuación.

<a id="preinstall_win"></a>

## Antes de instalar Syhunt (Windows)

Después de implementar y configurar Jenkins:

1. Si va a utilizar `scanCode()` para escanear URL de Git, instale [Git for Windows](https://gitforwindows.org/).
2. Instale Syhunt como se describe en la [guía de instalación](../installation/install-windows.md).

<a id="preinstall_linux"></a>

## Antes de instalar Syhunt (Linux)

Después de implementar y configurar Jenkins, cambie el usuario de Jenkins por su usuario actual (siempre que no sea `root`) o por otro usuario que elija. Desaconsejamos ejecutar Jenkins como `root`, ya que podría exponer el sistema operativo y los repositorios de Jenkins.

1. Edite el archivo de configuración de Jenkins:
   - CentOS: `sudo vi /etc/sysconfig/jenkins`
   - Ubuntu: `sudo vi /etc/default/jenkins`
2. Cambie `JENKINS_USER="jenkins"` por `JENKINS_USER="userofyourchoice"`.
3. Otorgue al nuevo usuario la propiedad de los directorios principales de Jenkins:
   ```bash
   sudo chown -R userofyourchoice:userofyourchoice /var/lib/jenkins
   sudo chown -R userofyourchoice:userofyourchoice /var/log/jenkins
   sudo chown -R userofyourchoice:userofyourchoice /var/cache/jenkins
   ```
4. Reinicie Jenkins:
   ```bash
   sudo systemctl restart jenkins
   ```
5. Con la sesión iniciada como ese usuario, instale Syhunt como se describe en la [guía de instalación para Linux](../installation/install-linux.md). Si va a utilizar `scanCode()` para escanear URL de Git, instale también Git (se explica en la misma guía).

<a id="pipeline_integration"></a>

## Agregar Syhunt a un pipeline

1. En el panel de Jenkins, abra el pipeline.
2. Haga clic en **Configure** en la barra lateral.
3. En la pestaña **Pipeline**, desmarque **Use Groovy Sandbox** si está seleccionado.
4. Agregue código como el siguiente en el punto adecuado de su script de pipeline:

   ```groovy
   def rootDir = pwd()
   def syhunt = load "${rootDir}/../workspace@script/syhunt/syhunt.groovy"
   syhunt.scanURL([target: 'http://somewebsite.com/', huntMethod: 'appscan', pfcond: 'fail-if:risk=mediumup'])
   ```

   Un ejemplo completo:

   ```groovy
   #!/usr/bin/env groovy

   // If you're not using an agent, change the next line to just: node {
   node ("Syhunt") {
       stage('Scan') {
           def rootDir = pwd()
           def syhunt = load "${rootDir}/../workspace@script/syhunt/syhunt.groovy"
           syhunt.scanURL([target: 'http://somewebsite.com/', huntMethod: 'appscan', pfcond: 'fail-if:risk=mediumup'])
       }
   }
   ```
5. Haga clic en **Save**.

### Ejecución de la compilación

Cuando se ejecute el pipeline, su salida de consola será similar a la siguiente:

```
[Pipeline] echo
Preparing to scan URL: http://somewebsite.com/
[Pipeline] echo
VULNERABLE!
Found 2 vulnerabilities
SYHUNT URLSCAN 6.8.5.4 PLATINUM EDITION (c) 2020 Syhunt
...
[Pipeline] echo
Build problem: found Medium risk vulnerabilities.
[Pipeline] }
[Pipeline] // stage
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: FAILURE
```

<a id="scanurl"></a>

## Función `scanURL`

Inicia un escaneo de Syhunt Dynamic.

| Parámetro | Descripción |
|---|---|
| `target` **(obligatorio)** | La URL que se escaneará, por ejemplo `http://www.somesite.com`. |
| `huntMethod` | El [método de escaneo](../scanning/hunt-methods.md) que se utilizará. Si se omite, se utiliza el método predeterminado. |
| `pfcond` | Hace fallar la compilación cuando se cumple una [condición de aprobación/fallo](#pfcond). |
| `timelimit` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. El escaneo se cancela al alcanzarlo. Sin límite de forma predeterminada. |

Devuelve un mapa con:

| Clave | Descripción |
|---|---|
| `outFilename` | El nombre de archivo del informe generado. |
| `outResultHTML` | El contenido del informe generado, como texto HTML. |

<a id="scancode"></a>

## Función `scanCode`

Inicia un escaneo de Syhunt Code.

| Parámetro | Descripción |
|---|---|
| `target` **(obligatorio)** | La URL de un repositorio, o una carpeta o un archivo de código fuente local. |
| `huntMethod` | El [método de escaneo](../scanning/hunt-methods.md) que se utilizará. Si se omite, se utiliza el método predeterminado. |
| `pfcond` | Hace fallar la compilación cuando se cumple una [condición de aprobación/fallo](#pfcond). |
| `branch` | La rama de Git que se escaneará. Si se omite, el cliente Git obtiene la rama predeterminada. No es necesario para carpetas o archivos locales. |
| `timelimit` | Tiempo máximo de escaneo, por ejemplo `1d`, `3h`, `2h30m`, `50m`. Sin límite de forma predeterminada. |

Devuelve el mismo mapa que `scanURL()`.

```groovy
syhunt.scanCode([target: 'https://github.com/someuser/somerepo.git', huntMethod: 'normal', pfcond: 'fail-if:risk=mediumup'])
syhunt.scanCode([target: 'C:\\www\\', huntMethod: 'normal', pfcond: 'fail-if:risk=mediumup'])
```

<a id="pfcond"></a>

## Condiciones de aprobación/fallo

| Condición | Falla si… |
|---|---|
| `high` o `fail-if:risk=high` | se encuentra una vulnerabilidad o amenaza de riesgo alto (High). |
| `medium` o `fail-if:risk=mediumup` | se encuentra una vulnerabilidad o amenaza de riesgo medio (Medium) o alto (High). |
| `low` o `fail-if:risk=lowup` | se encuentra una vulnerabilidad o amenaza de riesgo bajo (Low), medio (Medium) o alto (High). |

<a id="sched"></a>
<a id="sched_begin"></a>

## Programación de escaneos

1. En el panel de Jenkins, abra el pipeline.
2. Haga clic en **Configure** en la barra lateral.
3. En la pestaña **Build Triggers**, seleccione **Build periodically** e introduzca la programación.
4. Haga clic en **Save**.

<a id="sched_end"></a>
