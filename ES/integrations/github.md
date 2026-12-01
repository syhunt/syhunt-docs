# GitHub

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [Introducción](#intro)
- [Activación de un runner de Syhunt](#activation)
- [Agregar Syhunt a un workflow](#addyml)
- [Funciones de escaneo y condiciones de aprobación/fallo](#dast)
- [Envío de vulnerabilidades a GitHub Issues](#submitissues)

<a id="intro"></a>

## Introducción

Puede iniciar escaneos de Syhunt desde un workflow de GitHub Actions, incorporando Syhunt Dynamic, Syhunt Code y Syhunt Mobile a su pipeline de entrega continua. También puede configurar GitHub como gestor de incidencias en Syhunt, de modo que las vulnerabilidades puedan enviarse a la sección Issues de un proyecto.

El siguiente workflow escanea el código fuente del repositorio, hace fallar el job si se encuentran vulnerabilidades de riesgo medio o alto y adjunta un informe de vulnerabilidades en PDF a los artefactos del job:

```yaml
name: syhunt test
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: [self-hosted, Windows, X64]
    steps:
      - uses: actions/checkout@v2
      - run: Start-CodeScan -pfcond 'medium' -output 'report.pdf'
      - name: 'Syhunt Report'
        uses: actions/upload-artifact@v2
        if: failure()
        with:
          name: syhunt-report
          path: report.pdf
          if-no-files-found: error
```

<a id="activation"></a>

## Activación de un runner de Syhunt

El runner de Syhunt es un runner autoalojado de GitHub Actions que recibe solicitudes de escaneo, ejecuta los escaneos y envía los resultados de vuelta a GitHub.

> [!IMPORTANT]
> Por motivos de seguridad y rendimiento, instale el runner en una máquina virtual independiente o en una máquina física dedicada.

1. Instale [Git for Windows](https://gitforwindows.org/) con la configuración predeterminada.
2. Instale Syhunt Hybrid (`syhunt-hybrid-<version>.exe`) con la configuración predeterminada.
3. En GitHub, abra la página principal del repositorio y:
   1. Haga clic en **Settings**.
   2. En la barra lateral izquierda, haga clic en **Actions** y luego en **Runners**.
   3. Haga clic en **New self-hosted runner**.
   4. Seleccione el sistema operativo **Windows** y la arquitectura **x64**.

   GitHub muestra instrucciones para descargar la aplicación del runner e instalarla en su máquina.
4. Siga esas instrucciones para registrar el runner con el token del repositorio. Al ejecutar `config.cmd`:
   1. Pulse **Enter** para agregar el runner al grupo Default.
   2. Introduzca un nombre para el runner, por ejemplo `syhunt`.
   3. Introduzca una etiqueta para el runner, por ejemplo `syhunt`.
   4. Los mensajes **√ Runner successfully added** y **√ Runner connection is good** confirman el éxito.
   5. Pulse **Enter** para mantener `_work` como carpeta de trabajo.
   6. Elija si desea ejecutar el runner como servicio de Windows.
5. Ejecute `run.cmd`. Debería ver:
   ```
   √ Connected to GitHub
   2022-02-04 19:50:21Z: Listening for Jobs
   ```

Ahora Syhunt puede invocarse desde los workflows de GitHub Actions.

> [!NOTE]
> GitHub elimina automáticamente un runner autoalojado que no se haya conectado a GitHub Actions durante más de 30 días. Además, cada ejecución de un workflow está limitada a 72 horas; las ejecuciones que alcanzan el límite se cancelan.

<a id="addyml"></a>

## Agregar Syhunt a un workflow

Si su repositorio aún no tiene un archivo de workflow, cree uno, por ejemplo `.github/workflows/syhunt.yml`.

**Ejemplo de SAST:** escanea el código fuente del repositorio, hace fallar el job si se encuentran vulnerabilidades de riesgo medio o alto y adjunta un informe en PDF a los artefactos del job:

```yaml
name: syhunt test
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: [self-hosted, Windows, X64]
    steps:
      - uses: actions/checkout@v2
      - run: Start-CodeScan -pfcond 'medium' -output 'report.pdf'
      - name: 'Syhunt Report'
        uses: actions/upload-artifact@v2
        if: failure()
        with:
          name: syhunt-report
          path: report.pdf
          if-no-files-found: error
```

**Ejemplo de DAST:** escanea la aplicación web en funcionamiento después de la implementación, hace fallar el job si se encuentran vulnerabilidades de riesgo medio o alto y adjunta un informe en PDF a los artefactos del job:

```yaml
name: syhunt test
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: [self-hosted, Windows, X64]
    steps:
      - uses: actions/checkout@v2
      - run: Start-DynamicScan -target 'www.productionurl.com' -pfcond 'medium' -output 'report.pdf'
      - name: 'Syhunt Report'
        uses: actions/upload-artifact@v2
        if: failure()
        with:
          name: syhunt-report
          path: report.pdf
          if-no-files-found: error
```

<a id="dast"></a>
<a id="sast"></a>
<a id="passfail"></a>

## Funciones de escaneo y condiciones de aprobación/fallo

Los pasos del workflow invocan las funciones de PowerShell de Syhunt. Consulte la guía de PowerShell para ver todos los parámetros y más ejemplos:

- [`Start-DynamicScan`](powershell.md#dynamicscan)
- [`Start-CodeScan`](powershell.md#codescan)
- [Más ejemplos](powershell.md#examples)
- [Condiciones de aprobación/fallo](powershell.md#pfcond)

![](../../images/integrations_glpassfail.png)

<a id="submitissues"></a>

## Envío de vulnerabilidades a GitHub Issues

Una vez configurado un gestor de incidencias de GitHub, puede enviar una vulnerabilidad a un proyecto con un solo clic.

![](../../images/tracker_github.png)

Consulte [Gestores de Incidencias: GitHub](issue-trackers.md#tracker_github) para saber cómo configurar el gestor, y [Envío de vulnerabilidades a un gestor](issue-trackers.md#tracker_submit) para saber cómo enviar los hallazgos.
