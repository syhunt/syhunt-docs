# Instalación en Linux

> **Se aplica a:** Syhunt Hybrid 7.2

Syhunt Hybrid se ejecuta en Ubuntu (Server o Desktop) y en la mayoría de las distribuciones Linux de 64 bits casi sin esfuerzo de configuración, y prácticamente listo para usar en Kali Linux. La edición para Linux (*Carbon*) es una instalación basada en Wine. Para comparar sus funciones con las de la edición para Windows, consulte la [Visión General de la Instalación](install-windows.md#versions).

<a id="dists_begin"></a>

## Visión general

La instalación de Syhunt en Linux siempre sigue el mismo patrón:

1. Lea y acepte el [EULA de Syhunt](https://www.syhunt.com/en/?n=Legal.EULA) antes de ejecutar cualquiera de los comandos siguientes.
2. Instale **Java** (necesario para el programa de instalación), si aún no está instalado.
3. *(Opcional)* Instale **Git** si planea escanear repositorios Git.
4. Instale **Wine64** siguiendo la [guía de Wine](wine.md) para su distribución.
5. [Ejecute el instalador de Syhunt](#finishinstall).

Las secciones siguientes indican los comandos exactos para cada distribución.

<a id="dists_end"></a>

**Distribuciones:** [Kali](#kali) · [Parrot OS](#parrot) · [Ubuntu](#ubuntu) · [Debian](#debian) · [Fedora](#fedora) · [CentOS / RHEL](#centos) · [AlmaLinux](#almalinux) · [Rocky Linux](#rockylinux) · [Oracle Linux](#oraclelinux) · [Amazon Linux 2](#amazonlinux2) · [Amazon Linux 2023](#amazonlinux2023) · [Arch / Manjaro](#archlinux) · [Linux Mint](#mint) · [MX Linux](#mxlinux) · [openSUSE](#opensuse) · [elementary OS](#elementaryos) · [Deepin](#deepin) · [Solus](#solus)

<a id="kali"></a>

## Kali Linux

> **Se aplica a:** Kali Linux 2024.3 o posterior

Kali ya incluye la mayoría de las dependencias de Syhunt, por lo que solo necesita Wine64 y el propio Syhunt.

1. Instale Wine64 siguiendo la [guía de Wine para Debian/Kali](wine.md#debian).
2. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="parrot"></a>

## Parrot OS

> **Se aplica a:** Parrot OS 6.1 o posterior

Al igual que Kali, Parrot OS ya incluye la mayoría de las dependencias de Syhunt.

1. Instale Wine64 siguiendo la [guía de Wine para Debian](wine.md#debian).
2. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="ubuntu"></a>

## Ubuntu

> **Se aplica a:** Ubuntu Desktop/Server 18.10 a 24.04 y posteriores; KDE neon 2020.03 o posterior

1. Instale Java:
   ```bash
   sudo apt install openjdk-17-jre
   ```
2. *(Opcional)* Instale Git:
   ```bash
   sudo apt install git
   ```
3. Instale Wine64 siguiendo la [guía de Wine para Ubuntu](wine.md#ubuntu).
4. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="debian"></a>

## Debian

> **Se aplica a:** Debian 9, 10 o 12 (con interfaz gráfica o mínima)

1. Instale Wine64 siguiendo la [guía de Wine para Debian](wine.md#debian).
2. Instale Java (en Debian 9 probablemente ya esté instalado):
   ```bash
   sudo apt install default-jre
   ```
3. *(Opcional)* Instale Git:
   ```bash
   sudo apt install git
   ```
4. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="fedora"></a>

## Fedora

> **Se aplica a:** Fedora 32, 39, 40 y 41

1. Aplique todas las actualizaciones pendientes y reinicie.
2. Instale Java:
   ```bash
   sudo yum install java
   ```
3. *(Opcional)* Instale Git:
   ```bash
   sudo yum install git
   ```
4. Instale Wine64 siguiendo la [guía de Wine para Fedora](wine.md#fedora).
5. [Ejecute el instalador de Syhunt](#finishinstall).

> [!TIP]
> Si OpenJDK 17 está instalado y el instalador falla con un error como
> `Exception in thread "main" java.lang.UnsatisfiedLinkError: Can't load library: /usr/lib/jvm/java-17-openjdk-…/lib/libawt_xawt.so`,
> instale los paquetes de OpenJDK que faltan y vuelva a ejecutar el instalador:
> ```bash
> sudo dnf install java-17-openjdk java-17-openjdk-devel java-17-openjdk-headless
> ```

<a id="centos"></a>
<a id="redhat"></a>

## CentOS y Red Hat Enterprise Linux

> **Se aplica a:** CentOS 7 u 8 (Everything o Minimal); Red Hat Enterprise Linux

1. Instale Wine64 siguiendo la [guía de Wine para CentOS](wine.md#centos).
2. Instale Java:
   ```bash
   sudo yum -y update
   sudo yum install java    # or: sudo yum install java-1.8.0-openjdk
   ```
3. *(Opcional; necesario en Minimal para escaneos de Git)* Instale Git:
   ```bash
   sudo yum install git
   ```
4. *(Instalaciones Minimal)* Instale wget:
   ```bash
   sudo yum install wget
   ```
5. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="almalinux"></a>
<a id="rockylinux"></a>
<a id="oraclelinux"></a>

## AlmaLinux, Rocky Linux y Oracle Linux

> **Se aplica a:** AlmaLinux 9, Rocky Linux 9, Oracle Linux 9

1. Instale Wine64 siguiendo la guía de Wine para su distribución: [AlmaLinux](wine.md#almalinux), [Rocky Linux](wine.md#rockylinux) u [Oracle Linux](wine.md#oraclelinux).
2. Instale Java:
   ```bash
   sudo yum -y update
   sudo yum install java    # or: sudo yum install java-1.8.0-openjdk
   ```
3. *(Opcional)* Instale Git:
   ```bash
   sudo yum install git
   ```
4. *(AlmaLinux y Rocky Linux)* Instale wget:
   ```bash
   sudo yum install wget
   ```
5. Permita que los procesos no confinados ejecuten archivos que necesitan el permiso `execmod` de SELinux. Esto resuelve un conflicto con Wine; debilita ligeramente SELinux, pero no lo desactiva.
   ```bash
   sudo setsebool -P selinuxuser_execmod on
   ```
6. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="amazonlinux2"></a>

## Amazon Linux 2

1. Instale Wine64 siguiendo la [guía de Wine para Amazon Linux 2](wine.md#amazonlinux2).
2. Instale Java:
   ```bash
   sudo yum -y update
   sudo yum install java
   ```
3. *(Opcional)* Instale Git:
   ```bash
   sudo yum install git
   ```
4. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="amazonlinux2023"></a>

## Amazon Linux 2023

1. Instale Wine64 siguiendo la [guía de Wine para Amazon Linux 2023](wine.md#amazonlinux2023).
2. Instale Java:
   ```bash
   sudo yum -y update
   sudo yum install java
   ```
3. *(Opcional)* Instale Git:
   ```bash
   sudo yum install git
   ```
4. Permita el permiso `execmod` de SELinux, como se explica en la [sección de AlmaLinux](#almalinux):
   ```bash
   sudo setsebool -P selinuxuser_execmod on
   ```
5. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="archlinux"></a>
<a id="manjaro"></a>

## Arch Linux y Manjaro

> **Se aplica a:** Arch Linux 2019 o posterior, Manjaro 19

1. Actualice la base de datos de pacman:
   ```bash
   sudo pacman -Syy
   ```
2. Instale Java 8:
   ```bash
   sudo pacman -S jre8-openjdk
   ```
3. *(Opcional)* Instale Git:
   ```bash
   sudo pacman -S git
   ```
4. Instale Wine64:
   - **Arch Linux:** siga la [guía de Wine para Arch Linux](wine.md#archlinux).
   - **Manjaro:** ejecute `sudo pacman -S wine` y luego `wine64 ipconfig`. Wine se inicia y se configura; pulse **I** si se le pide instalar componentes que faltan.
5. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="mint"></a>

## Linux Mint

> **Se aplica a:** Linux Mint 18, 19 y 20

1. Java viene preinstalado en Linux Mint.
2. *(Opcional)* Instale Git:
   ```bash
   sudo apt install git
   ```
3. Instale Wine64 siguiendo la [guía de Wine para Linux Mint](wine.md#mint).
4. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="mxlinux"></a>

## MX Linux

> **Se aplica a:** MX Linux 19.1 o posterior

1. Java y Git vienen preinstalados en MX Linux 19.
2. Instale Wine64 y ejecútelo una vez para que se configure:
   ```bash
   sudo apt install wine
   wine64 ipconfig
   ```
3. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="opensuse"></a>

## openSUSE

> **Se aplica a:** openSUSE Leap 15, Leap 42 o posterior, Tumbleweed

1. *(Opcional)* Instale Git:
   ```bash
   zypper in git        # or, if not found: zypper in git-core
   ```
2. Instale Wine64 siguiendo la [guía de Wine para openSUSE](wine.md#opensuse).
3. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="elementaryos"></a>

## elementary OS

> **Se aplica a:** elementary OS 5.0 y 5.1

- **elementary OS 5.1:** siga los [pasos para Ubuntu](#ubuntu). Es posible que se le pida reiniciar después de instalar Wine64.
- **elementary OS 5.0:** lea primero [esta advertencia](wine.md#elementaryos). Si aun así desea continuar, lo hace bajo su propia responsabilidad.

<a id="deepin"></a>

## Deepin

> **Se aplica a:** Deepin 15.9

1. Instale Java:
   ```bash
   sudo apt install default-jre
   ```
2. *(Opcional)* Instale Git:
   ```bash
   sudo apt install git
   ```
3. Instale Wine64 y ejecútelo una vez para que se configure:
   ```bash
   sudo apt install wine
   wine64 ipconfig
   ```
4. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="solus"></a>

## Solus

> **Se aplica a:** Solus 4.1

1. Instale Java (el comando `java` estará en `/usr/lib64/openjdk-8/bin/java` o en `/usr/lib64/openjdk-11/bin/java`):
   ```bash
   sudo eopkg install openjdk-8    # or: sudo eopkg install openjdk-11
   ```
2. *(Opcional)* Instale Git:
   ```bash
   sudo eopkg install git
   ```
3. Instale Wine64 siguiendo la [guía de Wine para Solus](wine.md#solus).
4. [Ejecute el instalador de Syhunt](#finishinstall).

<a id="finishinstall"></a>

## Ejecución del instalador (Linux y macOS)

1. Descargue el instalador de Syhunt Hybrid con un navegador, `wget` o `curl`.
2. Ejecute el instalador:

   | Edición | Comando |
   |---|---|
   | Hybrid | `java -jar syhunt-hybrid-<version>.jar` |
   | Hybrid en un servidor sin interfaz gráfica | `java -jar syhunt-hybrid-<version>.jar -console` |
   | Community | `java -jar <filename>` |

   En Linux, si `binfmt-support` está instalado (`sudo apt install binfmt-support`), puede en su lugar hacer ejecutable el archivo (`chmod a+rx <file>.jar`) y ejecutarlo directamente, por ejemplo `./syhunt-hybrid-<version>.jar` (agregue `-console` en un servidor sin interfaz gráfica).
3. Lea atentamente el EULA antes de aceptarlo y luego complete el instalador (*Next → Next → Finish*). De forma predeterminada, Syhunt se instala en:
   - Linux: `/home/<user>/syhunt-hybrid` o `/home/<user>/syhunt-community`
   - macOS: `/Applications/Syhunt Hybrid/` o `/Applications/Syhunt Community/`
4. [Habilite la Web UI de Syhunt](web-ui.md#firststeps).

<a id="finishconsole"></a>

### Modo consola

Si el instalador se ejecuta en modo consola:

1. Lea el EULA e introduzca **1** para aceptarlo (o **2** para rechazarlo; Syhunt no puede instalarse sin aceptarlo).
2. Pulse **Enter** para usar la ruta de instalación predeterminada.
3. Introduzca **1** para continuar.
4. Introduzca **Y** para instalar Syhunt Core.
5. Introduzca **1** para continuar. El mensaje **Console installation done** confirma la instalación.

**¿Y ahora qué?** Lea el [Inicio Rápido](../getting-started/quick-start.md) y las [guías de integración](../README.md#integraciones).
