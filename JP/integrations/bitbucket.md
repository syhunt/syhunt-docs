# Bitbucket

> **対象:** Syhunt Hybrid 7.2

**目次**

- [はじめに](#intro)
- [Syhunt ランナーの有効化](#activation)
- [パイプラインへの Syhunt の追加](#addyml)
- [スキャン関数と合否条件](#dast)
- [Bitbucket Issues](#submitissues)

<a id="intro"></a>

## はじめに

Bitbucket Pipelines のファイルから Syhunt のスキャンを開始して、Syhunt Dynamic、Syhunt Code、Syhunt Mobile を継続的デリバリーのパイプラインに組み込むことができます。ランナーは Windows と Linux の両方に対応しています。

次のパイプラインは、リポジトリのソースコードをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合はステップを失敗させ、脆弱性レポートをステップのアーティファクトに添付します。

**Windows ランナー:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - windows
        script:
          - Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf'
        artifacts:
          - report.pdf
```

**Linux ランナー:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - linux.shell
        script:
          - ${HOME}/syhunt-hybrid/carbon/scancode ${PWD} -pfcond:fail-if:risk=mediumup -rout:${PWD}/report.html
        artifacts:
          - report.html
```

<a id="activation"></a>

## Syhunt ランナーの有効化

Syhunt ランナーは、スキャンのリクエストを受け取り、スキャンを実行して、結果を Bitbucket に返すセルフホスト型の Bitbucket ランナーです。

> [!IMPORTANT]
> セキュリティとパフォーマンスのため、ランナーは別の仮想マシンまたは専用の物理マシンにインストールしてください。

1. 既定の設定で Git をインストールします。
   - **Windows:** [Git for Windows](https://gitforwindows.org/)。
   - **Linux:** お使いのディストリビューションのパッケージマネージャーから `git` パッケージ。
2. 既定の設定で Syhunt Hybrid をインストールします（Windows では `syhunt-hybrid-<version>.exe`、Linux では `syhunt-hybrid-<version>.jar`）。
3. コマンドプロンプトまたはターミナルで `java -version` を実行し、Java 22.0.2 以降がインストールされていることを確認します。インストールされていない場合は、[JDK 22 以降](https://www.oracle.com/java/technologies/downloads/)をインストールします。
4. Bitbucket でリポジトリを開き、次の操作を行います。
   1. 左サイドバーの **Repository settings** をクリックします。
   2. **Pipelines** までスクロールし、**Runners** をクリックします。
   3. **Add runner** をクリックします。**System and architecture** で **Windows (64-bit)** を選択します。Syhunt を Linux にインストールしている場合は **Linux Shell** を選択します。
   4. ランナーに名前（例: `Syhunt`）とラベル（例: `syhunt`）を付けて、**Next** をクリックします。

   Bitbucket に、ランナーアプリケーションをダウンロードしてマシンにインストールする手順が表示されます。
5. その手順に従ってランナーを有効化し、**Next** をクリックします。

これで、Bitbucket のパイプラインから Syhunt を呼び出せるようになりました。

<a id="addyml"></a>

## パイプラインへの Syhunt の追加

リポジトリにまだパイプラインファイルがない場合は、ルートに `bitbucket-pipelines.yml` を作成します。

### SAST

リポジトリのソースコードをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合はステップを失敗させ、レポートをステップのアーティファクトに添付します。

**Windows:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - windows
        script:
          - Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf'
        artifacts:
          - report.pdf
```

**Linux:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - linux.shell
        script:
          - ${HOME}/syhunt-hybrid/carbon/scancode ${PWD} -pfcond:fail-if:risk=mediumup -rout:${PWD}/report.html
        artifacts:
          - report.html
```

### DAST

デプロイ後に稼働中の Web アプリケーションをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合はステップを失敗させ、レポートをステップのアーティファクトに添付します。

**Windows:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - windows
        script:
          - Start-DynamicScan -target 'www.productionurl.com' -pfcond 'medium' -output 'report.pdf'
        artifacts:
          - report.pdf
```

**Linux:**

```yaml
pipelines:
  default:
    - step:
        runs-on:
          - self.hosted
          - linux.shell
        script:
          - ${HOME}/syhunt-hybrid/carbon/scanurl www.productionurl.com -pfcond:fail-if:risk=mediumup -rout:${PWD}/report.html
        artifacts:
          - report.html
```

<a id="dast"></a>
<a id="sast"></a>
<a id="passfail"></a>

## スキャン関数と合否条件

| | Windows ランナー | Linux ランナー |
|---|---|---|
| 動的スキャン | [`Start-DynamicScan`](powershell.md#dynamicscan) (PowerShell) | [`scanurl`](command-line.md#cli_dynamic_begin) |
| コードスキャン | [`Start-CodeScan`](powershell.md#codescan) (PowerShell) | [`scancode`](command-line.md#cli_code_begin) |
| 合否条件 | [PowerShell](powershell.md#pfcond) | [CLI](command-line.md#pfcond) |

Windows のその他の例は [PowerShell ガイド](powershell.md#examples)にあります。

![](../../images/integrations_glpassfail.png)

<a id="submitissues"></a>

## Bitbucket Issues

Bitbucket Pipelines との連携はすでに利用可能です。Bitbucket Issues との連携は今後のリリースで予定されています。
