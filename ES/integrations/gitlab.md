# GitLab

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [Introducción](#intro)
- [Activación de un runner de Syhunt](#gitlabrunner)
- [Agregar Syhunt a su archivo de CI](#addyml)
- [Panel de seguridad de GitLab](#dashboard)
- [Funciones de escaneo y condiciones de aprobación/fallo](#dast)
- [Configuración avanzada del runner](#advancedsettings)
- [Envío de vulnerabilidades a GitLab Issues](#submitissues)

<a id="intro"></a>

## Introducción

Puede iniciar escaneos de Syhunt desde un pipeline de GitLab CI, incorporando Syhunt Dynamic, Syhunt Code y Syhunt Mobile a su pipeline de entrega continua y a su panel de seguridad, programando escaneos y mucho más. También puede configurar GitLab como gestor de incidencias en Syhunt, de modo que las vulnerabilidades puedan enviarse a la sección Issues de un proyecto.

![](../../images/integrations_glcidashboard2.png)

El siguiente job escanea el código fuente del repositorio, falla si se encuentran vulnerabilidades de riesgo medio o alto, adjunta un informe en PDF a los artefactos del job y agrega los hallazgos al panel de seguridad de GitLab:

```yaml
syhunt_test:
  script:
    - Start-CodeScan -pfcond 'medium' -output 'report.pdf' -outputex 'gl-sast-report.json'
  artifacts:
    reports:
      sast: gl-sast-report.json
    paths:
      - report.pdf
    when: on_failure
  tags:
    - syhunt
```

<a id="gitlabrunner"></a>

## Activación de un runner de Syhunt

El runner de Syhunt es un servicio de CI que recibe solicitudes de escaneo, ejecuta los escaneos y envía los resultados de vuelta a GitLab.

> [!IMPORTANT]
> Por motivos de seguridad y rendimiento, instale el runner en una máquina virtual independiente o en una máquina física dedicada.

1. En su proyecto de GitLab, obtenga un token de registro del runner:
   1. Haga clic en **Settings → CI/CD**.
   2. Expanda **Runners**.
   3. Desplácese hasta **Set up a specific Runner manually**.
   4. Copie el token de registro y guárdelo en un lugar seguro; lo necesitará en breve.
2. Instale [Git for Windows](https://gitforwindows.org/) con la configuración predeterminada.
3. Instale Syhunt Hybrid (`syhunt-hybrid-<version>.exe`) con la configuración predeterminada.
4. Descargue y ejecute el instalador de Syhunt Runner. Cuando se le soliciten los datos de registro del runner, pegue el token de registro, haga clic en **Next** y complete la instalación.

Vuelva a la sección **Runners** de GitLab y actualice la página (F5). `syhuntrunner` debería aparecer ahora en **Runners activated for this project**:

![](../../images/integrations_glrunner.png)

Ahora Syhunt puede invocarse desde su pipeline de CI.

<a id="addyml"></a>

## Agregar Syhunt a su archivo de CI

Si su repositorio aún no tiene un archivo de CI, vaya a **Project overview** y haga clic en **Set up CI/CD**. Esto crea un archivo `.gitlab-ci.yml` en el repositorio.

**Ejemplo de SAST:** escanea el código fuente del repositorio, falla si se encuentran vulnerabilidades de riesgo medio o alto, adjunta un informe en PDF a los artefactos del job y agrega los hallazgos al panel de seguridad:

```yaml
syhunt_test:
  stage: test
  script:
    - Start-CodeScan -pfcond 'medium' -output 'report.pdf' -outputex 'gl-sast-report.json'
  artifacts:
    reports:
      sast: gl-sast-report.json
    paths:
      - report.pdf
    when: on_failure
  tags:
    - syhunt
```

**Ejemplo de DAST:** escanea la aplicación web en funcionamiento después de la implementación, falla si se encuentran vulnerabilidades de riesgo medio o alto, adjunta un informe en PDF a los artefactos del job y agrega los hallazgos al panel de seguridad:

```yaml
production:
  stage: deploy
  script:
    - Start-DynamicScan -target 'www.productionurl.com' -pfcond 'medium' -output 'report.pdf' -outputex 'gl-dast-report.json'
  artifacts:
    reports:
      dast: gl-dast-report.json
    paths:
      - report.pdf
    when: on_failure
  tags:
    - syhunt
  only:
    - tags
```

Para ver más ejemplos, consulte la [guía de PowerShell](powershell.md#examples).

<a id="dashboard"></a>

## Panel de seguridad de GitLab

Syhunt genera un informe de vulnerabilidades compatible con GitLab cuando el nombre del archivo de `-outputex` es:

- **SAST:** `gl-sast-report.json` o `<anyname>.gls.json`
- **DAST:** `gl-dast-report.json` o `<anyname>.gld.json`

Para habilitar la integración, agregue también el archivo a `artifacts.reports.sast` o `artifacts.reports.dast` en su archivo de CI, como en los ejemplos anteriores.

**Cómo muestra GitLab los resultados**

- Actualmente, GitLab solo agrega los pipelines **exitosos** al panel de seguridad y al informe de vulnerabilidades de un proyecto. Para ver allí todos los hallazgos, omita `-pfcond` en el paso de Syhunt. Como alternativa, con una condición de aprobación/fallo `high`, si no se encuentran vulnerabilidades de riesgo alto, todos los hallazgos de nivel medio a informativo aparecen en el panel.
- La pestaña **Security** del pipeline siempre muestra todas las vulnerabilidades, tanto si el pipeline tuvo éxito como si falló. Sin embargo, si el pipeline falló porque se cumplió una condición de aprobación/fallo, GitLab puede mostrar de forma incoherente un recuento de 0 vulnerabilidades aunque las siga listando. Se trata de un [problema conocido de GitLab](https://gitlab.com/gitlab-org/gitlab/-/issues/352157).

> [!TIP]
> Si es el primer escaneo de un código **grande**, escanéelo una vez sin la integración con el panel para comprobar cuántas vulnerabilidades hay. Si hay muchas, corrija el primer lote reportado por Syhunt para mejorar la seguridad de la aplicación, y solo entonces habilite la integración con el panel.

<a id="dast"></a>
<a id="sast"></a>
<a id="passfail"></a>

## Funciones de escaneo y condiciones de aprobación/fallo

Los jobs de CI invocan las funciones de PowerShell de Syhunt. Consulte la guía de PowerShell para ver todos los parámetros:

- [`Start-DynamicScan`](powershell.md#dynamicscan)
- [`Start-CodeScan`](powershell.md#codescan)
- [Condiciones de aprobación/fallo](powershell.md#pfcond)

![](../../images/integrations_glpassfail.png)

<a id="advancedsettings"></a>

## Configuración avanzada del runner

Para que el runner procese varios jobs a la vez, aumente el valor de `concurrent` en `C:\SyhuntRunner\config.toml`. Consulte la documentación de [configuración avanzada](https://docs.gitlab.com/runner/configuration/advanced-configuration.html) de GitLab.

<a id="submitissues"></a>

## Envío de vulnerabilidades a GitLab Issues

Una vez configurado un gestor de incidencias de GitLab, puede enviar una vulnerabilidad a un proyecto con un solo clic.

![](../../images/tracker_gitlab.png)

Consulte [Gestores de Incidencias: GitLab](issue-trackers.md#tracker_gitlab) para saber cómo configurar el gestor, y [Envío de vulnerabilidades a un gestor](issue-trackers.md#tracker_submit) para saber cómo enviar los hallazgos.
