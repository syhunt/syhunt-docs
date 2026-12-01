# Web UI

> **Se aplica a:** Syhunt Hybrid 7.2

**Contenido**

- [Introducción](#intro)
- [Habilitación de la Web UI](#firststeps)
- [Creación de cuentas de usuario adicionales](#addusers)
- [Cambio del idioma predeterminado de la interfaz](#changelang)
- [Política de contraseñas](#passwords)
- [Roles de usuario](#roles)
- [Consejos](#tips)

<a id="intro"></a>

## Introducción

Desde la versión 7.1.6, Syhunt Hybrid incluye una interfaz de usuario web que puede habilitarse en Windows, Linux y macOS. Desde ella puede iniciar escaneos DAST, SAST y MAST; ver los resultados de todos los escaneos, ya se hayan iniciado desde la interfaz, la CLI, la API REST o el programador; generar informes y exportaciones; administrar usuarios, permisos y sesiones activas; ejecutar comandos de consola; y mucho más. La Web UI y los informes están disponibles en ocho idiomas: inglés, alemán, español, francés, italiano, japonés, coreano y portugués.

La Web UI se ejecuta sobre OpenResty (NGINX + Lua). Cifra las contraseñas con bcrypt usando un factor de coste alto, genera los ID de sesión de forma segura y protege el inicio de sesión contra ataques de fuerza bruta.

![](../../images/webui_chrome.png)

<a id="firststeps"></a>

## Habilitación de la Web UI

1. Abra una terminal o un Símbolo del sistema en la carpeta de la CLI de Syhunt (la [ubicación predeterminada depende de su sistema operativo](../integrations/command-line.md#intro)):
   - **Linux:** `cd ${HOME}/syhunt-hybrid/carbon/`
   - **macOS:** `cd "/Applications/Syhunt Hybrid/carbon"`
   - **Windows:** abra el menú Inicio y escriba `command`. Haga clic con el botón derecho en **Símbolo del sistema** y elija **Ejecutar como administrador**,<br>![](../../images/prompt_runasadmin.png)<br>y luego ejecute `cd /d "%ProgramFiles%\Syhunt Hybrid\"`.
2. Configure la cuenta de administrador. Ejecute el siguiente comando, que genera y establece la contraseña del administrador, y guarde la contraseña que muestra; la necesitará para iniciar sesión:
   ```
   scancore -pwdgen:admin
   ```
   ![](../../images/prompt_pwdgen.png)
3. Inicie el servidor:
   - **Linux o macOS:** ejecute `syservicereg` y luego `webui_utils --sslenable`. El servicio de la Web UI queda instalado e iniciado.
   - **Windows:** reinicie Windows (la Web UI se inicia con el sistema) o, para evitar reiniciar, ejecute `scansched -restart` como administrador.<br>![](../../images/prompt_schedrestart.png)
4. Abra la Web UI:
   1. En su navegador, vaya a `https://127.0.0.1:8018/syhunt/`.
   2. Introduzca el usuario `admin` y la contraseña generada.<br>![](../../images/prompt_login.png)
   3. Haga clic en **Sign In**.

### Notas

- En **Windows**, una vez establecida la contraseña del administrador, la Web UI se inicia cada vez que se inicia el servicio Hybrid Scheduler, por lo que sigue funcionando aunque el usuario actual cierre sesión. En Linux, el servicio Syhunt Web UI hace lo mismo.
- En **AlmaLinux**, si el servicio de la Web UI no se inicia, es posible que deba desactivar SELinux de forma permanente. Después de reiniciar, el servicio debería funcionar con normalidad:
  ```bash
  sudo sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config && sudo reboot
  ```

<a id="addusers"></a>

## Creación de cuentas de usuario adicionales

Para crear otra cuenta, ejecute:

```
scancore -pwdgen:someusername
```

<a id="changelang"></a>

## Cambio del idioma predeterminado de la interfaz

Para cambiar el idioma de la Web UI, ejecute el siguiente comando con uno de los [códigos de idioma disponibles](../integrations/command-line.md#replanguages):

```
scancore -langset:CODE
```

<a id="passwords"></a>

## Política de contraseñas

Para reforzar la seguridad y facilitar el cumplimiento normativo, Syhunt 7.1 introdujo una política estricta de contraseñas para la Web UI:

| Requisito | Cuentas de administrador | Otras cuentas |
|---|---|---|
| Longitud mínima | 26 caracteres | 16 caracteres |
| Reutilización de contraseñas | No se pueden reutilizar las últimas 24 contraseñas | No se pueden reutilizar las últimas 10 contraseñas |

Además, cada contraseña debe:

- **no** incluir el nombre de usuario ni ninguna parte del nombre completo del usuario;
- contener al menos una letra mayúscula (A–Z), una letra minúscula (a–z), un dígito (0–9) y un carácter no alfanumérico (como `@`, `#`, `$`, `%`);
- **no** contener tres o más caracteres idénticos consecutivos (como `AAA`), ni tres caracteres consecutivos ascendentes o descendentes (como `123`, `321`, `ABC`, `CBA`).

Estas reglas se comprueban cada vez que se establece una contraseña. Después de una actualización, si una contraseña existente infringe alguna de ellas, se le pedirá que la restablezca en su próximo inicio de sesión.

La forma más sencilla de crear una contraseña que cumpla la política es `scancore -pwdgen:<username>`, que genera de forma segura una contraseña, la establece y la muestra. Para escribir usted mismo una contraseña, utilice `-pwdset` en su lugar.

<a id="roles"></a>

## Roles de usuario

Con la sesión iniciada como administrador, puede asignar a cualquier usuario el rol Operator, Restricted Operator o Viewer:

| Rol | Puede |
|---|---|
| **Administrator** | Iniciar escaneos y ver todos los resultados, editar los permisos y las preferencias de los usuarios y ejecutar comandos de consola. Actualmente solo se permite una cuenta de administrador. |
| **Operator** | Iniciar escaneos y ver los resultados de todos los escaneos. |
| **Restricted Operator** | Iniciar escaneos, pero ver solo los resultados de sus propios escaneos. |
| **Viewer** | Ver los resultados de todos los escaneos, pero no iniciar escaneos. |

### Permisos por rol

| Permiso | Admin | Operator | Restricted Operator | Viewer |
|---|---|---|---|---|
| Alertas administrativas en la pantalla de inicio | ✅ | | | |
| Eliminar escaneos, destinos, usuarios y conectores | ✅ | | | |
| **Control de acceso de usuarios** | | | | |
| Acceder a la pantalla Users | ✅ | | | |
| Crear usuarios | ✅ | | | |
| Cambiar el rol de un usuario | ✅ | | | |
| Acceder a los perfiles de usuario | ✅ | Solo el propio | Solo el propio | Solo el propio |
| Invalidar sesiones de usuario | ✅ | Solo las propias | Solo las propias | Solo las propias |
| Cambiar la contraseña de un usuario | ✅ | Solo la propia | Solo la propia | Solo la propia |
| **Escaneos y destinos** | | | | |
| Iniciar escaneos | ✅ | ✅ | ✅ | |
| Acceder a la pantalla Targets y a las preferencias | ✅ | ✅ | ✅ | ✅ (solo lectura) |
| Acceder a la información de los escaneos (registros, comparación, hallazgos, resumen, mapa, informes, exportaciones, depuración, lista) | ✅ | ✅ | Solo sus propios escaneos | ✅ |
| Acceder a la información de las acciones (incluida la vista previa) | ✅ | ✅ | Solo sus propios escaneos | ✅ |
| **Pantallas administrativas** | | | | |
| Acceder a la lista de escaneos programados | ✅ | ✅ | ✅ | ✅ |
| Acceder a los detalles de cada escaneo programado | ✅ | | | |
| Acceder a la pantalla Connectors | ✅ | | | |
| Acceder a la consola de comandos | ✅ | | | |
| Acceder a las preferencias y listas globales (incluida la exportación) | ✅ | | | |
| Acceder al registro del programador (si está habilitado) | ✅ | ✅ | | |
| **Importación** | | | | |
| Importar especificaciones de API | ✅ | ✅ | | |
| Insertar o actualizar la licencia del producto | ✅ | | | |

<a id="tips"></a>

## Consejos

### Diferencia horaria en el programador

Si la hora de la pantalla Scan Scheduler no coincide con la hora de su sistema, establezca la zona horaria del sistema (reemplace `Europe/Lisbon` por la suya):

- **macOS:** `sudo /usr/sbin/systemsetup -settimezone "Europe/Lisbon"`
- **Linux:** `sudo timedatectl set-timezone Europe/Lisbon`

### Escaneo de repositorios privados

Antes de escanear un repositorio Git privado desde la Web UI, configure las credenciales del repositorio o las claves SSH y pruebe el escaneo con el [comando `scancode`](../integrations/command-line.md#cli_code_begin).

### Limitaciones

Las conexiones directas a repositorios de Azure DevOps (TFS) que no son Git no son compatibles en Linux ni en macOS.
