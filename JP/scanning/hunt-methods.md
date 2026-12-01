# スキャン方式 (Hunt Methods)

> **対象:** Syhunt Hybrid 7.0.11

*Hunt method*（スキャン方式）は、Syhunt が何を探し、どの程度積極的にテストするかを決定します。既定は **Application Scan** です。より範囲を絞ったスキャンや、より深いスキャンが必要な場合は別の方式を選択してください。

<a id="begin"></a>
<a id="huntmethods_begin"></a>
<a id="diffstart"></a>

## 比較

| スキャン方式 | CLI での名前 | 種類 | ブルートフォース | インジェクション | DoS | 長時間 |
|---|---|---|---|---|---|---|
| **Application Scan**（既定） | `appscan` | ▣ | Y | Y | Y | N |
| **Application Scan**（サーバーサイド重視） | `appscanss` | ▣ | Y | Y | Y | N |
| **Structure Brute Force** | `structbf` | ■ | Y（詳細） | N | N | Y（非常に長い） |
| **Old & Backup Files** | `fileold` | ■ | Y | N | N | Y |
| **Fault Injection** | `faultinj` | ▣ | N | Y | Y | N |
| **OWASP Top 10** | `top10` | ▣ | N | P (Top 10) | Y | N |
| **OWASP Mobile Top 10** | `top10mob` | □ | N | P (Mobile Top 10) | N | N |
| **CWE Top 25** | `top25cwe` | ▣ | N | P (Top 25) | Y | N |
| **OWASP PHP Top 5** | `top5php` | ▣ | N | P (Top 5) | N | N |
| **Cross-Site Scripting** | `xss` | ▣ | N | P (XSS) | N | N |
| **SQL Injection** | `sqlinj` | ▣ | N | P (SQL) | N | N |
| **File Inclusion** | `fileinc` | ▣ | N | P (FI) | N | N |
| **Unvalidated Redirects** | `unvredir` | ▣ | N | P (UR) | N | N |
| **Malware Content** | `malscan` | ▣ | P（マルウェア） | P（マルウェア） | N | N |
| **Passive** | `passive` | ▣ | N | N | N | N |
| **Spider Only** | `spider` | ■ | N | N | N | N |
| **Complete Scan** | `complete` | ▣ | Y | Y | Y | Y（非常に長い） |
| **Complete Scan, No DoS** | `compnodos` | ▣ | Y | Y | N | Y（非常に長い） |
| **Complete Scan, Paranoid** | `comppnoid` | ▣ | Y（詳細） | Y | Y | Y（非常に長い） |

**Y** = あり、**N** = なし、**P** = 部分的（記載のカテゴリに限定）。

<a id="type"></a>

**テストの種類**

- ▣ ハイブリッド（グレーボックス）: 動的とコード
- ■ 動的のみ（ブラックボックス）
- □ コードのみ（ホワイトボックス）

<a id="timecon"></a>

**長時間:** *Y* は、その方式が追加のチェックと攻撃のバリエーションを実行し、チェックの数がクロール中に見つかったディレクトリの数に応じて増えることを意味します。

<a id="diffend"></a>
<a id="descstart"></a>

## 各方式の説明

<a id="hmas"></a>

### Application Scan

独自開発の Web アプリケーション、Web サーバーソフトウェア、サードパーティ製コンポーネントの欠陥を発見します。サイトをクロールし、サイト構造とアプリケーションの両方を攻撃します。これには XSS、SQL インジェクション、ファイルインクルージョンなどのフォールトインジェクションテストが含まれます。

<a id="hmsbf"></a>

### Structure Brute Force

次の項目をチェックします。

- 一般的な脆弱なスクリプト
- 一般的なファイル
- カスタム（ユーザー定義）ファイル
- データベースの漏えい
- Web ベースのバックドア

チェックの数は、クロール中に見つかったディレクトリの数に応じて増えます。

<a id="hmfileold"></a>

### Old & Backup Files

