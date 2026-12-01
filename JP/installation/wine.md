# Wine のインストール

Linux 版および macOS 版の Syhunt Hybrid（*Carbon* エディション）は Wine64 上で動作します。このページでは、対応する各システムに Wine64 をインストールする方法を説明します。Wine をインストールしたら、[Linux](install-linux.md) または [macOS](install-macos.md) のガイドに戻って Syhunt をインストールしてください。

> [!IMPORTANT]
> 以下のコマンドを実行する前に、[Syhunt EULA](https://www.syhunt.com/en/?n=Legal.EULA) を読んで同意してください。

**システム:** [macOS (Apple Silicon)](#macos) · [macOS (Intel)](#macos_intel) · [Ubuntu](#ubuntu) · [Debian / Kali](#debian) · [Fedora](#fedora) · [CentOS](#centos) · [AlmaLinux](#almalinux) · [Rocky Linux](#rockylinux) · [Oracle Linux](#oraclelinux) · [Amazon Linux 2](#amazonlinux2) · [Amazon Linux 2023](#amazonlinux2023) · [Arch Linux](#archlinux) · [Linux Mint](#mint) · [openSUSE](#opensuse) · [elementary OS](#elementaryos) · [Solus](#solus)

> [!TIP]
> どのシステムでも、最後の手順は `wine64 ipconfig` を一度実行することです。Wine が初めて起動して自動的に設定を行います。不足しているコンポーネント（Wine Mono や Wine Gecko など）のインストールを求められた場合は、**I** を押してインストールしてください。完了すると、`wine: configuration in '/home/<user>/.wine' has been updated` のようなメッセージが表示されます。

<a id="macos"></a>

## macOS (Apple Silicon)

> **対象:** Apple Silicon (M1、M2、M3、M4) 上の macOS Sequoia

1. まだの場合は、[Homebrew](https://brew.sh) をインストールします。**ターミナル**（`/Applications/Utilities/` 内）を開き、次を実行します。
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
   ```
   求められたら管理者パスワードを入力します。最後に Homebrew が `~/.zprofile` の設定手順を表示するので、それに従います。
2. XQuartz をインストールします（管理者パスワードの再入力を求められる場合があります）。
   ```bash
   brew install --cask xquartz
   ```
3. Rosetta をインストールします。
   ```bash
   softwareupdate --install-rosetta --agree-to-license
   ```
4. Wine をインストールします。
   ```bash
   brew install --cask --no-quarantine wine-stable
   ```
   お使いの Homebrew が `--no-quarantine` に対応していない場合は、代わりに次を実行します。
   ```bash
   brew install --cask wine-stable
   xattr -dr com.apple.quarantine /Applications/Wine\ Stable.app
   ```
5. `wine-stable was successfully installed!` というメッセージが表示されたら、`wine64 ipconfig` を実行します。

<a id="macos_intel"></a>

## macOS (Intel)

> **対象:** Intel 上の macOS Big Sur および Monterey

1. まだの場合は、[Homebrew](https://brew.sh) をインストールします。**ターミナル**を開き、次を実行します。
   - macOS Catalina 以降:
     ```bash
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
     ```
   - macOS High Sierra、Sierra、El Capitan 以前:
     ```bash
     /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
     ```

   求められたら管理者パスワードを入力し、`~/.zprofile` の設定に関する Homebrew の指示に従います。
2. XQuartz をインストールします。
   ```bash
   brew install --cask xquartz
   ```
3. Wine をインストールします（`--no-quarantine` に対応していない場合の代替手順は、Apple Silicon のセクションを参照してください）。
   ```bash
   brew install --cask --no-quarantine wine-stable
   ```
4. `wine64 ipconfig` を実行します。

<a id="ubuntu"></a>

## Ubuntu

> **対象:** Ubuntu 18.10〜24.04 以降

```bash
sudo apt install wine-stable
wine ipconfig
```

Syhunt は 64 ビットのため、32 ビット版の Wine は必要ありません。それでもインストールしたい場合は、次を実行します。

```bash
sudo dpkg --add-architecture i386 && sudo apt-get update
sudo apt-get install wine32
```

<a id="debian"></a>

## Debian と Kali Linux

> **対象:** Debian 9、10、12（GUI または最小構成）、Kali Linux 2024.3

```bash
sudo apt-get update
sudo apt install wine
wine64 ipconfig
```

<a id="fedora"></a>

## Fedora

> **対象:** Fedora 32、39、40

1. 更新を確認します。
   ```bash
   sudo dnf check-update
   ```
2. `wine64` を実行します。`wine-core` をインストールするかどうか尋ねられたら **yes** と入力し、続いて **Y** を入力して変更を確定します。

   Wine パッケージのダウンロードに失敗した場合は、すべての更新を適用して再起動し、もう一度試してください。
   ```bash
   sudo dnf update
   sudo reboot
   sudo dnf install wine
   ```
3. `wine64 ipconfig` を実行し、求められたら **I** を押して Wine Mono と Wine Gecko をインストールします。Wine がバックグラウンドでデバッグエラーを出力することがありますが、無視しても問題ありません。

<a id="centos"></a>

## CentOS

> **対象:** CentOS 7.7、7.8、8.0、8.2（Everything または Minimal）

1. システムを更新します。
   ```bash
   sudo yum -y update
   ```
   **No URLs in mirrorlist** というエラーで失敗する場合（CentOS 8 はサポートが終了しています）、リポジトリの参照先を CentOS vault に変更します。DNF は再び動作するようになりますが、以降の更新は受け取れません（[詳細](https://stackoverflow.com/questions/70926799/centos-through-a-vm-no-urls-in-mirrorlist)）。
   ```bash
   sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-Linux-*
   sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-Linux-*
   sudo yum -y update
   ```
2. EPEL と Wine をインストールします。
   ```bash
   sudo yum install epel-release
   sudo yum install wine
   ```
   SDL2 がないために Wine64 をインストールできない場合は、まず SDL2 をインストールしてから、再度 `sudo yum install wine` を実行します。
   - SDL2 を提供するリポジトリを有効にします。
     ```bash
     sudo dnf config-manager --set-enabled PowerTools
     ```
   - CentOS 8.2.3 以降:
     ```bash
     sudo dnf --enablerepo=PowerTools install SDL2
     ```
   - CentOS 8.4 以降:
     ```bash
     sudo dnf -y update
     sudo dnf groupinstall 'Development Tools' -y
     sudo dnf config-manager --set-enabled powertools
     sudo dnf -y install SDL2-devel
     ```
3. `wine64 ipconfig` を実行します。

<a id="almalinux"></a>
<a id="rockylinux"></a>

## AlmaLinux と Rocky Linux

> **対象:** AlmaLinux 9、Rocky Linux 9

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

> **対象:** Oracle Linux 9

```bash
sudo yum -y update
sudo yum install epel-release
sudo yum install SDL2-devel
sudo yum install wine
```

`mingw64-zlib` と `mesa-libOSMesa` を提供するパッケージがないために Wine64 をインストールできない場合は、CodeReady Builder リポジトリを有効にし、`mingw64-zlib` をインストールしてから、再度 Wine をインストールします。

```bash
sudo dnf config-manager --set-enabled ol9_codeready_builder
sudo dnf install mingw64-zlib
sudo yum install wine
```

最後に `wine64 ipconfig` を実行します。

<a id="amazonlinux2"></a>

## Amazon Linux 2

```bash
sudo yum update -y
sudo yum groupinstall "Development Tools" -y
sudo amazon-linux-extras install epel -y
```

互換性のある Oracle Linux パッケージから Wine の主要な依存関係を 2 つインストールし、続いて Wine 本体をインストールします。

```bash
sudo yum install -y https://yum.oracle.com/repo/OracleLinux/OL8/appstream/x86_64/getPackage/spirv-tools-libs-2023.1-2.el8.x86_64.rpm
sudo yum install -y https://yum.oracle.com/repo/OracleLinux/OL7/9/base/x86_64/getPackage/isdn4k-utils-3.2-99.el7.x86_64.rpm
sudo yum install -y wine
wine64 ipconfig
```

<a id="amazonlinux2023"></a>

## Amazon Linux 2023

1. Syhunt のヘルパースクリプトを使用して、Wine に必要なリポジトリを追加します。
   ```bash
   sudo yum groupinstall "Development Tools" -y
   wget https://syhunt.fra1.cdn.digitaloceanspaces.com/tools/linux/al2023-createrepos.sh
   chmod +x al2023-createrepos.sh
   ./al2023-createrepos.sh
   ```
2. Wine をインストールし、一度実行します。
   ```bash
   sudo yum update -y
   sudo yum install wine -y
   wine64 ipconfig
   ```
3. 競合を防ぐため、スクリプトによって追加された、不要になった Oracle Linux 9 のリポジトリを削除します。
   ```bash
   sudo rm /etc/yum.repos.d/epel.repo
   sudo rm /etc/yum.repos.d/appstream.repo
   sudo rm /etc/yum.repos.d/crb.repo
   ```

<a id="archlinux"></a>

## Arch Linux

> **対象:** Arch Linux 2019

1. pacman で multilib のサポートを有効にします。`/etc/pacman.conf` を編集し（例: `sudo vi /etc/pacman.conf`）、次の行のコメントを外してファイルを保存します。
   ```ini
   [multilib]
   Include = /etc/pacman.d/mirrorlist
   ```
2. *（任意）* pacman の鍵を更新します。
   ```bash
   sudo pacman-key --init
   sudo pacman-key --populate archlinux
   sudo pacman-key --keyserver keyserver.ubuntu.com --refresh-keys
   sudo pacman -S archlinux-keyring
   ```
3. パッケージデータベースを更新し、Wine をインストールします。
   ```bash
   sudo pacman -Syy
   sudo pacman -S wine
   ```
4. `wine64 ipconfig` を実行し、求められたら **I** を押して Wine Mono と Wine Gecko をインストールします。

<a id="mint"></a>

## Linux Mint

> **対象:** Linux Mint 18、19、20

### Linux Mint 20

```bash
sudo apt-get update
sudo apt install wine-stable
wine64 ipconfig
```

### Linux Mint 18 および 19

1. 32 ビットアーキテクチャを有効にして（Syhunt 自体は 64 ビットですが、パッケージに必要です）、Wine をインストールします。
   ```bash
   sudo dpkg --add-architecture i386
   sudo apt install wine-stable
   ```
2. 依存関係の問題でインストールに失敗する場合は（私たちのテストでは失敗しました）、代わりに WineHQ リポジトリから Wine をインストールします。
   ```bash
   wget -nc https://dl.winehq.org/wine-builds/winehq.key; sudo apt-key add winehq.key
   sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'
   sudo add-apt-repository ppa:cybermax-dexter/sdl2-backport
   sudo apt update && sudo apt install --install-recommends winehq-stable
   ```
   Linux Mint 19.x では `bionic` を、Linux Mint 18.x では `xenial` を使用します。PPA は必要な `libfaudio0` ライブラリを提供します。
3. `wine64 ipconfig` を実行します。

<a id="opensuse"></a>

## openSUSE

> **対象:** openSUSE Leap 15、Leap 42 以降、Tumbleweed

1. お使いの openSUSE のバージョンに対応する Wine リポジトリを追加します。URL のパターンは `https://download.opensuse.org/repositories/Emulators:/Wine/openSUSE_<name>_<version>/Emulators:Wine.repo` です。例:
   ```bash
   # Leap 15.1
   sudo zypper ar -r https://download.opensuse.org/repositories/Emulators:/Wine/openSUSE_Leap_15.1/Emulators:Wine.repo
   # Tumbleweed
   sudo zypper ar -r https://download.opensuse.org/repositories/Emulators:/Wine/openSUSE_Tumbleweed/Emulators:Wine.repo
   ```
2. zypper のキャッシュを更新します。新しいリポジトリの鍵を信頼するかどうか尋ねられたら、**a** を入力します。
   ```bash
   sudo zypper ref
   ```
3. Wine をインストールし（**y** を入力してインストールを開始します）、一度実行します。
   ```bash
   sudo zypper in wine
   wine64 ipconfig
   ```

<a id="elementaryos"></a>

## elementary OS

> **対象:** elementary OS 5.0 および 5.1

- **elementary OS 5.1:** [Ubuntu](#ubuntu) の手順に従います。
- **elementary OS 5.0:** サポートされていません。私たちのテストでは、Wine をインストールするとシステムが起動できなくなったため、手順は提供していません。

<a id="solus"></a>

## Solus

> **対象:** Solus 4.1

> [!WARNING]
> Solus はサポートされていません。私たちのテストでは、Solus 4.1 上の Wine64 は `wine-stable` と `wine-devel` のどちらのパッケージでも不安定でした（`wine client error:6c: write: Bad file descriptor` などのエラーが発生）。

それでも試したい場合は、次を実行します。

```bash
sudo eopkg upgrade openssl
sudo eopkg install wine-devel
wine64 ipconfig
```
