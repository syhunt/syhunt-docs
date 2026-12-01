# Lua API

> **対象:** Syhunt Hybrid 6.9.12

**目次**

- [はじめに](#lapi_intro_begin)
- [動的スキャンの開始](#lapi_dynamic_begin)
- [ソースコードスキャンの開始](#lapi_code_begin)
- [結果の取得](#lapi_getresults_begin)
- [レポートまたはエクスポートの生成](#lapi_genreport_begin)
- [セッションの詳細の取得](#lapi_getsessiondetails_begin)
- [レポートのメール送信](#lapi_emailreport_begin)
- [設定項目の更新](#lapi_prefupdate)
- [その他の関数](#lapi_extras)

<a id="lapi_intro_begin"></a>

## はじめに

Syhunt Hybrid Platinum には、動的スキャンとソースコードスキャンの開始、スキャンセッションのステータス・レポート・ログの取得などを行うためのシンプルな Lua API が含まれています。同じ操作は、[Web API](web-api.md) を介して HTTP からも利用できます。

### Syhunt ライブラリの読み込み

API を使用する前に、Syhunt ライブラリを読み込みます。

```lua
-- From a GUI app
require "SyMini"
-- From a console app
require "SyMini.Console"
```

<a id="lapi_dynamic_begin"></a>

## 動的スキャンの開始

```lua
local res = symini.scantask_launch({
  sessionname = "Test",
  starturl = "http://127.0.0.1",
  huntmethod = "appscan",
  reporttemplate = "Complete"
})
if res.result == true then
  print(res.sessionname)
end
```

<a id="lapi_dynlaunch_begin"></a>

| キー | 説明 |
|---|---|
| `starturl` **（必須）** | 対象の URL。 |
| `sessionname` | 一意の英数字のセッション名。省略した場合はランダムな名前が生成されます。 |
| `huntmethod` | 有効な[スキャン方式](../scanning/hunt-methods.md)の名前。 |
| `reporttemplate` | レポートテンプレート: `Standard`、`Comparison`、`Compliance`、`Complete`。 |
| `reportgl` | `true` の場合、GitLab 形式の JSON 出力を返します。 |
| `timelimit` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。上限に達するとスキャンは中止されます。既定では無制限です。 |

<a id="lapi_dynlaunch_end"></a>
<a id="lapi_dynlaunchret_begin"></a>

**戻り値のテーブル:**

| キー | 説明 |
|---|---|
| `pid` | 実行中のスキャンの一意のプロセス ID。 |
| `result` | スキャンが開始された場合は `true`、開始できなかった場合は `false`。 |
| `resultstr` | `result` が `false` の場合、エラーの説明。 |
| `sessionname` | スキャンのセッション名。指定しなかった場合は、生成された名前です。以降の呼び出しで結果を取得する際に使用します。 |
| `sessiontype` | セッションの種類: `dynamic` または `code`。 |

<a id="lapi_dynlaunchret_end"></a>
<a id="lapi_code_begin"></a>

## ソースコードスキャンの開始

```lua
-- Scan a local folder
local res = symini.scantask_launch({
  sessionname = "Test",
  sourcetarget = "P:\\Private\\MyWebApp\\",
  huntmethod = "normal",
  reporttemplate = "Complete"
})

-- Scan a repository URL
local res = symini.scantask_launch({
  sessionname = "Test",
  sourcetarget = "https://github.com/drnic/php-helloworld.git",
  sourcebranch = "master",
  huntmethod = "normal",
  reporttemplate = "Complete"
})

if res.result == true then
  print(res.sessionname)
end
```

<a id="lapi_codelaunch_begin"></a>

| キー | 説明 |
|---|---|
| `sourcetarget` **（必須）** | ローカルフォルダーまたは Git の URL。 |
| `sourcebranch` | スキャンするブランチ（リポジトリの URL の場合）。 |
| `sessionname`、`huntmethod`、`reporttemplate`、`reportgl`、`timelimit` | [動的スキャン](#lapi_dynlaunch_begin)と同じです。 |

<a id="lapi_codelaunch_end"></a>
<a id="lapi_codelaunchret_begin"></a>

戻り値のテーブルは[動的スキャン](#lapi_dynlaunchret_begin)と同じです。

<a id="lapi_codelaunchret_end"></a>
<a id="lapi_getresults_begin"></a>

## 結果の取得

### ステータス

```lua
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "status"
})
```

<a id="lapi_results_begin"></a>

| キー | 説明 |
|---|---|
| `sessionname` **（必須）** | 結果を取得するセッション。 |
| `resulttype` **（必須）** | `status`、`report_xml`、`report_json`、`session_log` のいずれか。 |

<a id="lapi_results_end"></a>
<a id="lapi_resultsret_begin"></a>

**戻り値のテーブル:**

| キー | 説明 |
|---|---|
| `report_xml_available` | XML レポートが利用可能な場合は `true`。 |
| `report_json_available` | JSON レポートが利用可能な場合は `true`。 |
| `session_log_available` | スキャンログが利用可能な場合は `true`。 |
| `status` | セッションのステータス: `Scanning`、またはスキャン完了後は `Completed`。 |

<a id="lapi_resultsret_end"></a>

### レポート

```lua
-- XML report
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "report_xml"
})

-- JSON report
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "report_json"
})
```

### ログ

```lua
local res = symini.scantask_getresults({
  sessionname = "Test",
  resulttype = "session_log"
})
```

スキャンログをテキストで返します。

<a id="lapi_genreport_begin"></a>

## レポートまたはエクスポートの生成

```lua
local res = symini.genreport({
  sessionname = 'mysessionname',
  outfilename = 'myreport.pdf',
  template = 'Standard'
})
```

| キー | 説明 |
|---|---|
| `sessionname` **（必須）** | レポートを作成するセッション。 |
| `outfilename` **（必須）** | レポートの出力ファイル名。拡張子によって[形式](command-line.md#repfmt)が決まります。 |
| `template` | [レポートテンプレート](command-line.md#reptemplates)。既定: `Standard`。 |
| `passfailcond` | [合否条件](command-line.md#pfcondbegin)。 |

**戻り値のテーブル:**

| キー | 説明 |
|---|---|
| `outfilename` | レポートの出力先のフルパス。 |
| `result` | レポートが生成された場合は `true`。 |
| `resultstr` | レポート生成のステータス。 |
| `passfail_result` | 合否条件を満たした（合格した）場合は `true`。 |
| `passfail_status` | 合否条件のステータス。 |
| `passfail_resultstr` | 合否の結果の理由。 |

<a id="lapi_getsessiondetails_begin"></a>

## セッションの詳細の取得

```lua
local res = symini.getsessiondetails('mysessionname')
```

**戻り値のテーブル:**

| キー | 説明 |
|---|---|
| `huntmethod` | スキャン方式。 |
| `datetime` | スキャンの日時。 |
| `duration` | スキャンの所要時間。 |
| `targets` | スキャンの対象。 |
| `targetdesc` | 対象の説明。 |
| `sourcedir` | 対象のソースコードフォルダー（ある場合）。 |
| `targetfile` | 対象のファイル（ある場合）。 |
| `targeturl` | 対象の URL（ある場合）。 |
| `vulncount` | 脆弱性の数。 |
| `attackcount` | 攻撃の数（Web サーバーログのスキャン）。 |
| `ports` | 対象のポート（ある場合）。 |
| `status` | セッションのステータス。 |
| `resultsdesc` | 結果の説明。 |
| `launcher` | セッションを開始したツールの名前。 |

<a id="lapi_emailreport_begin"></a>

## レポートのメール送信

```lua
local res = symini.emailreport({
  tracker = 'myemailtrackername',
  filename = 'myreport.pdf',
  subject = 'My Test Report'
})
```

| キー | 説明 |
|---|---|
| `tracker` **（必須）** | 設定済みの[メールトラッカー](command-line.md#cli_trackers)の名前。 |
| `filename` **（必須）** | 送信するレポートのフルパス。 |
| `subject` | メールの件名。既定: `Syhunt Scanner Report`。 |

**戻り値のテーブル:**

| キー | 説明 |
|---|---|
| `result` | メールが送信された場合は `true`。 |
| `resultstr` | ステータス（エラーメッセージを含む）。 |
| `resultdbg` | 処理のデバッグログ。 |

<a id="lapi_prefupdate"></a>

## 設定項目の更新

| 関数 | 説明 |
|---|---|
| `symini.prefs_set(key, value [, targeturl])` | 永続的な設定項目を、グローバルまたは対象ごとに設定します。 |
| `symini.prefs_get(key [, targeturl])` | 永続的な設定項目を、グローバルまたは対象ごとに取得します。 |

利用可能な設定項目 ID については、[設定項目](../reference/preferences.md)を参照してください。

```lua
-- Update a site preference
local res = symini.prefs_set('enabled', true, 'http://127.0.0.1')
-- Update a global preference
local res = symini.prefs_set('hybrid.report.company.logo.url', 'https://www.mydomain.com/mylogo.png')
if res.result == true then
  print('Preference updated.')
end
```

**戻り値のテーブル:**

| キー | 説明 |
|---|---|
| `result` | 処理が成功した場合は `true`。 |
| `resultstr` | ステータス（エラーメッセージを含む）。 |
| `value` | 設定項目の値（`prefs_get` のみ）。 |

<a id="lapi_extras"></a>

## その他の関数

| 関数 | 説明 |
|---|---|
| `symini.info.version` | Syhunt のバージョン。 |
| `symini.getsessionname()` | スキャンの開始に使用できるランダムなセッション名を返します。 |
| `symini.getsessioncomparison(sessionname1, sessionname2)` | 2 つのセッションの比較を返します。 |
| `symini.getsessionlist([maxdays])` | 過去のセッションの一覧を返します。 |
| `symini.runcmd(cmdname)` | コマンドを実行します（下記を参照）。 |

`symini.runcmd` で使用できるコマンド:

| コマンド | 効果 |
|---|---|
| `stop` | この Syhunt インストールで実行中のすべてのプロセスを停止します。 |
| `clearinc` | 増分スキャンのキャッシュを消去します。 |
| `clearpref` | グローバル設定を消去します。 |
| `clearsite` | サイト設定を消去します。 |
| `cleartrack` | すべての課題管理システム（トラッカー）を削除します。 |

オブジェクトベースの使用方法を含むその他の例は、[scantools リポジトリ](https://github.com/syhunt/scantools/tree/master/src)にあります。
