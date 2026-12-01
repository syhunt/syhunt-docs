# GitHub

> **対象:** Syhunt Hybrid 7.2

**目次**

- [はじめに](#intro)
- [Syhunt ランナーの有効化](#activation)
- [ワークフローへの Syhunt の追加](#addyml)
- [スキャン関数と合否条件](#dast)
- [GitHub Issues への脆弱性の送信](#submitissues)

<a id="intro"></a>

## はじめに

GitHub Actions のワークフローから Syhunt のスキャンを開始して、Syhunt Dynamic、Syhunt Code、Syhunt Mobile を継続的デリバリーのパイプラインに組み込むことができます。また、Syhunt で GitHub を課題管理システムとして設定すると、脆弱性をプロジェクトの Issues に送信できます。

次のワークフローは、リポジトリのソースコードをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合はジョブを失敗させ、PDF の脆弱性レポートをジョブのアーティファクトに添付します。

```yaml
name: syhunt test
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: [self-hosted, Windows, X64]
    steps:
      - uses: actions/checkout@v2
      - run: Start-CodeScan -pfcond 'medium' -output 'report.pdf'
      - name: 'Syhunt Report'
        uses: actions/upload-artifact@v2
        if: failure()
        with:
          name: syhunt-report
          path: report.pdf
          if-no-files-found: error
```

<a id="activation"></a>

## Syhunt ランナーの有効化

Syhunt ランナーは、スキャンのリクエストを受け取り、スキャンを実行して、結果を GitHub に返すセルフホスト型の GitHub Actions ランナーです。

> [!IMPORTANT]
> セキュリティとパフォーマンスのため、ランナーは別の仮想マシンまたは専用の物理マシンにインストールしてください。

1. 既定の設定で [Git for Windows](https://gitforwindows.org/) をインストールします。
2. 既定の設定で Syhunt Hybrid (`syhunt-hybrid-<version>.exe`) をインストールします。
3. GitHub でリポジトリのメインページを開き、次の操作を行います。
   1. **Settings** をクリックします。
   2. 左サイドバーで **Actions** をクリックし、続いて **Runners** をクリックします。
   3. **New self-hosted runner** をクリックします。
   4. オペレーティングシステムとして **Windows**、アーキテクチャとして **x64** を選択します。

   GitHub に、ランナーアプリケーションをダウンロードしてマシンにインストールする手順が表示されます。
4. その手順に従って、リポジトリのトークンでランナーを登録します。`config.cmd` を実行したら、次の操作を行います。
   1. **Enter** を押して、ランナーを Default グループに追加します。
   2. ランナーの名前（例: `syhunt`）を入力します。
   3. ランナーのラベル（例: `syhunt`）を入力します。
   4. **√ Runner successfully added** と **√ Runner connection is good** というメッセージが表示されれば成功です。
   5. **Enter** を押して、作業フォルダーを `_work` のままにします。
   6. ランナーを Windows サービスとして実行するかどうかを選択します。
5. `run.cmd` を実行します。次のように表示されます。
   ```
   √ Connected to GitHub
   2022-02-04 19:50:21Z: Listening for Jobs
   ```

これで、GitHub Actions のワークフローから Syhunt を呼び出せるようになりました。

> [!NOTE]
> GitHub は、30 日以上 GitHub Actions に接続していないセルフホストランナーを自動的に削除します。また、各ワークフローの実行は 72 時間に制限されており、上限に達した実行はキャンセルされます。

<a id="addyml"></a>

## ワークフローへの Syhunt の追加

リポジトリにまだワークフローファイルがない場合は、`.github/workflows/syhunt.yml` などのファイルを作成します。

**SAST の例:** リポジトリのソースコードをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合はジョブを失敗させ、PDF レポートをジョブのアーティファクトに添付します。

```yaml
name: syhunt test
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: [self-hosted, Windows, X64]
    steps:
      - uses: actions/checkout@v2
      - run: Start-CodeScan -pfcond 'medium' -output 'report.pdf'
      - name: 'Syhunt Report'
        uses: actions/upload-artifact@v2
        if: failure()
        with:
          name: syhunt-report
          path: report.pdf
          if-no-files-found: error
```

**DAST の例:** デプロイ後に稼働中の Web アプリケーションをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合はジョブを失敗させ、PDF レポートをジョブのアーティファクトに添付します。

```yaml
name: syhunt test
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: [self-hosted, Windows, X64]
    steps:
      - uses: actions/checkout@v2
      - run: Start-DynamicScan -target 'www.productionurl.com' -pfcond 'medium' -output 'report.pdf'
      - name: 'Syhunt Report'
        uses: actions/upload-artifact@v2
        if: failure()
        with:
          name: syhunt-report
          path: report.pdf
          if-no-files-found: error
```

<a id="dast"></a>
<a id="sast"></a>
<a id="passfail"></a>

## スキャン関数と合否条件

ワークフローのステップでは、Syhunt の PowerShell 関数を呼び出します。すべてのパラメーターとその他の例については、PowerShell ガイドを参照してください。

- [`Start-DynamicScan`](powershell.md#dynamicscan)
- [`Start-CodeScan`](powershell.md#codescan)
- [その他の例](powershell.md#examples)
- [合否条件](powershell.md#pfcond)

![](../../images/integrations_glpassfail.png)

<a id="submitissues"></a>

## GitHub Issues への脆弱性の送信

GitHub の課題管理システムを設定すると、ワンクリックで脆弱性をプロジェクトに送信できます。

![](../../images/tracker_github.png)

トラッカーの設定方法については[課題管理システム: GitHub](issue-trackers.md#tracker_github) を、検出結果の送信方法については[課題管理システムへの脆弱性の送信](issue-trackers.md#tracker_submit)を参照してください。
