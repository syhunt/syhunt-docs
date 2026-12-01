# Gestores de Incidencias

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [GitHub Issues](#tracker_github)
- [GitLab Issues](#tracker_gitlab)
- [Jira](#tracker_jira)
- [Envío de vulnerabilidades a un gestor](#tracker_submit)
- [Nombres cortos de las preferencias de los gestores](#shortnames)

Una vez configurado un gestor de incidencias en Syhunt, puede enviar vulnerabilidades a un proyecto con un solo clic. Los gestores se crean como *conectores* en la Web UI; también puede administrarlos desde la [línea de comandos](command-line.md#cli_trackers).

<a id="tracker_github"></a>
<a id="tracker_githubbegin"></a>

## GitHub Issues

**1. Cree un token de acceso personal** con el ámbito `repo`, si no tiene uno:

1. Inicie sesión en GitHub.
2. Haga clic en su avatar (esquina superior derecha) y elija **Settings**.
3. En el menú de la izquierda, desplácese hacia abajo y elija **Developer settings**.
4. Elija **Personal access tokens** y luego **Generate new token**.
5. Si lo desea, introduzca una nota para el token.
6. Seleccione el ámbito `repo`.
7. Haga clic en **Generate token**.
8. Guarde el token en un lugar seguro. Una vez que salga de la página o la actualice, no podrá volver a verlo.

**2. Agregue un gestor de GitHub:**

1. Abra **Connectors** en la Web UI.<br>![](../../images/menu_connectors.png)
2. Haga clic en **Add**.<br>![](../../images/connector_add.png)
3. Introduzca un nombre para el gestor (por ejemplo, `MyProjectName`).
4. Establezca el tipo en **GitHub**.
5. Haga clic en **Create** y luego en **Close**.
6. Haga clic en el nuevo gestor de la lista. Se abre su pantalla de preferencias.
7. Introduzca el proyecto de GitHub con el formato `owner/repo`.
8. Introduzca su token de acceso personal y haga clic en **Save**.
9. Vuelva a abrir el gestor y haga clic en **Run Test**.<br>![](../../images/webui_runtest_button.png)

Si todo está configurado correctamente, se crea una incidencia de prueba en `https://github.com/<owner>/<repo>/issues`. De lo contrario, un mensaje de error le sugiere qué corregir.

<a id="tracker_gitlab"></a>
<a id="tracker_gitlabbegin"></a>

## GitLab Issues

> [!TIP]
> Para integrar Syhunt con GitLab CI y con el panel de seguridad de GitLab, consulte [GitLab](gitlab.md).

**1. Cree un token de acceso personal** con el ámbito `api`, si no tiene uno:

1. Inicie sesión en GitLab.
2. Haga clic en su avatar (esquina superior derecha) y elija **Settings**.
3. En el menú User Settings, elija **Access Tokens**.
4. Introduzca un nombre y, si lo desea, una fecha de vencimiento.
5. Seleccione el ámbito `api`.
6. Haga clic en **Create personal access token**.
7. Guarde el token en un lugar seguro. Una vez que salga de la página o la actualice, no podrá volver a verlo.

**2. Agregue un gestor de GitLab:**

1. Abra **Connectors** en la Web UI.<br>![](../../images/menu_connectors.png)
2. Haga clic en **Add**.<br>![](../../images/connector_add.png)
3. Introduzca un nombre para el gestor (por ejemplo, `MyProjectName`).
4. Establezca el tipo en **GitLab**.
5. Haga clic en **Create** y luego en **Close**.
6. Haga clic en el nuevo gestor de la lista. Se abre su pantalla de preferencias.
7. Introduzca el proyecto de GitLab con el formato `owner/repo`.
8. Introduzca la URL del servidor GitLab, por ejemplo `https://gitlab.com/` o la URL de su propio servidor.
9. Introduzca su token de acceso personal y haga clic en **Save**.
10. Vuelva a abrir el gestor y haga clic en **Run Test**.<br>![](../../images/webui_runtest_button.png)

Si todo está configurado correctamente, se crea una incidencia de prueba en `https://<gitlab_server>/<owner>/<repo>/issues`. De lo contrario, un mensaje de error le sugiere qué corregir.

<a id="tracker_gitlabend"></a>
<a id="tracker_jira"></a>

## Jira

1. Abra **Connectors** en la Web UI.<br>![](../../images/menu_connectors.png)
2. Haga clic en **Add**.<br>![](../../images/connector_add.png)
3. Introduzca un nombre para el gestor (por ejemplo, `MyProjectName`).
4. Establezca el tipo en **JIRA**.
5. Haga clic en **Create** y luego en **Close**.
6. Haga clic en el nuevo gestor de la lista. Se abre su pantalla de preferencias.
7. Introduzca un nombre de proyecto de Jira válido.
8. Introduzca la URL del servidor Jira, por ejemplo `http://<IP>:8080/`.
9. Si no desea el tipo de incidencia predeterminado, introduzca un nombre de tipo de incidencia válido.
10. Introduzca sus credenciales de Jira (usuario y contraseña) y haga clic en **Save**.
11. Vuelva a abrir el gestor y haga clic en **Run Test**.<br>![](../../images/webui_runtest_button.png)

Si todo está configurado correctamente, se crea una incidencia de prueba en su proyecto de Jira. De lo contrario, un mensaje de error le sugiere qué corregir.

<a id="tracker_submit"></a>

## Envío de vulnerabilidades a un gestor

1. Abra la pestaña **Vulnerabilities** de un escaneo en curso, o abra **Scans**, haga clic en un escaneo de la lista y vaya a su pestaña **Vulnerabilities**.
2. Seleccione una o varias vulnerabilidades, haga clic en **Send To** y elija el gestor.

   ![](../../images/trackers_sendto.png)

Syhunt también puede enviar automáticamente a un gestor un resumen de las vulnerabilidades encontradas:

- desde un **escaneo programado**, si se configura en su pantalla de programación;
- desde la **CLI**, con el parámetro `-tk` de `scanurl` o `scancode` (consulte [Línea de Comandos](command-line.md#cli_trackers_send));
- desde **PowerShell** o un **workflow de CI**, con el parámetro `-tracker`:

```powershell
# PowerShell, existing tracker
Start-CodeScan -pfcond "medium" -tracker "YOURTRACKERNAME"

# PowerShell, tracker defined on the fly
Start-CodeScan -pfcond "medium" -tracker "?app=github###project=user/project###token=YOURTOKEN"

# GitHub Actions workflow, tracker defined on the fly
Start-CodeScan -pfcond "medium" -tracker "?app=github###project=${{ github.repository }}###token=${{ secrets.GITHUB_TOKEN }}"
```

<a id="shortnames"></a>

## Nombres cortos de las preferencias de los gestores

Cuando pase [preferencias de gestores](../reference/preferences.md#prefs_tracker) mediante `-tk` o `-tracker`, utilice los nombres cortos siguientes. Las opciones que no tienen nombre corto no pueden establecerse mediante estos parámetros.

| Nombre corto | ID de la preferencia | Tipo |
|---|---|---|
| `app` | `tracker.defaultapp` | string |
| `project` | `tracker.project.name` | string |
| `token` | `tracker.auth.token.encrypted` | string |
| `from` | `tracker.message.from` | string |
| `to` | `tracker.message.tolist` | string |
| `subject` | `tracker.message.subject` | string |
| `notifyonfailonly` | `tracker.notifyonfailonly` | boolean |
| `apiurl` | `tracker.api.url` | string |

**Específicas de DefectDojo:**

| Nombre corto | ID de la preferencia | Tipo |
|---|---|---|
| `producttypename` | `tracker.scan.producttypename` | string |
| `testtitle` | `tracker.scan.testtitle` | string |
| `engagementname` | `tracker.scan.engagementname` | string |
| `productname` | `tracker.scan.productname` | string |
| `minseverity` | `tracker.scan.minseverity` | string |
| `pushtojira` | `tracker.scan.pushtojira` | boolean |
| `verified` | `tracker.scan.verified` | boolean |
| `closeoldfindings` | `tracker.scan.closeoldfindings` | boolean |
| `skipduplicates` | `tracker.scan.skipduplicates` | boolean |
| `active` | `tracker.scan.active` | boolean |
| `autocreatecontext` | `tracker.scan.autocreatecontext` | boolean |
