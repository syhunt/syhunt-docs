# Azure DevOps

> **対象:** Syhunt Hybrid 7.2

バージョン 6.9.6 以降、Syhunt Community と Syhunt Hybrid は Azure DevOps Services、Azure DevOps Server、Team Foundation Server (TFS) に接続し、プロジェクトのソースコードに含まれるアプリケーションセキュリティの脆弱性と弱点をスキャンできます。

この機能は Windows のユーザーインターフェースと CLI から利用でき、オンプレミスとクラウドホストの両方のプロジェクト、および TFVC と Git の両方に対応しています。Syhunt は標準で Azure DevOps Services、Azure DevOps Server 2020 および 2019、TFS 2018〜2015 に対応しています。以下で説明するように、より古い TFS のバージョン（2013、2012、2010）に接続するよう設定することもできます。

<a id="tfstoolssuite"></a>

パイプラインの自動化については、[PowerShell との連携](powershell.md)も参照してください。

> [!NOTE]
> Syhunt Community と Hybrid の TFS サポートは、Microsoft MVP の Neno Loje 氏が開発したエクスポートツールを利用しています。このツールは[同氏の Web サイトから無料で入手](https://blogs.msmvps.com/vstsblog/)でき、開発者の許可を得て Syhunt に同梱されています。

<a id="languages"></a>

## 対応バージョン

| バージョン | 導入形態 |
|---|---|
| Azure DevOps Services 2021 | クラウド |
| Azure DevOps Server 2020 / 2019 | オンプレミス |
| Team Foundation Server 2018 / 2015 | オンプレミス |
| Team Foundation Server 2013 / 2012 / 2010 | オンプレミス\* |

\* TFS 2010〜2013 のプロジェクトをスキャンするには、Syhunt と同じマシンに Microsoft Visual Studio または Microsoft Team Explorer が必要です。

（TFVC だけでなく）Git リポジトリをスキャンするには、同じマシンに [Git for Windows](https://gitforwindows.org/) をインストールしてください。

## プロジェクト URL の形式

| リポジトリ | 対象の例 |
|---|---|
| Azure DevOps Services、TFVC | `https://dev.azure.com/user/projectname` |
| Azure DevOps Services、Git | `https://dev.azure.com/user/projectname/_git/projectname` |
| Azure DevOps Server | `https://myserver/tfs/projectname` |
| Azure DevOps Services / Server / TFS、コレクション指定 | `collection:https://dev.azure.com/user$/projectname` |

`collection:` 形式を使用すると、Syhunt は `https://dev.azure.com/user` のプロジェクトコレクションに接続し、サーバーパス `$/projectname` をスキャンします。

## ユーザーインターフェースからのスキャン

[ソースコードスキャン](../scanning/code-scanning.md#code_begin)で説明しているように、Syhunt Hybrid の Web UI（または Community の GUI）で **New Scan** をクリックし、**Project URL** を選択してプロジェクトの URL を入力します。これは Azure DevOps と TFS/TFVC のプロジェクト、および Azure DevOps でホストされている Git リポジトリで機能します。[スキャンスケジューラー](../scanning/scheduling.md)を使用して、プロジェクト URL のコードスキャンをスケジュールすることもできます。

![](../../images/codescan_projecturl_azure.png)

すでに認証済みでない限り、Syhunt は接続前に Azure DevOps の認証情報を求めます。

古い TFS サーバー（2010〜2013）に接続するには、**Advanced** タブでそのバージョンを選択します。前述のとおり、これには同じマシンに Visual Studio または Team Explorer が必要です。

## コマンドラインからのスキャン

```bat
scancode https://dev.azure.com/user/projectname
scancode https://myserver/tfs/projectname
scancode collection:https://dev.azure.com/user$/projectname
```

すでに認証済みでない限り、Syhunt は接続前に Azure DevOps の認証情報を求めます。

古い TFS サーバーの場合は、`-tfsv` でバージョンを指定します。

```bat
scancode https://myserver/tfs/projectname -tfsv:2013
scancode https://myserver/tfs/projectname -tfsv:2012
scancode https://myserver/tfs/projectname -tfsv:2010
```

その他の例については、[CLI ガイド](command-line.md#cli_code_windows)を参照してください。

## パイプラインとの連携

Azure DevOps のスキャンは、次の方法で自動化できます。

- **PowerShell**: [PowerShell ガイド](powershell.md)を参照してください。
- **CLI**: 上記および [CLI ガイド](command-line.md#cli_code_windows)を参照してください。
