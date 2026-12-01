# 除外ルール

> **対象:** Syhunt Hybrid 7.2

除外ルールを使用すると、ルールに一致する脆弱性が報告されなくなります。より広範な検出結果を抑制する必要がある場合に、除外 ID（レポート内の各脆弱性エントリの末尾に記載）を補完するものです。除外ルールは次の場所に追加できます。

- ターゲットごと: ターゲットの除外リスト（[動的スキャン](dynamic-scanning.md#advanced_vulnignore)を参照）。
- リポジトリごと: `.vulnignore` ファイル（[ソースコードスキャン](code-scanning.md#advanced_vulnignore)を参照）。
- グローバル: すべてのスキャンが対象（下記の[グローバルルール](#global)を参照）。

## 構文

ルールは `rule:` で始まり、その後にカンマ区切りの `parameter=value` のペアが続きます。値にスペースやカンマが含まれる場合は、そのペアを二重引用符で囲みます。

### 例

| ルール | 効果 |
|---|---|
| `rule:path=*,checkid=C-1603659845-9557` | チェック ID が `C-1603659845-9557` のすべての脆弱性を無視します。 |
| `rule:path=*,name=XSS` | タイトルに "XSS" を含むすべての脆弱性を無視します。 |
| `rule:path=/demo/*,name=XSS` | タイトルに "XSS" を含み、パスが `/demo/` で始まる脆弱性を無視します。 |
| `rule:path=*,"name=Web Technology Disclosure"` | タイトルに "Web Technology Disclosure" を含むすべての脆弱性を無視します。 |
| `rule:path=/demo.php,lines=10` | *(SAST)* `/demo.php` の 10 行目の脆弱性を無視します。 |
| `rule:path=/demo.php,"lines=10,11"` | *(SAST)* `/demo.php` の 10 行目と 11 行目の脆弱性を無視します。 |

### パラメーター

| パラメーター | 照合の対象 |
|---|---|
| `path` **（必須）** | 影響を受けるパス。ワイルドカード `?` と `*` を使用できます。 |
| `checkid` | 脆弱性のチェック ID。 |
| `name` | 脆弱性のタイトル。 |
| `params` | 影響を受けるパラメーター。複数のパラメーターはカンマで区切ります。 |
| `risk` | 脆弱性のリスク: `low`、`medium`、`high`、`info`。 |
| `module` | 脆弱性を検出したモジュール: `dyn` または `code`。省略した場合、ルールは Dynamic と Code の両方の検出結果に適用されます。 |
| `lines` | 影響を受けるソースコードの行。複数の行はカンマで区切ります。 |
| `cve` | 脆弱性の CVE 参照に含まれる CVE ID。 |
| `cwe` | 脆弱性の CWE 参照に含まれる CWE 番号。 |

<a id="global"></a>

## グローバルルール

すべての動的スキャンまたはコードスキャンに適用されるルールを作成するには:

1. コネクター画面（![](../../images/menu.png) **Menu → Connectors**）を開き、`VULNIGNORE-DAST`（動的スキャン用）または `VULNIGNORE-SAST`（コードスキャン用）という名前の **List** タイプのコネクターを追加します。
2. 一覧でコネクターをクリックして、ルールを追加または編集します。
