# コマンドライン (CLI)

> **対象:** Syhunt Hybrid 7.2

**目次**

- [はじめに](#intro)
- [動的スキャン](#cli_dynamic_begin)
- [API スキャン](#cli_api_begin)
- [ソースコードスキャン](#cli_code_begin)
- [フォレンジックスキャン](#cli_forensic)
- [合否条件](#pfcond)
- [増分スキャンのモード](#incremental)
- [レポートの形式、テンプレート、言語](#report)
- [Syhunt の設定項目の変更](#cli_prefs)
- [課題管理システムの使用](#cli_trackers)
- [Syhunt の更新](#cli_update)

<a id="intro"></a>

## はじめに

このガイドでは、コマンドラインからスキャンを実行し、脆弱性レポートを生成する方法を説明します。

コマンドラインツールは Syhunt のインストールフォルダーにあります。このフォルダーは OS とエディションによって異なります。

| OS | 既定の場所 |
|---|---|
| Windows | `C:\Program Files\Syhunt Hybrid\`<br>`C:\Program Files (x86)\Syhunt Hybrid\`<br>`C:\Program Files\Syhunt Community` |
| Linux | `/home/<user>/syhunt-hybrid/carbon/`<br>`/home/<user>/syhunt-community/carbon/` |
| macOS | `/Applications/Syhunt Hybrid/carbon`<br>`/Applications/Syhunt Community/carbon` |

| ツール | 用途 |
|---|---|
| `scanurl` | 動的 (DAST) スキャンと API スキャン |
| `scancode` | ソースコードスキャン (SAST/MAST) |
| `scanlog` | フォレンジックログ分析 |
| `scancore` | 設定項目、トラッカー、メンテナンス用コマンド |
| `scanupdate` | 更新（Linux および macOS） |

以下のコマンドを実行する前に、インストールフォルダーでターミナルまたはコマンドプロンプトを開いてください。

<a id="cli_dynamic_begin"></a>

## 動的スキャン

```
scanurl <starturl> -hm:<huntmethod>
```

例:

```
scanurl http://www.somehost.com -hm:appscan
```

`-nr` を指定しない限り、`scanurl` はレポートを自動的に生成して保存します。

<a id="cli_dynamic_parameters"></a>

### `scanurl` のパラメーター

すべてのパラメーターは任意です。

| パラメーター | 説明 | 既定値 |
|---|---|---|
| `-sn:<name>` | セッション名。一意である必要があります。省略した場合は一意の ID が生成されます。 | 生成された ID |
| `-hm:<name>` | 使用する[スキャン方式](../scanning/hunt-methods.md)。 | `appscan` |
| `-emu:<mode>` | ブラウザーのエミュレーションモード: `chrome`、`edge`、`firefox`、`msie`、`safari`。 | `chrome` |
| `-srcdir:<dir>` | ハイブリッドスキャンの対象コードフォルダー（例: `"C:\www\docs\"`、`/home/user/www/`）。 | |
| `-tk:<tracker>` | スキャン後に脆弱性をトラッカーに送信します。`-pfcond` と組み合わせることができます。 | |
| `-tk2:<tracker>`、`-tk3:<tracker>` | 上記と同様の追加のトラッカー。 | |
| `-nr` | スキャン後にレポートを生成しません。 | |
| `-or` | 生成後にレポートを開きます。 | |
| `-rout:<filename>` | レポートのファイル名。拡張子によって[形式](#repfmt)が決まります。 | `Report_<session>.html` |
| `-rtpl:<name>` | [レポートテンプレート](#reptemplates)。 | `Standard` |
| `-xout:<filename>` | エクスポートのファイル名。拡張子によって[形式](#repfmt)が決まります。 | `Export_<session>.xml` |
| `-xout2:<filename>` | 2 つ目のエクスポートファイル。 | `Export_<session>.xml` |
| `-pfcond:<condition>` | 報告する[合否条件](#pfcond)。 | |
| `-nv` | 出力の詳細度を下げます（エラーと基本情報は引き続き出力されます）。 | |
| `-inc:<mode>` | [増分スキャンのモード](#incremental)。 | `targetpref` |
| `-inctag:<name>` | 増分スキャンのデータをタグの下に保存します。 | |
| `-mnl:<n>` | サーバーあたりの最大リンク数。 | `10000` |
| `-mnr:<n>` | 最大再試行回数。 | `2` |
| `-tmo:<ms>` | リクエストのタイムアウト（ミリ秒）。 | `8000` |
| `-tml:<time>` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。 | 無制限 |
| `-ver:<v>` | HTTP のバージョン。 | `1.1` |
| `-nofris` | 開始 URL で別ドメインへのリダイレクトが発生しても、自動的にはたどりません。 | |
| `-nodos` | サービス拒否 (DoS) テストを無効にします。 | |
| `-nojs` | JavaScript のエミュレーションと実行を無効にします。 | |
| `-atype:<type>` | 認証の種類: `Basic`、`Form`、`Manual`。 | |
| `-auser:<username>` | 認証用のユーザー名。 | |
| `-apass:<password>` | 認証用のパスワード。 | |
| `-about` | バージョン情報を表示します。 | |
| `-help`（または `/?`） | 利用可能なパラメーターを一覧表示します。 | |

### IPv6 アドレスのスキャン

IPv6 アドレスは角かっこで囲みます。例: `http://[2001:4860:0:2001::68]/index.php`。

<a id="cli_dynamic_end"></a>
<a id="cli_api_begin"></a>

## API スキャン

API スキャンにも `scanurl` を使用します。唯一の違いは、開始 URL の代わりに **API 仕様**の URL を渡すことです。API 自体の URL を渡すと、Syhunt は API のマッピング、スキーマ検証、API 固有のテストを行わない、従来の動的スキャンを実行します。

たとえば、仕様が `https://example.com/openapi.json` にあり、`https://api.example.com` の API を記述している場合は次のようになります。

```
scanurl https://example.com/openapi.json -hm:appscan   # correct: API scan
scanurl https://api.example.com                        # wrong: runs a traditional DAST scan
```

`scanurl` は API スキャンでも同じ[オプションのパラメーター](#cli_dynamic_parameters)を受け付けます。詳細については [Web API スキャン](../scanning/api-scanning.md)を参照してください。

<a id="cli_api_end"></a>
<a id="cli_code_begin"></a>

## ソースコードスキャン

```
scancode <target> -hm:<huntmethod>
```

例:

```bat
:: Git repositories
scancode git://sub.domain.com/repo.git
scancode https://github.com/user/repo.git -rb:master

:: Local paths
scancode /source/www/
scancode c:\source\www\
scancode c:\source\www\file.php
scancode c:\mobile\myapp.apk
scancode "c:\source code\www\"
```

<a id="cli_code_windows"></a>

Azure DevOps / TFS のリポジトリ:

```bat
scancode https://dev.azure.com/user/project
scancode https://myserver/tfs/project
scancode collection:https://dev.azure.com/user$/project
```

`-nr` を指定しない限り、`scancode` はレポートを自動的に生成して保存します。

### `scancode` のパラメーター

すべてのパラメーターは任意です。

| パラメーター | 説明 | 既定値 |
|---|---|---|
| `-sn:<name>` | セッション名。一意である必要があります。省略した場合は一意の ID が生成されます。 | 生成された ID |
| `-hm:<name>` | 使用する[スキャン方式](../scanning/hunt-methods.md)。 | `appscan` |
| `-rb:<branch>` | Git リポジトリのブランチ。 | |
| `-tfsv:<version>` | TFS のバージョン。 | `default` |
| `-tk:<tracker>` | スキャン後に脆弱性をトラッカーに送信します。`-pfcond` と組み合わせることができます。 | |
| `-tk2:<tracker>`、`-tk3:<tracker>` | 上記と同様の追加のトラッカー。 | |
| `-nr` | スキャン後にレポートを生成しません。 | |
| `-or` | 生成後にレポートを開きます。 | |
| `-rout:<filename>` | レポートのファイル名。拡張子によって[形式](#repfmt)が決まります。 | `Report_<session>.html` |
| `-rtpl:<name>` | [レポートテンプレート](#reptemplates)。 | `Standard` |
| `-xout:<filename>` | エクスポートのファイル名。拡張子によって[形式](#repfmt)が決まります。 | `Export_<session>.xml` |
| `-xout2:<filename>` | 2 つ目のエクスポートファイル。 | `Export_<session>.xml` |
| `-pfcond:<condition>` | 報告する[合否条件](#pfcond)。 | |
| `-nv` | 出力の詳細度を下げます（エラーと基本情報は引き続き出力されます）。 | |
| `-inc:<mode>` | [増分スキャンのモード](#incremental)。 | `targetpref` |
| `-inctag:<name>` | 増分スキャンのデータをタグの下に保存します。 | |
| `-excp:<paths>` | 分析から除外するパス（例: `-excp:/path/*,/path2/*`）。 | |
| `-refurl:<url>` | コードに関連付けられた URL（参照用のみ）。 | |
| `-noifa` | 入力フィルタリングの分析を無効にします。 | |
| `-tml:<time>` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。 | 無制限 |
| `-about` | バージョン情報を表示します。 | |
| `-help`（または `/?`） | 利用可能なパラメーターを一覧表示します。 | |

<a id="cli_code_end"></a>
<a id="cli_forensic"></a>

## フォレンジックスキャン

フォレンジックログ分析は `scanlog` で実行します。Syhunt Hybrid 7.2 では、Syhunt Forensic を実行する方法はこれだけです。[フォレンジックログ分析](../scanning/forensic-log-analysis.md)を参照してください。パラメーターの一覧を表示するには、`scanlog -help` を実行します。
<a id="pfcond"></a>

## 合否条件

`-pfcond` パラメーターを使用して、`scanurl` または `scancode` に合否条件を渡します。

<a id="pfcondbegin"></a>

| 条件 | 失敗となる場合 |
|---|---|
| `high` または `fail-if:risk=high` | 高 (High) リスクの脆弱性または脅威が見つかった場合。 |
| `medium` または `fail-if:risk=mediumup` | 中 (Medium) または高 (High) リスクの脆弱性または脅威が見つかった場合。 |
| `low` または `fail-if:risk=lowup` | 低 (Low)、中 (Medium)、または高 (High) リスクの脆弱性または脅威が見つかった場合。 |

<a id="pfcondend"></a>
<a id="incremental"></a>

## 増分スキャンのモード

| モード | 説明 |
|---|---|
| `auto` | 増分スキャンのキャッシュを自動的に管理します（推奨）。 |
| `disabled` | 増分スキャンのキャッシュを無効にします。スキャンに 3〜4 倍の時間がかかります。 |
| `forced` | 常に増分スキャンを使用します。このモードを使用する場合は、月に 1 回程度、強制しない通常のスキャンも実行してください。 |
| `targetpref` | ターゲットの設定で指定されたモードを使用します。 |

増分スキャンのキャッシュをリセットするには、`scancore -runcmd:clearinc` を実行します。

<a id="report"></a>

## レポートの形式、テンプレート、言語

<a id="replanguages"></a>

### 言語

| コード | 言語 |
|---|---|
| `EN` | 英語 |
| `DE` | ドイツ語 |
| `ES` | スペイン語 |
| `FR` | フランス語 |
| `IT` | イタリア語 |
| `JP` | 日本語 |
| `KR` | 韓国語 |
| `PT` | ポルトガル語 |

レポートの言語を設定するには、次を実行します。

```
scancore -prefset:hybrid.report.defaultlanguage -v:EN
```

インターフェースから設定することもできます: ![](../../images/menu.png) **Menu → Preferences → Other Hybrid Preferences**。

<a id="repfmt"></a>

### 形式

出力形式は、`-rout` または `-xout` に渡すファイルの拡張子によって決まります。

| 拡張子 | 形式 |
|---|---|
| `.html` | HTML レポート |
| `.pdf` | PDF レポート |
| `.xml` | XML エクスポート |
| `.json` | JSON 形式の脆弱性エクスポート |
| `.csv` | CSV（カンマ区切り値） |
| `.mse.csv` | Microsoft Excel 用の CSV |
| `.txt` | テキストレポート |

<a id="reptemplates"></a>

### テンプレート

| テンプレート | 内容 |
|---|---|
| `Standard` | 低リスクから高リスクまでの脆弱性情報。 |
| `Comparison` | Standard の内容に加え、スキャン間での脆弱性の推移。 |
| `Compliance` | OWASP Top 10、CWE/SANS Top 25 (2019)、PCI DSS 3.2.1 への準拠に関する情報。 |
| `Mobile` | OWASP Mobile Top 10、CWE/SANS Top 25 (2019)、PCI DSS 3.2.1 への準拠に関する情報。 |
| `Complete` | Standard の内容に加え、比較、コンプライアンス、リクエスト/レスポンス、カバレッジの詳細。 |

<a id="huntmethods_begin"></a>

利用可能なスキャン方式と CLI での名前については、[スキャン方式](../scanning/hunt-methods.md)を参照してください。

<a id="cli_prefs"></a>

## Syhunt の設定項目の変更

Syhunt 6.9.6.3 以降では、`scancore -prefset` を使用して、Syhunt の[永続的な設定項目](../reference/preferences.md)をグローバルまたは特定のターゲットに対して変更できます。任意の設定項目の現在の値を表示するには、`-prefprint` を使用します。

<a id="cli_prefs_exbegin"></a>

```lua
-- Example 1: set the logo shown in new reports
scancore -prefset:hybrid.report.company.logo.urldark -v:https://www.mydomain.com/mylogo.png

-- Example 2: print the current report logo URL
scancore -prefprint:hybrid.report.company.logo.urldark

-- Example 3: set Basic authentication for a specific site
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.type -v:Basic
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.username -v:myuser
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.password -vsecret

-- Example 4: enable or disable the preferences of a specific site
scancore -tg:http://127.0.0.1 -prefset:enabled -v:true
scancore -tg:http://127.0.0.1 -prefset:enabled -v:false

-- Example 5: set a value from a list file
scancore -tg:http://127.0.0.1 -prefset:dynamic.lists.cookies -fromfile:mycookies.lst
```

<a id="cli_prefs_exend"></a>

設定項目 ID の一覧については、[設定項目](../reference/preferences.md)を参照してください。

### すべての設定項目の消去

```lua
-- Clear global preferences
scancore -runcmd:clearpref
-- Clear the preferences of all sites
scancore -runcmd:clearsite
```

<a id="cli_trackers"></a>

## 課題管理システムの使用

Syhunt 6.9.6.3 以降では、`scancore -tracker` を使用して、コマンドラインから[課題管理システム](issue-trackers.md)を追加、管理、使用できます。

<a id="clitrackerexbegin"></a>

```lua
-- Example 1: add a GitHub tracker
scancore -tracker:add
-- Enter the type (GitHub) and a name for the tracker, then press Enter.
-- Configure it:
scancore -tracker:set to:mytrackername -key:project.name -v:owner/repo
scancore -tracker:set to:mytrackername -key:auth.token.encrypted -vsecret

-- Example 2: add an email tracker
scancore -tracker:add
-- Enter the type (Email) and a name for the tracker, then press Enter.
scancore -tracker:set to:myemailtracker -key:message.from -v:robot@yourdomain.com
scancore -tracker:set to:myemailtracker -key:message.tolist -v:security@yourdomain.com,team@yourdomain.com
scancore -tracker:set to:myemailtracker -key:auth.targethost -v:smtp.yourdomain.com
scancore -tracker:set to:myemailtracker -key:smtp.targetport -v:587
scancore -tracker:set to:myemailtracker -key:auth.username -v:myusername
scancore -tracker:set to:myemailtracker -key:auth.password -vsecret

-- Example 3: test a tracker
scancore -tracker:send -tid:TEST -to:mytrackername -note:"My comment"

-- Example 4: send a vulnerability from a report to a tracker
-- 1596281007-7-4771 is the vulnerability's track ID, taken from the report.
scancore -tracker:send -tid:1596281007-7-4771 -to:mytrackername -note:"My comment"

-- Example 5: list trackers
scancore -tracker:list

-- Example 6: delete a tracker
scancore -tracker:del to:mytrackername
```

<a id="clitrackerexend"></a>

トラッカーの設定項目 ID の一覧については、[設定項目: トラッカー](../reference/preferences.md#prefs_tracker)を参照してください。

<a id="cli_trackers_send"></a>

### スキャン後のトラッカーへの脆弱性の送信

`scanurl` または `scancode` に `-tk` を指定すると、検出された脆弱性の概要をトラッカーに送信できます。

```lua
-- Example 1: use an existing tracker
scanurl mydomain -tk:trackername

-- Example 2: send only if high-severity vulnerabilities are found
scanurl mydomain -tk:trackername -pfcond:fail-if:risk=high

-- Example 3: define the tracker on the fly
scanurl mydomain -tk:"?app=github###project=user/repo###token=ghp_etc"
```

> [!NOTE]
> `-tk` でトラッカーの設定項目を渡す場合は、[名前の短縮形](issue-trackers.md#shortnames)を使用してください。

### すべてのトラッカーの削除

```
scancore -runcmd:cleartrack
```

<a id="cli_update"></a>

## Syhunt の更新

Linux と macOS では、`scanupdate` を実行して更新を確認します。利用可能な更新がある場合、Syhunt はダウンロードしてインストールするかどうかを確認します。確認なしでインストールするには、`scanupdate auto` を実行します。

Windows では、Syhunt の Web サイトから更新をダウンロードしてインストールします。