マッピングされたサイト構造のすべての項目に対して、バックアップファイルや古いファイルの拡張子を試します。

<a id="hmtop10"></a>

### OWASP Top 10

OWASP Top 10 (2017) のリスクを対象にスキャンします。

1. A1: Injection
2. A2: Broken Authentication
3. A3: Sensitive Data Exposure
4. A4: XML External Entities (XXE)
5. A5: Broken Access Control
6. A6: Security Misconfiguration
7. A7: Cross-Site Scripting (XSS)
8. A8: Insecure Deserialization
9. A9: Using Components with Known Vulnerabilities
10. A10: Insufficient Logging & Monitoring

<a id="hmtop25"></a>

### CWE Top 25

[2019 CWE Top 25 Most Dangerous Software Errors](https://cwe.mitre.org/top25/archive/2019/2019_cwe_top25.html) を対象にスキャンします。

<a id="hmphptop5"></a>

### OWASP PHP Top 5

OWASP による PHP の脆弱性トップ 5 を対象にスキャンします。

1. リモートコマンド実行
2. クロスサイトスクリプティング (XSS)（DOM ベースの XSS を含む）
3. SQL インジェクション
4. PHP の設定ミス
5. ファイルシステムへの攻撃（ファイルインクルージョンを含む）

<a id="hmfi"></a>

### Fault Injection

フォールトインジェクションの脆弱性のみをスキャンします。インジェクションを伴わないチェックはすべて無効になり、SQL インジェクション、XSS、ファイルインクルージョンなどの欠陥に焦点を当てます。

<a id="hmxss"></a>

### Cross-Site Scripting (XSS)

DOM ベースの XSS を含む、XSS の脆弱性を対象にスキャンします。

<a id="hmsqli"></a>

### SQL Injection

SQL および NoSQL インジェクションの脆弱性を対象にスキャンします。

<a id="hmfileinc"></a>

### File Inclusion

ファイルインクルージョンとディレクトリトラバーサルの脆弱性を対象にスキャンします。

<a id="hmunvredir"></a>

### Unvalidated Redirects

未検証のリダイレクトの脆弱性を対象にスキャンします。

<a id="hmmalware"></a>

### Malware Content

次のような悪意のあるコンテンツを対象にスキャンします。

- Web バックドア
- 悪意のあるコンテンツ
- 隠されたデバッグパラメーター

<a id="hmpassive"></a>

### Passive

攻撃を一切行わずにサイト構造をマッピングし、次のような問題を報告します。

- クライアントサイド JavaScript の脆弱性
- フォームの弱点
- Web 技術の情報漏えい
- 安全でない HTTP ヘッダー
- 古く脆弱なサーバーソフトウェア
- 参照されている古く脆弱なスクリプト
- 不審な HTML コメント
- ソースコードの漏えい
- 配信されている悪意のあるコンテンツ

<a id="hmspider"></a>

### Spider Only

脆弱性や弱点のテストや報告を行わずに、サイト構造のマッピングのみを行います。

<a id="hmcmp"></a>

### Complete Scan

ヘッダー操作攻撃を含む、利用可能なすべてのバリエーションとペネトレーションテスト手法を使用して、あらゆる種類の Web アプリケーションの脆弱性をテストします。フォルダーやエントリポイントの多いサーバーでは長い時間がかかることがあります。

<a id="hmcnd"></a>

### Complete Scan, No DoS

Complete Scan と同じですが、サービス拒否 (DoS) テストが無効になっています。

<a id="hmcpn"></a>

### Complete Scan, Paranoid

Complete Scan に加えて、サイト構造の詳細なブルートフォースを行います。特に大規模なサイトでは非常に長い時間がかかることがあります。また、大文字と小文字を区別するサーバー向けに、各ファイル名のあらゆるバリエーション（すべて大文字、すべて小文字、先頭のみ大文字など）を試すトリプルチェックのブルートフォースも実行します。

<a id="descend"></a>
<a id="end"></a>
