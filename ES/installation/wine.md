# Instalación de Wine

Syhunt Hybrid para Linux y macOS (la edición *Carbon*) se ejecuta sobre Wine64. Esta página explica cómo instalar Wine64 en cada sistema compatible. Una vez instalado Wine, vuelva a la guía de [Linux](install-linux.md) o de [macOS](install-macos.md) para instalar Syhunt.

> [!IMPORTANT]
> Lea y acepte el [EULA de Syhunt](https://www.syhunt.com/en/?n=Legal.EULA) antes de ejecutar cualquiera de los comandos siguientes.

**Sistemas:** [macOS (Apple Silicon)](#macos) · [macOS (Intel)](#macos_intel) · [Ubuntu](#ubuntu) · [Debian / Kali](#debian) · [Fedora](#fedora) · [CentOS](#centos) · [AlmaLinux](#almalinux) · [Rocky Linux](#rockylinux) · [Oracle Linux](#oraclelinux) · [Amazon Linux 2](#amazonlinux2) · [Amazon Linux 2023](#amazonlinux2023) · [Arch Linux](#archlinux) · [Linux Mint](#mint) · [openSUSE](#opensuse) · [elementary OS](#elementaryos) · [Solus](#solus)

> [!TIP]
> En todos los sistemas, el último paso es ejecutar `wine64 ipconfig` una vez. Wine se inicia por primera vez y se configura; si le pide instalar componentes que faltan (como Wine Mono o Wine Gecko), pulse **I** para instalarlos. Al terminar, verá un mensaje como `wine: configuration in '/home/<user>/.wine' has been updated`.

<a id="macos"></a>

## macOS (Apple Silicon)

> **Se aplica a:** macOS Sequoia en Apple Silicon (M1, M2, M3, M4)

1. Instale [Homebrew](https://brew.sh), si aún no lo ha hecho. Abra **Terminal** (en `/Applications/Utilities/`) y ejecute:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
   ```
   Introduzca su contraseña de administrador cuando se le solicite. Al final, Homebrew muestra instrucciones para configurar `~/.zprofile`; sígalas.
2. Instale XQuartz (es posible que deba volver a introducir su contraseña de administrador):
   ```bash
   brew install --cask xquartz
   ```
3. Instale Rosetta:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
   ```
4. Instale Wine:
   ```bash
   brew install --cask --no-quarantine wine-stable
   ```
   Si su versión de Homebrew no admite `--no-quarantine`, ejecute en su lugar:
   ```bash
   brew install --cask wine-stable
   xattr -dr com.apple.quarantine /Applications/Wine\ Stable.app
   ```
5. Después del mensaje `wine-stable was successfully installed!`, ejecute `wine64 ipconfig`.

<a id="macos_intel"></a>

## macOS (Intel)

> **Se aplica a:** macOS Big Sur y Monterey en Intel

1. Instale [Homebrew](https://brew.sh), si aún no lo ha hecho. Abra **Terminal** y ejecute:
   - macOS Catalina y posteriores:
     ```bash
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
     ```
   - macOS High Sierra, Sierra, El Capitan y anteriores:
     ```bash
     /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
     ```

   Introduzca su contraseña de administrador cuando se le solicite y siga las instrucciones de Homebrew para configurar `~/.zprofile`.
2. Instale XQuartz:
   ```bash
   brew install --cask xquartz
   ```
3. Instale Wine (consulte la sección de Apple Silicon para ver la alternativa si no se admite `--no-quarantine`):
   ```bash
   brew install --cask --no-quarantine wine-stable
   ```
4. Ejecute `wine64 ipconfig`.

<a id="ubuntu"></a>

## Ubuntu

> **Se aplica a:** Ubuntu 18.10 a 24.04 y posteriores

```bash
sudo apt install wine-stable
wine ipconfig
```

Syhunt es de 64 bits y no necesita Wine de 32 bits. Si aun así lo desea:

```bash
sudo dpkg --add-architecture i386 && sudo apt-get update
sudo apt-get install wine32
```

<a id="debian"></a>

## Debian y Kali Linux

> **Se aplica a:** Debian 9, 10 o 12 (con interfaz gráfica o mínima); Kali Linux 2024.3

```bash
sudo apt-get update
sudo apt install wine
wine64 ipconfig
```

<a id="fedora"></a>

## Fedora

> **Se aplica a:** Fedora 32, 39 y 40

1. Busque actualizaciones:
   ```bash
   sudo dnf check-update
   ```
2. Ejecute `wine64`. Cuando se le pregunte si desea instalar `wine-core`, escriba **yes** y luego **Y** para confirmar los cambios.

   Si falla la descarga de los paquetes de Wine, aplique todas las actualizaciones, reinicie y vuelva a intentarlo:
   ```bash
   sudo dnf update
   sudo reboot
   sudo dnf install wine
   ```
3. Ejecute `wine64 ipconfig` y pulse **I** para instalar Wine Mono y Wine Gecko cuando se le solicite. Es posible que Wine muestre errores de depuración en segundo plano; puede ignorarlos con seguridad.

<a id="centos"></a>

## CentOS

> **Se aplica a:** CentOS 7.7, 7.8, 8.0 y 8.2 (Everything o Minimal)

1. Actualice el sistema:
   ```bash
   sudo yum -y update
   ```
   Si esto falla con **No URLs in mirrorlist** (CentOS 8 ha llegado al final de su vida útil), apunte los repositorios al CentOS vault. DNF volverá a funcionar, pero no recibirá más actualizaciones ([detalles](https://stackoverflow.com/questions/70926799/centos-through-a-vm-no-urls-in-mirrorlist)):
   ```bash
   sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-Linux-*
   sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-Linux-*
   sudo yum -y update
   ```
2. Instale EPEL y Wine:
   ```bash
   sudo yum install epel-release
   sudo yum install wine
   ```
   Si Wine64 no puede instalarse porque falta SDL2, instale primero SDL2 y luego vuelva a ejecutar `sudo yum install wine`:
   - Habilite el repositorio que proporciona SDL2:
     ```bash
     sudo dnf config-manager --set-enabled PowerTools
     ```
   - CentOS 8.2.3 y posteriores:
     ```bash
     sudo dnf --enablerepo=PowerTools install SDL2
     ```
   - CentOS 8.4 y posteriores:
     ```bash
     sudo dnf -y update
     sudo dnf groupinstall 'Development Tools' -y
     sudo dnf config-manager --set-enabled powertools
     sudo dnf -y install SDL2-devel
     ```
3. Ejecute `wine64 ipconfig`.

<a id="almalinux"></a>
<a id="rockylinux"></a>

## AlmaLinux y Rocky Linux

> **Se aplica a:** AlmaLinux 9, Rocky Linux 9

```bash
sudo yum -y update
sudo dnf install yum-utils
sudo yum install epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf install mingw64-zlib
sudo yum install wine
wine64 ipconfig
```

<a id="oraclelinux"></a>

## Oracle Linux

> **Se aplica a:** Oracle Linux 9

```bash
sudo yum -y update
sudo yum install epel-release
sudo yum install SDL2-devel
sudo yum install wine
```

Si Wine64 no puede instalarse porque ningún paquete proporciona `mingw64-zlib` y `mesa-libOSMesa`, habilite el repositorio CodeReady Builder, instale `mingw64-zlib` y luego vuelva a instalar Wine:

```bash
sudo dnf config-manager --set-enabled ol9_codeready_builder
sudo dnf install mingw64-zlib
sudo yum install wine
```

Por último, ejecute `wine64 ipconfig`.

<a id="amazonlinux2"></a>

## Amazon Linux 2

```bash
sudo yum update -y
sudo yum groupinstall "Development Tools" -y
sudo amazon-linux-extras install epel -y
```

Instale dos dependencias clave de Wine a partir de paquetes compatibles de Oracle Linux y luego el propio Wine:

```bash
sudo yum install -y https://yum.oracle.com/repo/OracleLinux/OL8/appstream/x86_64/getPackage/spirv-tools-libs-2023.1-2.el8.x86_64.rpm
sudo yum install -y https://yum.oracle.com/repo/OracleLinux/OL7/9/base/x86_64/getPackage/isdn4k-utils-3.2-99.el7.x86_64.rpm
sudo yum install -y wine
wine64 ipconfig
```

<a id="amazonlinux2023"></a>

## Amazon Linux 2023

1. Agregue los repositorios que necesita Wine con el script auxiliar de Syhunt:
   ```bash
   sudo yum groupinstall "Development Tools" -y
   wget https://syhunt.fra1.cdn.digitaloceanspaces.com/tools/linux/al2023-createrepos.sh
   chmod +x al2023-createrepos.sh
   ./al2023-createrepos.sh
   ```
2. Instale Wine y ejecútelo una vez:
   ```bash
   sudo yum update -y
   sudo yum install wine -y
   wine64 ipconfig
   ```
3. Para evitar conflictos, elimine los repositorios de Oracle Linux 9 agregados por el script, que ya no son necesarios:
   ```bash
   sudo rm /etc/yum.repos.d/epel.repo
   sudo rm /etc/yum.repos.d/appstream.repo
   sudo rm /etc/yum.repos.d/crb.repo
   ```

<a id="archlinux"></a>

## Arch Linux

> **Se aplica a:** Arch Linux 2019

1. Habilite la compatibilidad con multilib en pacman: edite `/etc/pacman.conf` (por ejemplo, `sudo vi /etc/pacman.conf`), quite el comentario de estas líneas y guarde el archivo:
   ```ini
   [multilib]
   Include = /etc/pacman.d/mirrorlist
   ```
2. *(Opcional)* Actualice sus claves de pacman:
   ```bash
   sudo pacman-key --init
   sudo pacman-key --populate archlinux
   sudo pacman-key --keyserver keyserver.ubuntu.com --refresh-keys
   sudo pacman -S archlinux-keyring
   ```
3. Actualice la base de datos de paquetes e instale Wine:
   ```bash
   sudo pacman -Syy
   sudo pacman -S wine
   ```
4. Ejecute `wine64 ipconfig` y pulse **I** para instalar Wine Mono y Wine Gecko cuando se le solicite.

<a id="mint"></a>

## Linux Mint

> **Se aplica a:** Linux Mint 18, 19 y 20

### Linux Mint 20

```bash
sudo apt-get update
sudo apt install wine-stable
wine64 ipconfig
```

### Linux Mint 18 y 19

1. Habilite la arquitectura de 32 bits (necesaria para los paquetes, aunque Syhunt en sí es de 64 bits) e instale Wine:
   ```bash
   sudo dpkg --add-architecture i386
   sudo apt install wine-stable
   ```
2. Si la instalación falla por problemas de dependencias (como ocurrió en nuestras pruebas), instale Wine desde el repositorio de WineHQ:
   ```bash
   wget -nc https://dl.winehq.org/wine-builds/winehq.key; sudo apt-key add winehq.key
   sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'
   sudo add-apt-repository ppa:cybermax-dexter/sdl2-backport
   sudo apt update && sudo apt install --install-recommends winehq-stable
   ```
   Utilice `bionic` para Linux Mint 19.x o `xenial` para Linux Mint 18.x. El PPA proporciona la biblioteca `libfaudio0` necesaria.
3. Ejecute `wine64 ipconfig`.

<a id="opensuse"></a>

## openSUSE

> **Se aplica a:** openSUSE Leap 15, Leap 42 o posterior, Tumbleweed

1. Agregue el repositorio de Wine para su versión de openSUSE. El patrón de la URL es `https://download.opensuse.org/repositories/Emulators:/Wine/openSUSE_<name>_<version>/Emulators:Wine.repo`. Por ejemplo:
   ```bash
   # Leap 15.1
   sudo zypper ar -r https://download.opensuse.org/repositories/Emulators:/Wine/openSUSE_Leap_15.1/Emulators:Wine.repo
   # Tumbleweed
   sudo zypper ar -r https://download.opensuse.org/repositories/Emulators:/Wine/openSUSE_Tumbleweed/Emulators:Wine.repo
   ```
2. Actualice la caché de zypper. Cuando se le pregunte si confía en la clave del nuevo repositorio, introduzca **a**:
   ```bash
   sudo zypper ref
   ```
3. Instale Wine (introduzca **y** para iniciar la instalación) y ejecútelo una vez:
   ```bash
   sudo zypper in wine
   wine64 ipconfig
   ```

<a id="elementaryos"></a>

## elementary OS

> **Se aplica a:** elementary OS 5.0 y 5.1

- **elementary OS 5.1:** siga las instrucciones para [Ubuntu](#ubuntu).
- **elementary OS 5.0:** no es compatible. En nuestras pruebas, la instalación de Wine dejó el sistema sin poder arrancar, por lo que no proporcionamos instrucciones para él.

<a id="solus"></a>

## Solus

> **Se aplica a:** Solus 4.1

> [!WARNING]
> Solus no es compatible. Wine64 fue inestable en Solus 4.1 en nuestras pruebas (con errores como `wine client error:6c: write: Bad file descriptor`), tanto con el paquete `wine-stable` como con `wine-devel`.

Si aun así desea intentarlo:

```bash
sudo eopkg upgrade openssl
sudo eopkg install wine-devel
wine64 ipconfig
```
