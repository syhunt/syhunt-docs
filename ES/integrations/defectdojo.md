# DefectDojo

> **Se aplica a:** Syhunt Hybrid 7.2

![](../../images/defectdojo_screenshot.png)

[DefectDojo](https://www.defectdojo.org/) automatiza la gestión de vulnerabilidades de seguridad de aplicaciones. Agiliza las pruebas de seguridad con funciones como la importación de hallazgos de terceros, la fusión y eliminación de duplicados, la integración con Jira, las plantillas, la generación de informes y las métricas de seguridad.

Desde la versión 6.9.17, Syhunt puede conectarse a la API de un servidor DefectDojo y enviar automáticamente los resultados de SAST o DAST. Como alternativa, Syhunt puede generar un informe compatible que usted importa manualmente en DefectDojo.

## Envío automático de resultados

**1. Cree un conector de DefectDojo**

1. Haga clic en **Connectors** en el menú superior de la Web UI.<br>![](../../images/menu_connectors.png)
2. Haga clic en **Add**. Se abre la pantalla **New Connector**.
3. Introduzca un nombre para el conector (por ejemplo, `MyDefectDojo`).
4. Establezca **Type** en **DefectDojo**.
5. Haga clic en **Create** y, después del mensaje de éxito, en **Close**.

**2. Configúrelo**

1. Haga clic en el conector de la lista. Se abre su pantalla de preferencias.
2. Introduzca la URL del servidor DefectDojo, por ejemplo `https://<IP>/`.
3. Introduzca su token de API.
4. Haga clic en **Save**.

**3. Pruébelo**

Haga clic en el conector de la lista y elija **Run Test**. Si todo está configurado correctamente, aparece un escaneo de prueba en `https://<server>/engagement/active`. De lo contrario, un mensaje de error le sugiere qué corregir.

**4. Asócielo a sus escaneos**

- **CLI:** pase `-tk:<connectorname>`.
- **Escaneos programados:** en las preferencias del escaneo programado, en la pestaña **Notifications**, seleccione el conector en **Issue Tracker #1** o **#2**.

### Creación del conector desde la CLI

```lua
-- Add a DefectDojo tracker
scancore -tracker:add
-- Enter the type (DefectDojo) and a name for the tracker, then press Enter.

-- Configure it
scancore -tracker:set to:mytrackername -key:api.url -v:"https://serverurl/"
scancore -tracker:set to:mytrackername -key:auth.token.encrypted -vsecret

-- Test it
scancore -tracker:send -tid:TEST -to:mytrackername

-- Optional settings
scancore -tracker:set to:mytrackername -key:scan.minseverity -v:Info
scancore -tracker:set to:mytrackername -key:scan.testtitle -v:"Syhunt Scan"
scancore -tracker:set to:mytrackername -key:scan.engagementname -v:"Syhunt Hybrid Scan"
scancore -tracker:set to:mytrackername -key:scan.producttypename -v:"Research and Development"
scancore -tracker:set to:mytrackername -key:scan.productname -v:Syhunt
scancore -tracker:set to:mytrackername -key:scan.autocreatecontext -v:true
scancore -tracker:set to:mytrackername -key:scan.active -v:true
scancore -tracker:set to:mytrackername -key:scan.verified -v:true
scancore -tracker:set to:mytrackername -key:scan.closeoldfindings -v:false
scancore -tracker:set to:mytrackername -key:scan.skipduplicates -v:false
scancore -tracker:set to:mytrackername -key:scan.pushtojira -v:false
```

Luego pase el gestor a PowerShell o a la CLI:

```powershell
# PowerShell: existing tracker with its saved settings
Start-CodeScan -pfcond "medium" -tracker "mytrackername"

# PowerShell: existing tracker, overriding settings for this run only
Start-CodeScan -pfcond "medium" -tracker "mytrackername?productname=Syhunt###autocreatecontext=true"

# PowerShell: tracker defined on the fly
Start-CodeScan -pfcond "medium" -tracker "?app=defectdojo###apiurl=https://serverurl/###token=YOURTOKEN###productname=Syhunt###testtitle=Syhunt Scan###autocreatecontext=true"
```

Desde la CLI, utilice `-tk` en lugar de `-tracker`:

```
scancode <target> -pfcond:medium -tk:"mydefectdojotrackername?productname=Syhunt###autocreatecontext=true"
```

> [!NOTE]
> En `-tk` y `-tracker`, las preferencias deben usar sus [nombres cortos](issue-trackers.md#shortnames).

## Generación de un informe compatible

Para importar los resultados manualmente, haga que Syhunt genere un informe compatible con DefectDojo asignando al nombre del archivo de exportación la doble extensión `.sast.json` o `.dast.json`. Al importar el archivo en DefectDojo, elija el formato **GitLab SAST** o **GitLab DAST**.

| Escaneo | Ejemplo |
|---|---|
| SAST | `scancode <target> -xout:anyfilename.sast.json` |
| DAST | `scanurl <target> -xout:anyfilename.dast.json` |

- **GitHub, GitLab y PowerShell:** pase el nombre del archivo en el parámetro `outputex` de la función de escaneo.
- **Jenkins:** pase el nombre del archivo en el parámetro `outFilename` de la función de escaneo.

> [!NOTE]
> Actualmente, DefectDojo solo documenta la compatibilidad con GitLab SAST. La importación de DAST puede tener [algunas limitaciones](https://github.com/DefectDojo/django-DefectDojo/issues/5863).
