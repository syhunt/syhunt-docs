# Azure DevOps

> **Se aplica a:** Syhunt Hybrid 7.2

Desde la versión 6.9.6, Syhunt Community y Syhunt Hybrid pueden conectarse a Azure DevOps Services, Azure DevOps Server y Team Foundation Server (TFS) y escanear el código fuente de los proyectos en busca de vulnerabilidades y debilidades de seguridad de aplicaciones.

Esta función está disponible desde la interfaz de usuario y la CLI en Windows, y funciona con proyectos locales y alojados en la nube, tanto TFVC como Git. De forma predeterminada, Syhunt es compatible con Azure DevOps Services, Azure DevOps Server 2020 y 2019, y TFS 2018 hasta 2015. Como se explica más abajo, también puede configurarse para conectarse a versiones anteriores de TFS (2013, 2012 y 2010).

<a id="tfstoolssuite"></a>

Para automatizar pipelines, consulte también la [integración con PowerShell](powershell.md).

> [!NOTE]
> La compatibilidad con TFS de Syhunt Community y Hybrid se basa en la herramienta de exportación desarrollada por el MVP de Microsoft Neno Loje, [disponible gratuitamente en su sitio web](https://blogs.msmvps.com/vstsblog/). Se incluye con Syhunt con el permiso del desarrollador.

<a id="languages"></a>

## Versiones compatibles

| Versión | Implementación |
|---|---|
| Azure DevOps Services 2021 | Nube |
| Azure DevOps Server 2020 / 2019 | Local |
| Team Foundation Server 2018 / 2015 | Local |
| Team Foundation Server 2013 / 2012 / 2010 | Local\* |

\* Escanear proyectos en TFS 2010–2013 requiere Microsoft Visual Studio o Microsoft Team Explorer en la misma máquina que Syhunt.

Para escanear repositorios Git (no solo TFVC), instale [Git for Windows](https://gitforwindows.org/) en la misma máquina.

## Formatos de URL de proyecto

| Repositorio | Ejemplo de destino |
|---|---|
| Azure DevOps Services, TFVC | `https://dev.azure.com/user/projectname` |
| Azure DevOps Services, Git | `https://dev.azure.com/user/projectname/_git/projectname` |
| Azure DevOps Server | `https://myserver/tfs/projectname` |
| Azure DevOps Services / Server / TFS, por colección | `collection:https://dev.azure.com/user$/projectname` |

Con la forma `collection:`, Syhunt se conecta a la colección de proyectos en `https://dev.azure.com/user` y escanea la ruta del servidor `$/projectname`.

## Escaneo desde la interfaz de usuario

En la Web UI de Syhunt Hybrid (o en la interfaz gráfica de Community), haga clic en **New Scan**, seleccione **Project URL** e introduzca la URL del proyecto, como se describe en [Escaneo de Código Fuente](../scanning/code-scanning.md#code_begin). Esto funciona con proyectos de Azure DevOps y TFS/TFVC, así como con repositorios Git alojados en Azure DevOps. También puede programar escaneos de código de URL de proyectos con el [programador de escaneos](../scanning/scheduling.md).

![](../../images/codescan_projecturl_azure.png)

Syhunt le pide sus credenciales de Azure DevOps antes de conectarse, a menos que ya se haya autenticado.

Para conectarse a un servidor TFS más antiguo (de 2010 a 2013), elija su versión en la pestaña **Advanced**. Como se indicó antes, esto requiere Visual Studio o Team Explorer en la misma máquina.

## Escaneo desde la línea de comandos

```bat
scancode https://dev.azure.com/user/projectname
scancode https://myserver/tfs/projectname
scancode collection:https://dev.azure.com/user$/projectname
```

Syhunt le pide sus credenciales de Azure DevOps antes de conectarse, a menos que ya se haya autenticado.

Para servidores TFS más antiguos, especifique la versión con `-tfsv`:

```bat
scancode https://myserver/tfs/projectname -tfsv:2013
scancode https://myserver/tfs/projectname -tfsv:2012
scancode https://myserver/tfs/projectname -tfsv:2010
```

Consulte la [guía de la CLI](command-line.md#cli_code_windows) para ver más ejemplos.

## Integración con pipelines

Puede automatizar los escaneos de Azure DevOps con:

- **PowerShell**: consulte la [guía de PowerShell](powershell.md).
- **La CLI**: como se muestra arriba y en la [guía de la CLI](command-line.md#cli_code_windows).
