# Instalación en macOS

> **Se aplica a:** Syhunt Hybrid 7.2 en macOS Sequoia y versiones anteriores

**Contenido**

- [Introducción](#intro)
- [Instalación en macOS (Apple Silicon o Intel)](#installing)
- [Parallels Desktop: Debian ARM64](#debianarm64)
- [Parallels Desktop: Ubuntu o Kali Linux ARM64](#ubuntuarm64)
- [Parallels Desktop: habilitación de Rosetta](#rosetta)
- [Parallels Desktop: instalación de Wine 8.0](#wine8)

<a id="intro"></a>

## Introducción

Syhunt Hybrid 7.2 es compatible con macOS Sequoia y versiones anteriores. La edición para macOS es la edición *Carbon*: se instala sobre Wine y se ejecuta tanto en Macs con Apple Silicon (mediante Rosetta) como en Macs con Intel.

Si prefiere la virtualización, Syhunt Hybrid 7.1.6 también se ejecuta en Linux ARM64 (Ubuntu, Debian o Kali Linux) dentro de [Parallels Desktop](https://www.parallels.com/products/desktop) en macOS. Esto requiere una licencia **Pro** de Parallels; la licencia Standard no es compatible.

<a id="introend"></a>
<a id="installing"></a>

## Instalación en macOS (Apple Silicon o Intel)

1. Lea y acepte el [EULA de Syhunt](https://www.syhunt.com/en/?n=Legal.EULA) antes de ejecutar cualquiera de los comandos siguientes.
2. [Descargue Java](https://java.com/en/download/) para macOS (`jre-<version>-macosx-x64.dmg`) e instálelo, si aún no lo ha hecho.
3. Instale Wine64, si aún no lo ha hecho:
   - [Apple Silicon (M1, M2, M3 o M4)](wine.md#macos)
   - [Intel](wine.md#macos_intel)
4. Instale wget:
   ```bash
   brew install wget
   ```
5. Descargue el instalador de Syhunt (archivo `.jar`), haga Control-clic en su icono y elija **Open**. Lea atentamente el EULA antes de aceptarlo y luego complete el instalador (*Next → Next → Finish*). A continuación, las [herramientas de línea de comandos](../integrations/command-line.md) de Syhunt estarán listas para usar. Para más opciones, consulte [Ejecución del instalador](install-linux.md#finishinstall).
6. [Habilite la Web UI de Syhunt](web-ui.md#firststeps).

> [!NOTE]
> Si, después de actualizar macOS, el escaneo de un repositorio Git falla con **invalid active developer path**, ejecute `xcode-select --install` para reparar el comando `git`.

<a id="debianarm64"></a>

## Parallels Desktop: Debian ARM64

> **Se aplica a:** Debian 12.6 ARM64 en Macs con Apple Silicon con Parallels Desktop

1. Instale Java:
   ```bash
   sudo apt install default-jre
   ```
2. *(Opcional)* Instale Git, si planea escanear repositorios Git:
   ```bash
   sudo apt install git
   ```
3. Habilite e instale Rosetta (consulte [Habilitación de Rosetta](#rosetta)).
4. Instale la compilación AMD64 de Wine64. Debian 12.6 ARM64 instala la versión 8.0 de forma predeterminada:
   ```bash
   sudo apt install wine64:amd64
   ```
5. Ejecute `wine ipconfig` una vez para que Wine se configure.
6. Instale Syhunt: descargue el instalador `.jar` y siga [Ejecución del instalador](install-linux.md#finishinstall).
7. [Habilite la Web UI de Syhunt](web-ui.md#firststeps).

<a id="ubuntuarm64"></a>

## Parallels Desktop: Ubuntu o Kali Linux ARM64

> **Se aplica a:** Ubuntu 24.04 ARM64 o Kali Linux 2024.2 ARM64 en Macs con Apple Silicon con Parallels Desktop

1. Lea y acepte el [EULA de Syhunt](https://www.syhunt.com/en/?n=Legal.EULA).
2. Cree una máquina virtual dedicada a Syhunt.
3. Actualice las listas de paquetes:
   ```bash
   sudo apt-get update
   ```
4. Instale Java con SVE desactivado:
   ```bash
   # Add this once to the shell profile
   echo 'export JAVA_TOOL_OPTIONS="$JAVA_TOOL_OPTIONS -XX:UseSVE=0"' | sudo tee /etc/profile.d/java-nosve.sh
   # Reload the login environment (or open a new terminal)
   source /etc/profile.d/java-nosve.sh
   # Install OpenJDK 17 and confirm the version
   sudo apt install openjdk-17-jre
   java --version
   ```
5. Habilite e instale Rosetta (consulte [Habilitación de Rosetta](#rosetta)). Omita este paso si utiliza la imagen gratuita **Ubuntu with Rosetta** de Parallels.
6. El paquete de Wine predeterminado es la versión 9, que no funciona bien con Rosetta. Primero habilite Wine 8.0 (consulte [Instalación de Wine 8.0](#wine8)) y luego instálelo:
   ```bash
   sudo apt install libwine:amd64=8.0~repack-4 wine64:amd64=8.0~repack-4
   ```
   Si después el comando `wine` no está disponible, ejecute `sudo apt install wine`. Confirme la versión con `wine --version`.
7. Ejecute `wine ipconfig` una vez para que Wine se configure.
8. Instale Syhunt: descargue el instalador `.jar` y siga [Ejecución del instalador](install-linux.md#finishinstall).
9. [Habilite la Web UI de Syhunt](web-ui.md#firststeps).

<a id="rosetta"></a>

## Parallels Desktop: habilitación de Rosetta

> **Se aplica a:** Ubuntu 24.04 ARM64 o Kali Linux 2024.2 ARM64 en Macs con Apple Silicon con Parallels Desktop

1. Cuando la máquina virtual haya terminado de instalarse, apáguela. En la configuración de la máquina virtual, vaya a **Hardware → CPU & Memory**, active **Use Rosetta to run x86_64 binaries** y vuelva a iniciar la máquina virtual.
2. Instale la compatibilidad con Rosetta:
   ```bash
   wget https://kb.parallels.com/Attachments/kcs-193687/rosetta_x86_sources.sh
   chmod +x rosetta_x86_sources.sh
   sudo ./rosetta_x86_sources.sh enable    # prints "AMD64 architecture enabled"
   sudo apt update
   ```

<a id="wine8"></a>

## Parallels Desktop: instalación de Wine 8.0

> **Se aplica a:** Ubuntu 24.04 ARM64 o Kali Linux 2024.2 ARM64 en Macs con Apple Silicon con Parallels Desktop

> [!WARNING]
> Utilice este método solo en entornos de prueba. Instala paquetes de Debian 12 (*Bookworm*) en Ubuntu 24.04 o Kali Linux 2024.2. Actualmente funciona, pero mezclar paquetes de distribuciones distintas no es una solución estable a largo plazo. Estamos trabajando en un método más limpio y actualizaremos esta guía cuando esté disponible.

1. Agregue el repositorio de Debian 12, fijado (pinned) para que solo se use para Wine:
   ```bash
   echo 'deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware' |
     sudo tee /etc/apt/sources.list.d/debian-bookworm.list

   sudo tee /etc/apt/preferences.d/99-wine8 <<'EOF'
   Package: wine* libwine* fonts-wine*
   Pin: release n=bookworm
   Pin-Priority: 990

   Package: *
   Pin: release n=bookworm
   Pin-Priority: 100
   EOF
   ```
2. Agregue la clave de firma del repositorio Bookworm:
   ```bash
   sudo mkdir -p /etc/apt/keyrings &&
   curl -fsSL https://ftp-master.debian.org/keys/archive-key-12.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/debian-bookworm.gpg > /dev/null &&
   echo "deb [signed-by=/etc/apt/keyrings/debian-bookworm.gpg] http://deb.debian.org/debian bookworm main" | sudo tee /etc/apt/sources.list.d/debian-bookworm.list &&
   sudo apt update
   ```
3. Agregue los repositorios de Ubuntu para paquetes AMD64:
   ```bash
   sudo tee /etc/apt/sources.list.d/ubuntu-amd64.list > /dev/null <<EOF
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble-updates main restricted universe multiverse
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble-security main restricted universe multiverse
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble-backports main restricted universe multiverse
   EOF
   ```
4. Actualice APT y confirme que Wine 8.0 está disponible. La salida debe incluir `8.0~repack-4`:
   ```bash
   sudo apt update
   apt-cache madison wine | grep 8.0
   ```
5. Continúe con el [paso 6 de las instrucciones para Ubuntu/Kali](#ubuntuarm64).
