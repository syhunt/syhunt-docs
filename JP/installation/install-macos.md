# macOS へのインストール

> **対象:** macOS Sequoia 以前の Syhunt Hybrid 7.2

**目次**

- [はじめに](#intro)
- [macOS へのインストール（Apple Silicon または Intel）](#installing)
- [Parallels Desktop: Debian ARM64](#debianarm64)
- [Parallels Desktop: Ubuntu または Kali Linux ARM64](#ubuntuarm64)
- [Parallels Desktop: Rosetta の有効化](#rosetta)
- [Parallels Desktop: Wine 8.0 のインストール](#wine8)

<a id="intro"></a>

## はじめに

Syhunt Hybrid 7.2 は macOS Sequoia 以前に対応しています。macOS 版は *Carbon* エディションで、Wine 上にインストールされ、Apple Silicon Mac（Rosetta 経由）と Intel Mac の両方で動作します。

仮想化を利用したい場合は、macOS 上の [Parallels Desktop](https://www.parallels.com/products/desktop) 内の ARM64 Linux（Ubuntu、Debian、Kali Linux）でも Syhunt Hybrid 7.1.6 が動作します。これには Parallels の **Pro** ライセンスが必要で、Standard ライセンスには対応していません。

<a id="introend"></a>
<a id="installing"></a>

## macOS へのインストール（Apple Silicon または Intel）

1. 以下のコマンドを実行する前に、[Syhunt EULA](https://www.syhunt.com/en/?n=Legal.EULA) を読んで同意します。
2. まだの場合は、macOS 用の [Java をダウンロード](https://java.com/en/download/)（`jre-<version>-macosx-x64.dmg`）してインストールします。
3. まだの場合は、Wine64 をインストールします。
   - [Apple Silicon (M1、M2、M3、M4)](wine.md#macos)
   - [Intel](wine.md#macos_intel)
4. wget をインストールします。
   ```bash
   brew install wget
   ```
5. Syhunt のセットアップファイル（`.jar` ファイル）をダウンロードし、アイコンを Control キーを押しながらクリックして **Open** を選択します。EULA をよく読んでから同意し、インストーラーを完了します（*Next → Next → Finish*）。これで Syhunt の[コマンドラインツール](../integrations/command-line.md)を使用できるようになります。その他のオプションについては、[セットアップの実行](install-linux.md#finishinstall)を参照してください。
6. [Syhunt Web UI を有効化](web-ui.md#firststeps)します。

> [!NOTE]
> macOS のアップグレード後に Git リポジトリのスキャンが **invalid active developer path** というエラーで失敗する場合は、`xcode-select --install` を実行して `git` コマンドを修復してください。

<a id="debianarm64"></a>

## Parallels Desktop: Debian ARM64

> **対象:** Parallels Desktop を使用した Apple Silicon Mac 上の Debian 12.6 ARM64

1. Java をインストールします。
   ```bash
   sudo apt install default-jre
   ```
2. *（任意）* Git リポジトリをスキャンする予定がある場合は、Git をインストールします。
   ```bash
   sudo apt install git
   ```
3. Rosetta を有効化してインストールします（[Rosetta の有効化](#rosetta)を参照）。
4. Wine64 の AMD64 ビルドをインストールします。Debian 12.6 ARM64 では既定でバージョン 8.0 がインストールされます。
   ```bash
   sudo apt install wine64:amd64
   ```
5. `wine ipconfig` を一度実行して、Wine に自動的に設定させます。
6. Syhunt をインストールします。`.jar` セットアップファイルをダウンロードし、[セットアップの実行](install-linux.md#finishinstall)に従います。
7. [Syhunt Web UI を有効化](web-ui.md#firststeps)します。

<a id="ubuntuarm64"></a>

## Parallels Desktop: Ubuntu または Kali Linux ARM64

> **対象:** Parallels Desktop を使用した Apple Silicon Mac 上の Ubuntu 24.04 ARM64 または Kali Linux 2024.2 ARM64

1. [Syhunt EULA](https://www.syhunt.com/en/?n=Legal.EULA) を読んで同意します。
2. Syhunt 専用の仮想マシンを作成します。
3. パッケージリストを更新します。
   ```bash
   sudo apt-get update
   ```
4. SVE を無効にした状態で Java をインストールします。
   ```bash
   # Add this once to the shell profile
   echo 'export JAVA_TOOL_OPTIONS="$JAVA_TOOL_OPTIONS -XX:UseSVE=0"' | sudo tee /etc/profile.d/java-nosve.sh
   # Reload the login environment (or open a new terminal)
   source /etc/profile.d/java-nosve.sh
   # Install OpenJDK 17 and confirm the version
   sudo apt install openjdk-17-jre
   java --version
   ```
5. Rosetta を有効化してインストールします（[Rosetta の有効化](#rosetta)を参照）。Parallels の無料イメージ **Ubuntu with Rosetta** を使用している場合は、この手順は不要です。
6. 既定の Wine パッケージはバージョン 9 で、Rosetta ではうまく動作しません。まず Wine 8.0 を有効にしてから（[Wine 8.0 のインストール](#wine8)を参照）、インストールします。
   ```bash
   sudo apt install libwine:amd64=8.0~repack-4 wine64:amd64=8.0~repack-4
   ```
   インストール後に `wine` コマンドが使用できない場合は、`sudo apt install wine` を実行します。`wine --version` でバージョンを確認してください。
7. `wine ipconfig` を一度実行して、Wine に自動的に設定させます。
8. Syhunt をインストールします。`.jar` セットアップファイルをダウンロードし、[セットアップの実行](install-linux.md#finishinstall)に従います。
9. [Syhunt Web UI を有効化](web-ui.md#firststeps)します。

<a id="rosetta"></a>

## Parallels Desktop: Rosetta の有効化

> **対象:** Parallels Desktop を使用した Apple Silicon Mac 上の Ubuntu 24.04 ARM64 または Kali Linux 2024.2 ARM64

1. 仮想マシンのインストールが完了したら、シャットダウンします。仮想マシンの設定で **Hardware → CPU & Memory** に移動し、**Use Rosetta to run x86_64 binaries** を有効にしてから、仮想マシンを再度起動します。
2. Rosetta のサポートをインストールします。
   ```bash
   wget https://kb.parallels.com/Attachments/kcs-193687/rosetta_x86_sources.sh
   chmod +x rosetta_x86_sources.sh
   sudo ./rosetta_x86_sources.sh enable    # prints "AMD64 architecture enabled"
   sudo apt update
   ```

<a id="wine8"></a>

## Parallels Desktop: Wine 8.0 のインストール

> **対象:** Parallels Desktop を使用した Apple Silicon Mac 上の Ubuntu 24.04 ARM64 または Kali Linux 2024.2 ARM64

> [!WARNING]
> この方法はテスト環境でのみ使用してください。Ubuntu 24.04 または Kali Linux 2024.2 に Debian 12 (*Bookworm*) のパッケージをインストールします。現時点では動作しますが、異なるディストリビューションのパッケージを混在させることは長期的に安定した解決策ではありません。よりクリーンな方法を開発中であり、利用可能になり次第このガイドを更新します。

1. Wine にのみ使用されるよう固定 (pin) して、Debian 12 のリポジトリを追加します。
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
2. Bookworm リポジトリの署名鍵を追加します。
   ```bash
   sudo mkdir -p /etc/apt/keyrings &&
   curl -fsSL https://ftp-master.debian.org/keys/archive-key-12.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/debian-bookworm.gpg > /dev/null &&
   echo "deb [signed-by=/etc/apt/keyrings/debian-bookworm.gpg] http://deb.debian.org/debian bookworm main" | sudo tee /etc/apt/sources.list.d/debian-bookworm.list &&
   sudo apt update
   ```
3. AMD64 パッケージ用の Ubuntu リポジトリを追加します。
   ```bash
   sudo tee /etc/apt/sources.list.d/ubuntu-amd64.list > /dev/null <<EOF
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble-updates main restricted universe multiverse
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble-security main restricted universe multiverse
   deb [arch=amd64] http://archive.ubuntu.com/ubuntu noble-backports main restricted universe multiverse
   EOF
   ```
4. APT を更新し、Wine 8.0 が利用可能であることを確認します。出力に `8.0~repack-4` が含まれているはずです。
   ```bash
   sudo apt update
   apt-cache madison wine | grep 8.0
   ```
5. [Ubuntu/Kali の手順の手順 6](#ubuntuarm64) に進みます。
