# PowerShell

> **対象:** Syhunt Hybrid 6.9.17

PowerShell スクリプトから Syhunt のスキャンを実行できるため、Syhunt Dynamic、Syhunt Code、Syhunt Mobile を継続的デリバリーのパイプラインやその他の自動化処理に簡単に組み込めます。Syhunt Hybrid のインストーラーは Windows に **Syhunt PowerShell モジュール**を追加します。このモジュールには、スキャンの開始、レポートと結果の取得、合否テストを行うための関数が含まれています。

![](../../images/integrations_powershell.png)

## スクリプトへの Syhunt の追加

PowerShell スクリプトの適切な位置に、次のようなコードを挿入します。

<a id="examples"></a>

```powershell
# SAST: scan the current directory/repository
Start-CodeScan -pfcond "medium"

# SAST: scan a remote repository
$MyProject = @{
  target = 'https://github.com/syhunt/vulnphp.git';
  branch = 'main';
  pfcond = 'medium';
  output = 'report.pdf'
}
Start-CodeScan @MyProject

# DAST: scan a URL
$MyWebsite = @{
  target = 'https://www.somewebsite.com';
  pfcond = 'medium';
  output = 'report.pdf'
}
Start-DynamicScan @MyWebsite
```

<a id="examplesend"></a>
<a id="dynamicscan"></a>

## `Start-DynamicScan`

Syhunt Dynamic のスキャンを開始します。

| パラメーター | 説明 |
|---|---|
| `target` **（必須）** | スキャンする URL（例: `http://www.somesite.com`）。 |
| `huntmethod` | 使用する[スキャン方式](../scanning/hunt-methods.md)。省略した場合は既定の方式が使用されます。 |
| `pfcond` | 条件を満たした場合に、スクリプトを失敗コードで終了させます。[合否条件](#pfcond)を参照してください。 |
| `tracker` | 検出された脆弱性の概要を受け取る、既存のトラッカーの名前、またはその場で定義したトラッカー。[例](issue-trackers.md#tracker_submit)を参照してください。 |
| `output` | 出力ファイル名（例: `report.pdf`、`report.html`）。 |
| `outputex` | 2 つ目の出力ファイル名（例: `export.json`）。 |
| `verbmode` | 既定は `$false`。`$true` に設定すると、詳細な出力（エラーと基本情報以外も含む）が表示されます。 |
| `genrep` | 既定は `$true`。`$false` に設定すると、出力ファイルを生成しません。 |
| `redirIO` | 既定は `$true`。`$false` に設定すると、スキャナーの入出力をコンソールにリダイレクトしなくなります。 |
| `timelimit` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。上限に達するとスキャンは中止されます。既定では無制限です。 |

`output` と `outputex` には、Syhunt が対応するすべての出力形式を指定できます。フルパスを指定しない限り、ファイルは現在の作業ディレクトリに保存されます。

```powershell
# Example 1: one line
Start-DynamicScan -target 'https://www.somewebsite.com' -pfcond 'fail-if:risk=mediumup'

# Example 2: parameters in a hashtable
$MyWebsite = @{
  target = 'https://www.somewebsite.com';
  pfcond = 'medium';
  output = 'report.pdf'
}
Start-DynamicScan @MyWebsite
```

<a id="dynamicscanend"></a>
<a id="codescan"></a>

## `Start-CodeScan`

Syhunt Code のスキャンを開始します。すべてのパラメーターは任意です。

| パラメーター | 説明 |
|---|---|
| `target` | リポジトリの URL、またはローカルのソースコードフォルダーやファイル。省略した場合は、現在の作業ディレクトリがスキャンされます。 |
| `branch` | スキャンするブランチ。省略した場合は、Git クライアントが既定のブランチを取得します。 |
| `huntmethod` | 使用する[スキャン方式](../scanning/hunt-methods.md)。省略した場合は既定の方式が使用されます。 |
| `pfcond` | 条件を満たした場合に、スクリプトを失敗コードで終了させます。[合否条件](#pfcond)を参照してください。 |
| `tracker` | 検出された脆弱性の概要を受け取る、既存のトラッカーの名前、またはその場で定義したトラッカー。[例](issue-trackers.md#tracker_submit)を参照してください。 |
| `output` | 出力ファイル名（例: `report.pdf`、`report.html`）。 |
| `outputex` | 2 つ目の出力ファイル名（例: `export.json`）。 |
| `verbmode` | 既定は `$false`。`$true` に設定すると、詳細な出力が表示されます。 |
| `genrep` | 既定は `$true`。`$false` に設定すると、出力ファイルを生成しません。 |
| `redirIO` | 既定は `$true`。`$false` に設定すると、スキャナーの入出力をコンソールにリダイレクトしなくなります。 |
| `timelimit` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。既定では無制限です。 |

```powershell
# Example 1: scan the current directory/repository
Start-CodeScan -pfcond "medium"

# Example 2: scan a remote Git repository
Start-CodeScan -target "https://github.com/someuser/somerepo.git" -huntmethod "normal" -pfcond "medium"

# Example 3: scan an Azure DevOps Services project
Start-CodeScan -target "https://dev.azure.com/user/projectname" -huntmethod "normal" -pfcond "medium"

# Example 4: scan a specific local folder
Start-CodeScan -target "C:\www\" -huntmethod "normal" -pfcond "medium"
```

<a id="codescanend"></a>
<a id="pfcond"></a>

## 合否条件

| 条件 | 失敗となる場合 |
|---|---|
| `high` または `fail-if:risk=high` | 高 (High) リスクの脆弱性または脅威が見つかった場合。 |
| `medium` または `fail-if:risk=mediumup` | 中 (Medium) または高 (High) リスクの脆弱性または脅威が見つかった場合。 |
| `low` または `fail-if:risk=lowup` | 低 (Low)、中 (Medium)、または高 (High) リスクの脆弱性または脅威が見つかった場合。 |

## トラブルシューティング

**"Script.ps1 cannot be loaded because running scripts is disabled on this system"**

管理者として PowerShell を起動し、スクリプトの実行を許可します。

```powershell
Set-ExecutionPolicy RemoteSigned
```

**"The term 'Start-CodeScan' is not recognized…"**

Syhunt モジュールが読み込まれていません。`Import-Module Syhunt` を実行してから、関数を再度呼び出してください。

<a id="autoload"></a>

## モジュールの自動読み込み

Windows 10 以降では、Syhunt モジュールは自動的に読み込まれます。

Windows 7 では、Syhunt の関数を呼び出す前に `Import-Module Syhunt` を実行するか、PowerShell プロファイルに追加して毎回読み込まれるようにします。

1. PowerShell プロファイルのフォルダーに移動します。既定のプロファイルは次のとおりです。
   ```
   C:\Documents and Settings\User\My Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
   ```
2. `Microsoft.PowerShell_profile.ps1` ファイルを作成します。
3. `Import-Module Syhunt` という行を追加してファイルを保存します。
