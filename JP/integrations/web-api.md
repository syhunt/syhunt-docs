# Web API

> **対象:** Syhunt Hybrid 6.9.8.2

**目次**

- [はじめに](#wapi_intro_begin)
- [動的スキャンの開始](#wapi_dynamic_begin)
- [ソースコードスキャンの開始](#wapi_code_begin)
- [結果の取得](#wapi_getresults_begin)

<a id="wapi_intro_begin"></a>

## はじめに

Syhunt Hybrid Platinum には、動的スキャンとソースコードスキャンを開始し、スキャンセッションのステータス、レポート、ログを取得するためのシンプルな Web API が含まれています。リクエストは JSON 本文を持つ `POST` リクエストで、レスポンスは JSON です。ただし、レポートを要求した場合は XML または JSON で返されます。

同じ操作は Lua からも利用できます。[Lua API](lua-api.md) を参照してください。

### 始める前に

Syhunt API サーバーが動作しており、API キーを持っていることを確認してください。

- **Linux:** `scancore -apisignal:start` で API サーバーを起動し、`scancore -apikeygen` で API キーを生成します。
- **Windows:** Syhunt のインストールフォルダー（通常は `C:\Program Files\Syhunt Hybrid\`）で `Server` サブフォルダーを開き、`nginx` 実行ファイルをダブルクリックしてサーバーを起動します。API キーを取得するには、Syhunt Hybrid を起動して **Help → View Web API Key** を選択します。

  ![](../../images/hybrid_viewwebapikey.png)

次に `http://localhost:8017/` を開き、NGINX の既定のページが表示されることを確認します。API は次の場所で提供されます。

- `http://<hostname>:8017/syhunt/launch.lua`
- `http://<hostname>:8017/syhunt/results.lua`

これらのエンドポイントへのすべてのリクエストには、本文に有効な API キー (`apikey`) を含める必要があります。

<a id="wapi_dynamic_begin"></a>

## 動的スキャンの開始

**エンドポイント:** `POST /syhunt/launch.lua`

```json
{
  "sessionname": "Test",
  "starturl": "http://127.0.0.1",
  "huntmethod": "appscan",
  "reporttemplate": "Complete",
  "apikey": "YOUR_API_KEY"
}
```

| キー | 説明 |
|---|---|
| `starturl` **（必須）** | 対象の URL。 |
| `apikey` **（必須）** | Syhunt Web API キー（[始める前に](#wapi_intro_begin)を参照）。 |
| `sessionname` | 一意の英数字のセッション名。省略した場合はランダムな名前が生成されます。 |
| `huntmethod` | 有効な[スキャン方式](../scanning/hunt-methods.md)の名前。 |
| `reporttemplate` | レポートテンプレート: `Standard`、`Comparison`、`Compliance`、`Complete`。 |
| `reportgl` | `true` の場合、GitLab 形式の JSON 出力を返します。 |
| `timelimit` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。上限に達するとスキャンは中止されます。既定では無制限です。 |

**レスポンス:**

```json
{
  "huntmethod": "appscan",
  "pid": 5108,
  "result": true,
  "resultstr": "",
  "sessionname": "Test",
  "sessiontype": "dynamic"
}
```

<a id="launchresponse"></a>

| キー | 説明 |
|---|---|
| `pid` | 実行中のスキャンの一意のプロセス ID。 |
| `result` | スキャンが開始された場合は `true`、開始できなかった場合は `false`。 |
| `resultstr` | `result` が `false` の場合、エラーの説明。 |
| `sessionname` | スキャンのセッション名。指定しなかった場合は、生成された名前です。以降のリクエストで結果を取得する際に使用します。 |
| `sessiontype` | セッションの種類: `dynamic` または `code`。 |

<a id="wapi_code_begin"></a>

## ソースコードスキャンの開始

**エンドポイント:** `POST /syhunt/launch.lua`

ローカルフォルダー:

```json
{
  "sessionname": "Test",
  "sourcetarget": "P:\\Private\\MyWebApp\\",
  "huntmethod": "normal",
  "reporttemplate": "Complete",
  "apikey": "YOUR_API_KEY"
}
```

リポジトリの URL:

```json
{
  "sessionname": "Test",
  "sourcetarget": "https://github.com/drnic/php-helloworld.git",
  "sourcebranch": "master",
  "huntmethod": "normal",
  "reporttemplate": "Complete",
  "apikey": "YOUR_API_KEY"
}
```

| キー | 説明 |
|---|---|
| `sourcetarget` **（必須）** | ローカルフォルダーまたは Git の URL。 |
| `apikey` **（必須）** | Syhunt Web API キー。 |
| `sourcebranch` | スキャンするブランチ（リポジトリの URL の場合）。 |
| `sessionname`、`huntmethod`、`reporttemplate`、`reportgl`、`timelimit` | [動的スキャン](#wapi_dynamic_begin)と同じです。 |

**レスポンス:**

```json
{
  "huntmethod": "normal",
  "pid": 4476,
  "result": true,
  "resultstr": "",
  "sessionname": "Test2",
  "sessiontype": "code"
}
```

レスポンスのキーは[動的スキャン](#launchresponse)と同じです。

<a id="wapi_getresults_begin"></a>

## 結果の取得

結果のリクエストはすべて **`POST /syhunt/results.lua`** に送信し、次のキーを指定します。

| キー | 説明 |
|---|---|
| `sessionname` **（必須）** | 結果を取得するセッション。 |
| `resulttype` **（必須）** | `status`、`report_xml`、`report_json`、`session_log` のいずれか。 |
| `apikey` **（必須）** | Syhunt Web API キー。 |

### ステータス

```json
{
  "sessionname": "Test",
  "resulttype": "status",
  "apikey": "YOUR_API_KEY"
}
```

**レスポンス:**

```json
{
  "report_xml_available": true,
  "report_json_available": true,
  "session_log_available": true,
  "sessionname": "Test",
  "status": "Completed"
}
```

| キー | 説明 |
|---|---|
| `report_xml_available` | XML レポートが利用可能な場合は `true`。 |
| `report_json_available` | JSON レポートが利用可能な場合は `true`。 |
| `session_log_available` | スキャンログが利用可能な場合は `true`。 |
| `status` | セッションのステータス: `Scanning`、またはスキャン完了後は `Completed`。 |

### レポート

`report_xml` または `report_json` を要求します。

```json
{
  "sessionname": "Test",
  "resulttype": "report_xml",
  "apikey": "YOUR_API_KEY"
}
```

`report_xml` の場合、レスポンス本文は XML 形式のスキャンレポートです。

```xml
<?xml version="1.0"?>
<report>
  <report_title>Syhunt Scanner Report</report_title>
  <!-- ... -->
  <scanner_version>6.5.0.0</scanner_version>
</report>
```

### ログ

```json
{
  "sessionname": "Test",
  "resulttype": "session_log",
  "apikey": "YOUR_API_KEY"
}
```

レスポンス本文はプレーンテキストのスキャンログです。
