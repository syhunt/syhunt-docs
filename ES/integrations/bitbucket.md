# Bitbucket

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [Introducción](#intro)
- [Activación de un runner de Syhunt](#activation)
- [Agregar Syhunt a su pipeline](#addyml)
- [Funciones de escaneo y condiciones de aprobación/fallo](#dast)
- [Bitbucket Issues](#submitissues)

<a id="intro"></a>

## Introducción

Puede iniciar escaneos de Syhunt desde un archivo de Bitbucket Pipelines, incorporando Syhunt Dynamic, Syhunt Code y Syhunt Mobile a su pipeline de entrega continua. Se admiten runners tanto en Windows como en Linux.

Los siguientes pipelines escanean el código fuente del repositorio, hacen fallar el paso si se encuentran vulnerabilidades de riesgo medio o alto y adjuntan un informe de vulnerabilidades a los artefactos del paso.

**Runner de Windows:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - windows
        script:
          - Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf'
        artifacts:
          - report.pdf
```

**Runner de Linux:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - linux.shell
        script:
          - ${HOME}/syhunt-hybrid/carbon/scancode ${PWD} -pfcond:fail-if:risk=mediumup -rout:${PWD}/report.html
        artifacts:
          - report.html
```

<a id="activation"></a>

## Activación de un runner de Syhunt

El runner de Syhunt es un runner de Bitbucket autoalojado que recibe solicitudes de escaneo, ejecuta los escaneos y envía los resultados de vuelta a Bitbucket.

> [!IMPORTANT]
> Por motivos de seguridad y rendimiento, instale el runner en una máquina virtual independiente o en una máquina física dedicada.

1. Instale Git con la configuración predeterminada:
   - **Windows:** [Git for Windows](https://gitforwindows.org/).
   - **Linux:** el paquete `git` del gestor de paquetes de su distribución.
2. Instale Syhunt Hybrid con la configuración predeterminada (`syhunt-hybrid-<version>.exe` en Windows, `syhunt-hybrid-<version>.jar` en Linux).
3. Ejecute `java -version` en un Símbolo del sistema o en una terminal y compruebe que está instalado Java 22.0.2 o posterior. Si no es así, instale [JDK 22 o posterior](https://www.oracle.com/java/technologies/downloads/).
4. En Bitbucket, abra el repositorio y:
   1. Haga clic en **Repository settings** en la barra lateral izquierda.
   2. Desplácese hasta **Pipelines** y haga clic en **Runners**.
   3. Haga clic en **Add runner**. En **System and architecture**, seleccione **Windows (64-bit)**, o **Linux Shell** si Syhunt está instalado en Linux.
   4. Asigne al runner un nombre (por ejemplo, `Syhunt`) y una etiqueta (por ejemplo, `syhunt`) y haga clic en **Next**.

   Bitbucket muestra instrucciones para descargar la aplicación del runner e instalarla en su máquina.
5. Siga esas instrucciones para activar el runner y luego haga clic en **Next**.

Ahora Syhunt puede invocarse desde sus pipelines de Bitbucket.

<a id="addyml"></a>

## Agregar Syhunt a su pipeline

Si su repositorio aún no tiene un archivo de pipeline, cree `bitbucket-pipelines.yml` en su raíz.

### SAST

Escanea el código fuente del repositorio, hace fallar el paso si se encuentran vulnerabilidades de riesgo medio o alto y adjunta un informe a los artefactos del paso.

**Windows:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - windows
        script:
          - Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf'
        artifacts:
          - report.pdf
```

**Linux:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - linux.shell
        script:
          - ${HOME}/syhunt-hybrid/carbon/scancode ${PWD} -pfcond:fail-if:risk=mediumup -rout:${PWD}/report.html
        artifacts:
          - report.html
```

### DAST

Escanea la aplicación web en funcionamiento después de la implementación, hace fallar el paso si se encuentran vulnerabilidades de riesgo medio o alto y adjunta un informe a los artefactos del paso.

**Windows:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - windows
        script:
          - Start-DynamicScan -target 'www.productionurl.com' -pfcond 'medium' -output 'report.pdf'
        artifacts:
          - report.pdf
```

**Linux:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - linux.shell
        script:
          - ${HOME}/syhunt-hybrid/carbon/scanurl www.productionurl.com -pfcond:fail-if:risk=mediumup -rout:${PWD}/report.html
        artifacts:
          - report.html
```

<a id="dast"></a>
<a id="sast"></a>
<a id="passfail"></a>

## Funciones de escaneo y condiciones de aprobación/fallo

| | Runner de Windows | Runner de Linux |
|---|---|---|
| Escaneos dinámicos | [`Start-DynamicScan`](powershell.md#dynamicscan) (PowerShell) | [`scanurl`](command-line.md#cli_dynamic_begin) |
| Escaneos de código | [`Start-CodeScan`](powershell.md#codescan) (PowerShell) | [`scancode`](command-line.md#cli_code_begin) |
| Condiciones de aprobación/fallo | [PowerShell](powershell.md#pfcond) | [CLI](command-line.md#pfcond) |

Encontrará más ejemplos para Windows en la [guía de PowerShell](powershell.md#examples).

![](../../images/integrations_glpassfail.png)

<a id="submitissues"></a>

## Bitbucket Issues

La integración con Bitbucket Pipelines ya está disponible. La integración con Bitbucket Issues está prevista para una versión futura.
