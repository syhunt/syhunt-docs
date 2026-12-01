# インストールの概要と Windows

> **対象:** Syhunt Hybrid 7.2

**目次**

- [はじめに](#intro)
- [Windows 版と Linux/macOS 版の違い](#versions)
- [Windows へのインストール](#windows)
- [macOS へのインストール](#mac)
- [Linux へのインストール](#linux)
- [Syhunt Sandcat ブラウザー拡張機能のインストール](#sandcat)
- [システム要件](#sysreq)
- [インターネット接続の要件](#sysreq_net)
- [Syhunt の更新](#update)
- [Syhunt のアンインストール](#uninstall)

<a id="intro"></a>

## はじめに

Syhunt Hybrid 7 は、64 ビットのマルチプラットフォーム対応アプリケーションセキュリティスキャナーです。Windows、macOS、および Ubuntu Desktop/Server、Debian、Fedora などの Linux ディストリビューションで、ほとんど設定作業なしに動作します。Syhunt Hybrid は Web およびモバイルアプリケーションのセキュリティテスト (DAST および SAST) を実行し、継続的インテグレーションと継続的スキャンのためのさまざまなシステムと連携します。

![](../../images/dynamic_scan_linux.png)

<a id="versions"></a>

### Windows 版と Linux/macOS 版の違い

| | **Hybrid for Windows** | **Hybrid for Linux/macOS** |
|---|---|---|
| Web UI サーバー | HTTPS と HTTP の両方に OpenResty | HTTPS に NGINX、バックエンドに OpenResty |
| ディープ AJAX クローラー | ✅ Chromium エンジン | ✅ Firefox エンジン |
| 拡張動的分析 (DAST + OAST) | ✅ | ✅ |
| API 分析 (AAST + OAST) | ✅ | ✅ |
| Web アプリケーションのソースコード分析 (SAST) | ✅ | ✅ |
| モバイルアプリケーションのソースコード分析 (MAST) | ✅ | ✅ |
| フォレンジック分析 (FAST) | ✅（CLI のみ） | ✅（CLI のみ） |
| AI を活用した機能 | ✅ 修正済みコードの例<br>✅ AI 信頼度スコア | ✅ 修正済みコードの例<br>✅ AI 信頼度スコア |
| 高度な認証 | ✅ レコーダー、Selenium | ✅ レコーダー、Selenium |
| 連携 | ✅ シェル ([PowerShell](../integrations/powershell.md))<br>✅ 課題管理システム (GitHub、GitLab、Jira…)<br>✅ CI/CD ツール (GitLab、GitHub、Bitbucket、Jenkins)<br>✅ 仮想パッチ用の WAF<br>✅ Azure DevOps / TFS のプロジェクト URL（Git 以外） | ✅ シェル (Bash)<br>✅ 課題管理システム (GitHub、GitLab、Jira…)<br>✅ CI/CD ツール (GitLab、GitHub、Bitbucket、Jenkins)<br>✅ 仮想パッチ用の WAF<br>✅ Azure DevOps / TFS のプロジェクト URL（Git 以外） |
| スキャンスケジューラー | ✅ | ✅ |
| 対応オペレーティングシステム | **公式:**<br>Windows 11<br>Windows 10<br>Windows Server 2016〜2025 | **公式:**<br>macOS Sequoia 15.4.1 以降 (Apple Silicon)<br>Ubuntu Server/Desktop 18.10 以降<br>Debian 9 以降<br>Fedora 32 以降<br>**非公式（動作確認済み）:**<br>[その他の Linux ディストリビューション](../reference/technical-specifications.md#linuxcompat_begin)<br>macOS Monterey |
| 提供状況 | [提供中](#windows)（ネイティブ Win64 バイナリ） | [提供中](#linux)（Wine ベースのインストール）<br>お使いのディストリビューション向けの[ネイティブバイナリについてはお問い合わせください](https://www.syhunt.com/en/?n=Syhunt.ContactUs) |

<a id="windows"></a>

## Windows へのインストール

**登録済みのお客様:** [ウェルカムガイド](../getting-started/welcome-guide.md)の最初のステップに従って、Syhunt Hybrid の製品版をダウンロード、インストールし、使い始めてください。未登録のユーザーは Syhunt Community を使用できます。

1. *（任意）* Git リポジトリをスキャンする予定がある場合は、[Git for Windows](https://gitforwindows.org/) をインストールします。
2. Syhunt Hybrid のセットアップファイル `syhunt-hybrid-<version>.exe` をダウンロードします。
3. ダウンロードしたファイルをダブルクリックして実行します。
4. EULA をよく読んでから同意します。
5. インストーラーを完了します（*Next → Next → Finish*）。**Finish** をクリックすると Syhunt が起動し、Launcher 画面が表示されます。
6. 必要に応じて、[Syhunt Web UI を有効化](web-ui.md#firststeps)します。

**次のステップ:** [クイックスタート](../getting-started/quick-start.md)と[連携ガイド](../README.md#連携)をお読みください。

<a id="mac"></a>

## macOS へのインストール

[macOS インストールガイド](install-macos.md)を参照してください。

<a id="linux"></a>

## Linux へのインストール

Syhunt Hybrid for Linux は *Carbon* エディションです。これは、ほとんどの 64 ビット Linux デスクトップおよびサーバーと互換性のある、Wine ベースのインストールです。ディストリビューションごとの手順は [Linux インストールガイド](install-linux.md)を参照してください。

<a id="sandcat"></a>

## Syhunt Sandcat ブラウザー拡張機能のインストール

バージョン 7.2 以降、Syhunt Hybrid には Edge、Chrome、Brave などの Chromium ベースのブラウザー向けの拡張機能が含まれています。この拡張機能により、[手動ログイン](../scanning/authenticated-scanning.md#auth_manual)とブラウザーを利用したテストが可能になります。名前は、Syhunt 7.1 以前に内蔵されていたブラウザーで、同様の方法で手動ログインをサポートしていた Sandcat Browser にちなんでいます。

1. ブラウザーで **Menu → Extensions → Manage Extensions** を開きます。
2. **Developer mode**（右上隅）をオンにします。
3. **Load unpacked** をクリックし、Sandcat 拡張機能のフォルダーを選択します。
   - Windows: `C:\Program Files\Syhunt Hybrid\Extensions\SandcatExtension`
   - Linux: `/home/<user>/syhunt-hybrid/carbon/sandcat`
   - macOS: `/Applications/Syhunt Hybrid/carbon/sandcat`
4. 拡張機能の一覧に Syhunt Sandcat が表示されます。
5. Web UI のホームページを再度開きます。**Extension detected and ready** というメッセージが表示されれば、すべて正常に動作しています。

`localhost` 以外の IP アドレス、ドメイン、またはサブドメインで Web UI にアクセスする場合は、拡張機能にそのアドレスを設定します。

1. 拡張機能の **Details** ボタンをクリックし、**Extension options** をクリックします。
2. **Use custom Syhunt UI origin** を選択します。
3. プロトコル（`http` または `https`）を選択します。
4. プロトコルの接頭辞（`http://` または `https://`）を*付けずに*ホストを入力します。
5. Web UI が使用するポートを入力します。
6. **Save** をクリックします。
7. Web UI のホームページを再度開き、**Extension detected and ready** メッセージが表示されることを確認します。

<a id="sysreq"></a>

## システム要件

[技術仕様](../reference/technical-specifications.md#specsbegin)を参照してください。

<a id="sysreq_net"></a>

### インターネット接続の要件

Syhunt を実行するマシンは、以下のアドレスに HTTP(S) リクエストを送信できる必要があります。

| ドメイン | ポート | 用途 |
|---|---|---|
| スキャン対象のドメイン | 80, 443\* | スキャンする Web アプリケーションまたはコードベースをホストしているドメイン。 |
| 任意の、または特定のアセットドメイン | 80, 443 | 任意ですが推奨: DAST または SAST の実行中に、外部でホストされている JavaScript ファイルやアセットを Syhunt が分析できるようになります。 |
| `syhunt.fra1.cdn.digitaloceanspaces.com` | 443 | 必須: インストールおよび自動更新用のアセット。 |
| `www.syhunt.net` | 80, 443 | 必須: HTML/PDF レポート用のアセット、更新通知、自動更新など。 |
| `signal.syhunt.net` | 80, 443 | DAST 実行中に OAST を行うために必須（重要）。 |
| `fonts.googleapis.com` | 80, 443 | 必須: HTML/PDF レポート用のフォント。 |
| `www.google.com` | 443 | 必須: HTML/PDF レポート用の Google JSAPI。 |
| `www.gstatic.com` | 443 | 必須: HTML/PDF レポート用の Google JSAPI。 |

\* 対象が標準以外のポート（8080 など）を使用している場合や、SSH などのプロトコルで Git に接続する場合は、それらのポートも許可してください。

> [!WARNING]
> パーソナルファイアウォールを使用している場合は、Syhunt がインターネットへの外向き接続を行えるよう許可してください。

<a id="finishinstall"></a>

Linux と macOS では、セットアップは Java インストーラーです。[セットアップの実行](install-linux.md#finishinstall)を参照してください。

<a id="update"></a>

## Syhunt の更新

アップデートは Syhunt の Web サイトからダウンロードしてインストールできます。Syhunt Hybrid 6.8.4 以降では、新しいリリースが Launcher とレポートでも告知されます。

Linux と macOS では、`scanupdate` を実行して更新を確認します。利用可能な更新がある場合、Syhunt はダウンロードしてインストールするかどうかを確認します。`scanupdate auto` を実行すると、確認なしで利用可能な更新をインストールします。

Windows で Syhunt Community CLI を更新する場合を除き、新しいバージョンをインストールする前に Syhunt をアンインストールする必要はありません。

<a id="uninstall"></a>

## Syhunt のアンインストール

**Windows:** スタートメニューのアンインストール用ショートカット（*Syhunt Hybrid* または *Syhunt Community* フォルダー内）を使用するか、**コントロールパネル → プログラムと機能**から Syhunt を削除します。

**Linux と macOS:** Syhunt がインストールされているフォルダーに移動し、次を実行します。

```
java -jar Uninstall.jar
```
