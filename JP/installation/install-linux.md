# Linux へのインストール

> **対象:** Syhunt Hybrid 7.2

Syhunt Hybrid は、Ubuntu (Server または Desktop) およびほとんどの 64 ビット Linux ディストリビューションでほとんど設定作業なしに動作し、Kali Linux ではほぼそのまま利用できます。Linux 版 (*Carbon*) は Wine ベースのインストールです。Windows 版との機能比較については、[インストールの概要](install-windows.md#versions)を参照してください。

<a id="dists_begin"></a>

## 概要

Linux への Syhunt のインストールは、常に同じ流れで行います。

1. 以下のコマンドを実行する前に、[Syhunt EULA](https://www.syhunt.com/en/?n=Legal.EULA) を読んで同意します。
2. **Java**（セットアッププログラムに必要）がまだインストールされていない場合はインストールします。
3. *（任意）* Git リポジトリをスキャンする予定がある場合は **Git** をインストールします。
4. お使いのディストリビューション向けの [Wine ガイド](wine.md)に従って **Wine64** をインストールします。
5. [Syhunt のセットアップを実行](#finishinstall)します。

以下のセクションでは、ディストリビューションごとの具体的なコマンドを示します。

<a id="dists_end"></a>

**ディストリビューション:** [Kali](#kali) · [Parrot OS](#parrot) · [Ubuntu](#ubuntu) · [Debian](#debian) · [Fedora](#fedora) · [CentOS / RHEL](#centos) · [AlmaLinux](#almalinux) · [Rocky Linux](#rockylinux) · [Oracle Linux](#oraclelinux) · [Amazon Linux 2](#amazonlinux2) · [Amazon Linux 2023](#amazonlinux2023) · [Arch / Manjaro](#archlinux) · [Linux Mint](#mint) · [MX Linux](#mxlinux) · [openSUSE](#opensuse) · [elementary OS](#elementaryos) · [Deepin](#deepin) · [Solus](#solus)

<a id="kali"></a>

## Kali Linux

> **対象:** Kali Linux 2024.3 以降

Kali には Syhunt の依存関係のほとんどがすでに含まれているため、必要なのは Wine64 と Syhunt 本体だけです。

1. [Debian/Kali 用 Wine ガイド](wine.md#debian)に従って Wine64 をインストールします。
2. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="parrot"></a>

## Parrot OS

> **対象:** Parrot OS 6.1 以降

Kali と同様、Parrot OS には Syhunt の依存関係のほとんどがすでに含まれています。

1. [Debian 用 Wine ガイド](wine.md#debian)に従って Wine64 をインストールします。
2. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="ubuntu"></a>

## Ubuntu

> **対象:** Ubuntu Desktop/Server 18.10〜24.04 以降、KDE neon 2020.03 以降

1. Java をインストールします。
   ```bash
   sudo apt install openjdk-17-jre
   ```
2. *（任意）* Git をインストールします。
   ```bash
   sudo apt install git
   ```
3. [Ubuntu 用 Wine ガイド](wine.md#ubuntu)に従って Wine64 をインストールします。
4. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="debian"></a>

## Debian

> **対象:** Debian 9、10、12（GUI または最小構成）

1. [Debian 用 Wine ガイド](wine.md#debian)に従って Wine64 をインストールします。
2. Java をインストールします（Debian 9 ではおそらくインストール済みです）。
   ```bash
   sudo apt install default-jre
   ```
3. *（任意）* Git をインストールします。
   ```bash
   sudo apt install git
   ```
4. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="fedora"></a>

## Fedora

> **対象:** Fedora 32、39、40、41

1. 保留中のすべての更新を適用して再起動します。
2. Java をインストールします。
   ```bash
   sudo yum install java
   ```
3. *（任意）* Git をインストールします。
   ```bash
   sudo yum install git
   ```
4. [Fedora 用 Wine ガイド](wine.md#fedora)に従って Wine64 をインストールします。
5. [Syhunt のセットアップを実行](#finishinstall)します。

> [!TIP]
> OpenJDK 17 がインストールされている状態で、セットアップが次のようなエラーで失敗する場合は、
> `Exception in thread "main" java.lang.UnsatisfiedLinkError: Can't load library: /usr/lib/jvm/java-17-openjdk-…/lib/libawt_xawt.so`
> 不足している OpenJDK パッケージをインストールしてから、セットアップを再度実行してください。
> ```bash
> sudo dnf install java-17-openjdk java-17-openjdk-devel java-17-openjdk-headless
> ```

<a id="centos"></a>
<a id="redhat"></a>

## CentOS と Red Hat Enterprise Linux

> **対象:** CentOS 7 または 8（Everything または Minimal）、Red Hat Enterprise Linux

1. [CentOS 用 Wine ガイド](wine.md#centos)に従って Wine64 をインストールします。
2. Java をインストールします。
   ```bash
   sudo yum -y update
   sudo yum install java    # or: sudo yum install java-1.8.0-openjdk
   ```
3. *（任意。Minimal で Git スキャンを行う場合は必要）* Git をインストールします。
   ```bash
   sudo yum install git
   ```
4. *（Minimal インストールの場合）* wget をインストールします。
   ```bash
   sudo yum install wget
   ```
5. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="almalinux"></a>
<a id="rockylinux"></a>
<a id="oraclelinux"></a>

## AlmaLinux、Rocky Linux、Oracle Linux

> **対象:** AlmaLinux 9、Rocky Linux 9、Oracle Linux 9

1. お使いのディストリビューション向けの Wine ガイドに従って Wine64 をインストールします: [AlmaLinux](wine.md#almalinux)、[Rocky Linux](wine.md#rockylinux)、[Oracle Linux](wine.md#oraclelinux)。
2. Java をインストールします。
   ```bash
   sudo yum -y update
   sudo yum install java    # or: sudo yum install java-1.8.0-openjdk
   ```
3. *（任意）* Git をインストールします。
   ```bash
   sudo yum install git
   ```
4. *（AlmaLinux と Rocky Linux）* wget をインストールします。
   ```bash
   sudo yum install wget
   ```
5. SELinux の `execmod` 権限を必要とするファイルを、制限のない (unconfined) プロセスが実行できるようにします。これにより Wine との競合が解消されます。SELinux の保護はわずかに弱まりますが、無効にはなりません。
   ```bash
   sudo setsebool -P selinuxuser_execmod on
   ```
6. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="amazonlinux2"></a>

## Amazon Linux 2

1. [Amazon Linux 2 用 Wine ガイド](wine.md#amazonlinux2)に従って Wine64 をインストールします。
2. Java をインストールします。
   ```bash
   sudo yum -y update
   sudo yum install java
   ```
3. *（任意）* Git をインストールします。
   ```bash
   sudo yum install git
   ```
4. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="amazonlinux2023"></a>

## Amazon Linux 2023

1. [Amazon Linux 2023 用 Wine ガイド](wine.md#amazonlinux2023)に従って Wine64 をインストールします。
2. Java をインストールします。
   ```bash
   sudo yum -y update
   sudo yum install java
   ```
3. *（任意）* Git をインストールします。
   ```bash
   sudo yum install git
   ```
4. [AlmaLinux のセクション](#almalinux)で説明したように、SELinux の `execmod` 権限を許可します。
   ```bash
   sudo setsebool -P selinuxuser_execmod on
   ```
5. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="archlinux"></a>
<a id="manjaro"></a>

## Arch Linux と Manjaro

> **対象:** Arch Linux 2019 以降、Manjaro 19

1. pacman のデータベースを更新します。
   ```bash
   sudo pacman -Syy
   ```
2. Java 8 をインストールします。
   ```bash
   sudo pacman -S jre8-openjdk
   ```
3. *（任意）* Git をインストールします。
   ```bash
   sudo pacman -S git
   ```
4. Wine64 をインストールします。
   - **Arch Linux:** [Arch Linux 用 Wine ガイド](wine.md#archlinux)に従います。
   - **Manjaro:** `sudo pacman -S wine` を実行し、続いて `wine64 ipconfig` を実行します。Wine が起動して自動的に設定を行います。不足しているコンポーネントのインストールを求められた場合は **I** を押します。
5. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="mint"></a>

## Linux Mint

> **対象:** Linux Mint 18、19、20

1. Linux Mint には Java がプリインストールされています。
2. *（任意）* Git をインストールします。
   ```bash
   sudo apt install git
   ```
3. [Linux Mint 用 Wine ガイド](wine.md#mint)に従って Wine64 をインストールします。
4. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="mxlinux"></a>

## MX Linux

> **対象:** MX Linux 19.1 以降

1. MX Linux 19 には Java と Git がプリインストールされています。
2. Wine64 をインストールし、一度実行して自動的に設定させます。
   ```bash
   sudo apt install wine
   wine64 ipconfig
   ```
3. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="opensuse"></a>

## openSUSE

> **対象:** openSUSE Leap 15、Leap 42 以降、Tumbleweed

1. *（任意）* Git をインストールします。
   ```bash
   zypper in git        # or, if not found: zypper in git-core
   ```
2. [openSUSE 用 Wine ガイド](wine.md#opensuse)に従って Wine64 をインストールします。
3. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="elementaryos"></a>

## elementary OS

> **対象:** elementary OS 5.0 および 5.1

- **elementary OS 5.1:** [Ubuntu の手順](#ubuntu)に従います。Wine64 のインストール後に再起動を求められる場合があります。
- **elementary OS 5.0:** まず[こちらの警告](wine.md#elementaryos)をお読みください。それでも続行する場合は、自己責任で行ってください。

<a id="deepin"></a>

## Deepin

> **対象:** Deepin 15.9

1. Java をインストールします。
   ```bash
   sudo apt install default-jre
   ```
2. *（任意）* Git をインストールします。
   ```bash
   sudo apt install git
   ```
3. Wine64 をインストールし、一度実行して自動的に設定させます。
   ```bash
   sudo apt install wine
   wine64 ipconfig
   ```
4. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="solus"></a>

## Solus

> **対象:** Solus 4.1

1. Java をインストールします（`java` コマンドは `/usr/lib64/openjdk-8/bin/java` または `/usr/lib64/openjdk-11/bin/java` に配置されます）。
   ```bash
   sudo eopkg install openjdk-8    # or: sudo eopkg install openjdk-11
   ```
2. *（任意）* Git をインストールします。
   ```bash
   sudo eopkg install git
   ```
3. [Solus 用 Wine ガイド](wine.md#solus)に従って Wine64 をインストールします。
4. [Syhunt のセットアップを実行](#finishinstall)します。

<a id="finishinstall"></a>

## セットアップの実行（Linux および macOS）

1. ブラウザー、`wget`、または `curl` で Syhunt Hybrid のセットアップファイルをダウンロードします。
2. セットアップを実行します。

   | エディション | コマンド |
   |---|---|
   | Hybrid | `java -jar syhunt-hybrid-<version>.jar` |
   | ヘッドレスサーバー上の Hybrid | `java -jar syhunt-hybrid-<version>.jar -console` |
   | Community | `java -jar <filename>` |

   Linux では、`binfmt-support` がインストールされている場合（`sudo apt install binfmt-support`）、代わりにファイルを実行可能にして（`chmod a+rx <file>.jar`）直接実行することもできます。例: `./syhunt-hybrid-<version>.jar`（ヘッドレスサーバーでは `-console` を追加します）。
3. EULA をよく読んでから同意し、インストーラーを完了します（*Next → Next → Finish*）。Syhunt は既定で次の場所にインストールされます。
   - Linux: `/home/<user>/syhunt-hybrid` または `/home/<user>/syhunt-community`
   - macOS: `/Applications/Syhunt Hybrid/` または `/Applications/Syhunt Community/`
4. [Syhunt Web UI を有効化](web-ui.md#firststeps)します。

<a id="finishconsole"></a>

### コンソールモード

セットアップがコンソールモードで実行される場合:

1. EULA を読み、**1** を入力して同意します（拒否する場合は **2**。同意しないと Syhunt はインストールできません）。
2. **Enter** を押して既定のインストールパスを使用します。
3. **1** を入力して続行します。
4. **Y** を入力して Syhunt Core をインストールします。
5. **1** を入力して続行します。**Console installation done** というメッセージが表示されれば、インストールは完了です。

**次のステップ:** [クイックスタート](../getting-started/quick-start.md)と[連携ガイド](../README.md#連携)をお読みください。
