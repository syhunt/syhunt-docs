# 設定項目

このページでは、[コマンドライン](../integrations/command-line.md#cli_prefs)から設定できる Syhunt Hybrid の主な設定項目を一覧で示します。設定項目には、**グローバル**（すべてのスキャンとターゲットに影響）と**サイト固有**（1 つの Web アプリケーションの URL に適用）があります。

> [!NOTE]
> 変更はすでに実行中のスキャンには影響せず、その後に開始したスキャンに適用されます。`scancore` で設定した設定項目は永続的で、今後のすべてのスキャンに影響します。

**目次**

- [CLI からの値の設定](#values)
- [サイト設定](#prefs_site)
- [Dynamic の設定](#prefs_dynamic)
- [Code の設定](#prefs_code)
- [Forensic の設定](#prefs_forensic)
- [その他の Hybrid の設定](#prefs_hybrid)
- [トラッカーの設定](#prefs_tracker)

<a id="values"></a>

## CLI からの値の設定

`scancore -prefset` と `scancore -tracker:set` では、設定項目の型に応じて値を設定します。

| 型 | 設定方法 |
|---|---|
| **boolean** | `-v:true` または `-v:false` |
| **string** | `-v:value`、`-v:"my value"`、または `-vsecret`（パスワードの場合） |
| **integer** | `-v:1000` |
| **stringlist** | ファイルから値を読み込む場合は `-fromfile:mylistfile.lst`、複数の文字列を指定する場合は `-v:[string1],[string2],[etc]`、1 行のみの場合は `-v:value` / `-v:"my value"` |

型が正しくない値を設定するとエラーになるため、設定項目が誤って変更されることを防げます。

```
scancore -prefset:hybrid.report.company.logo.urldark -v:true
Error: Invalid type (provided boolean, must be string)

scancore -tg:http://127.0.0.1 -prefset:enabled -v:1
Error: Invalid type (provided integer, must be boolean)
```

詳細:

- **文字列リスト:** `-v:[value1],[value2],[value3]` では、角かっこで囲んだ各値が別々の行になるため、次のように保存されます。
  ```
  value1
  value2
  value3
  ```
- **スペース:** スペースを含む値は二重引用符で囲みます（例: `-v:"my value"`、`-v:"[my value1],[my value2]"`）。一重引用符は使用しないでください。
- **シークレット:** `-vsecret` は入力内容を伏せ字にして値を 2 回入力させるため、パスワードなどの機密性の高い値が確認され、コマンドラインに表示されることはありません。
- **ファイル:** Windows では、`-fromfile` に渡すファイルは現在のフォルダーに置くか、フルパスで指定できます。Linux では、常にフルパスを指定してください（例: `-fromfile:/path/to/mylistfile.lst`）。

任意の設定項目の現在の値を表示するには、`-prefprint` を使用します。グローバル設定とサイト固有の設定を設定する例については、[コマンドライン: 設定項目の変更](../integrations/command-line.md#cli_prefs_exbegin)を参照してください。

---

<a id="prefs_site"></a>

## サイト設定

サイト固有の設定項目は、`scancore -prefset` にターゲットを指定する `-tg` パラメーターを加えて設定します（[例](../integrations/command-line.md#cli_prefs)）。設定はそのターゲットにのみ適用されますが、`scanurl` コマンド、Web UI、REST API、Lua API、PowerShell モジュール、従来のインターフェースのいずれから開始したかにかかわらず、そのターゲットのすべての DAST スキャンに適用されます。

ターゲットの区別方法:

- **パスが異なれば別のターゲットになります。** たとえば、`scancore -tg:http://127.0.0.1 -prefset:enabled -v:true` と `scancore -tg:http://127.0.0.1/demo/ -prefset:enabled -v:true` は、ベース URL が同じでも別々に保存されます。`scanurl <url>` を実行すると、その URL のパスに一致する設定が使用されます。
- **プロトコルやポートが異なれば別のターゲットになります。** `https://example.com`、`http://example.com`、`http://example.com:8080` は、それぞれ独自の設定を持ちます。
- **同じ URL に複数のプロファイルが必要な場合は、** `?syhunt_ref=1`、`?syhunt_ref=2` などのマーカーパラメーターを付加します。スキャン対象のアプリケーションはこれを無視しますが、Syhunt は各バリエーションを別のターゲットとして扱います。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `enabled` | boolean | **true**（既定）: 対象 URL のサイト設定を有効にします。これはマスタースイッチです。<br>**false**: すべてのサイト設定を無効にし、既定の設定のみを使用します。 |
| `name` | string | 対象 Web サイトのわかりやすい名前（例: 自社の Web サイト）。この名前は Syhunt のユーザーインターフェースに表示され、スキャンには影響しません。 |
| `critlevel` | string | 重要度レベル。有効な値: **undefined**（未定義）、**none**（重要ではない）、**low**、**medium**、**high**、**critical**。この情報は Syhunt のユーザーインターフェースに表示され、スキャンには影響しません。既定: **undefined**。 |
| `dynamic.augmented.detectoob` | boolean | **true**（既定）: Syhunt Signal による [OAST](technical-specifications.md#OAST) の実行を有効にします（推奨）。これにより、Syhunt は帯域外 (out-of-band) の脆弱性を検出できます。<br>**false**: すべての OAST テストを無効にします。 |
| `dynamic.augmented.scanclisource` | boolean | **true**（既定）: Syhunt Code によるクライアントサイド JavaScript に対する SAST の実行を有効にします。<br>**false**: DAST 内でのすべての SAST テストを無効にします。 |
| `dynamic.advanced.performdos` | boolean | **true**（既定）: 対象の Web アプリケーションに対する DoS（サービス拒否）テストの実行を有効にします。DoS 攻撃は、脆弱性を悪用したりリソースを枯渇させたりして Web アプリケーションの正常な動作を妨げ、正当なユーザーが利用できない状態にすることを目的としています。<br>**false**: すべての DoS テストを無効にします。 |
| `dynamic.advanced.performauthforce` | boolean | **true**（既定）: 認証のブルートフォースを実行します。有効にすると、Syhunt は認証情報を要求する Web アプリケーションのすべての領域に対して、よく使われるユーザー名とパスワードを自動的に試します。<br>**false**: 認証のブルートフォースを無効にします。 |
| `dynamic.advanced.forcewebrootstruct` | boolean | **true**（既定）: サイト構造のブルートフォースで常に Web ルートを対象にします。<br>**false**: サイト構造のブルートフォースで Web ルートを対象にしません。つまり、対象 URL が `https://example.com/demo/` の場合、ブルートフォースは `https://example.com/demo/*` を対象とし、`https://example.com/*` は対象としません。 |
| `dynamic.advanced.incrementalscan` | string | 増分スキャン。指定できる値: **auto**（既定）または **disabled**。増分スキャンを無効にすると、スキャナーが以前のスキャンのデータを利用して後続のスキャンを高速化しなくなるため、今後のスキャンが遅くなります。 |

### Web 技術

Syhunt Dynamic は、Web アプリケーションで使用されている技術に合わせたテストを実行できるため、テストを高速化できます。既定ではこれらの技術を自動的に検出するため、ほとんどのオプションの既定値は `auto` です。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.webtech.slang` | string | 対象の Web アプリケーションの主要なサーバーサイドスクリプト言語。プログラミング言語を事前に把握することで、Syhunt はスキャンを最適化し、対象アプリケーションの言語に関連するチェックのみを実行できます。既定値: **auto**。 |

`dynamic.webtech.slang` に指定できる値:

| 値 | 意味 |
|---|---|
| `auto` | Syhunt がフィンガープリント機能を使用して、対象が使用している言語を自動的に判定します。 |
| `lang.asp` | 対象アプリケーションはクラシック ASP を使用しています。 |
| `lang.aspx` | 対象アプリケーションは ASP.NET を使用しています。 |
| `lang.java` | 対象アプリケーションは Java または JSP (Java Server Pages) を使用しています。 |
| `lang.kotlin` | 対象アプリケーションは Kotlin を使用しています。 |
| `lang.ssjs` | 対象アプリケーションは NodeJS などのサーバーサイド JavaScript を使用しています。 |
| `lang.lua` | 対象アプリケーションは Lua または LuaJIT を使用しています。 |
| `lang.perl` | 対象アプリケーションは Perl を使用しています。 |
| `lang.php` | 対象アプリケーションは PHP を使用しています。 |
| `lang.python` | 対象アプリケーションは Python を使用しています。 |
| `lang.ruby` | 対象アプリケーションは Ruby または RoR を使用しています。 |

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.webtech.server` | string | 対象の Web アプリケーションの Web サーバーソフトウェア。サーバーソフトウェアを事前に把握することで、Syhunt はスキャンを最適化し、対象アプリケーションのサーバーに関連するチェックのみを実行できます。既定値: **auto**。 |

`dynamic.webtech.server` に指定できる値:

| 値 | 意味 |
|---|---|
| `auto` | Syhunt がフィンガープリント機能を使用して、対象が使用しているサーバーソフトウェアを自動的に判定します。 |
| `server.apache` | 対象アプリケーションは Apache を使用しています。 |
| `server.tomcat` | 対象アプリケーションは Apache Tomcat を使用しています。 |
| `server.iis` | 対象アプリケーションは Microsoft IIS を使用しています。 |
| `server.nginx` | 対象アプリケーションは Nginx または OpenResty を使用しています。 |

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.webtech.os` | string | 対象の Web アプリケーションのオペレーティングシステム。OS を事前に把握することで、Syhunt はスキャンを最適化し、対象アプリケーションの OS に関連するチェックのみを実行できます。既定値: **auto**。 |

`dynamic.webtech.os` に指定できる値:

| 値 | 意味 |
|---|---|
| `auto` | Syhunt がフィンガープリント機能を使用して、対象の OS を自動的に判定します。 |
| `os.bsd` | 対象アプリケーションは BSD 上で動作しています。 |
| `os.linux` | 対象アプリケーションは Linux ディストリビューション上で動作しています。 |
| `os.solaris` | 対象アプリケーションは Solaris 上で動作しています。 |
| `os.unix` | 対象アプリケーションは Unix 上で動作しています。 |
| `os.windows` | 対象アプリケーションは Windows 上で動作しています。 |

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.webtech.datsql` | string | 対象の Web アプリケーションが使用している主要な SQL または NoSQL データベース。データベースを事前に把握することで、Syhunt はスキャンを最適化し、対象アプリケーションのデータベースに関連するチェックのみを実行できます。既定値: **auto**。 |

`dynamic.webtech.datsql` に指定できる値:

| 値 | 意味 |
|---|---|
| `auto` | Syhunt がフィンガープリント機能を使用して、対象のデータベースを自動的に判定します。 |
| `db.sql.access` | 対象アプリケーションは Microsoft Access データベースを使用しています。 |
| `db.sql.db2` | 対象アプリケーションは DB2 を使用しています。 |
| `db.sql.informix` | 対象アプリケーションは Informix を使用しています。 |
| `db.nosql.mongodb` | 対象アプリケーションは MongoDB を使用しています。 |
| `db.sql.mysql` | 対象アプリケーションは MariaDB または MySQL を使用しています。 |
| `db.sql.oracle` | 対象アプリケーションは Oracle データベースを使用しています。 |
| `db.sql.postgresql` | 対象アプリケーションは PostgreSQL を使用しています。 |
| `db.sql.sqlserver` | 対象アプリケーションは Microsoft SQL Server を使用しています。 |
| `db.sql.sqlite` | 対象アプリケーションは SQLite データベースを使用しています。 |

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.webtech.haswaf` | string | 対象の Web アプリケーションにおける WAF の有無。既定値: **auto**。 |

`dynamic.webtech.haswaf` に指定できる値:

| 値 | 意味 |
|---|---|
| `auto` | Syhunt が WAF の有無を自動的に判定します。 |
| `inactive` | WAF はありません。 |
| `active` | WAF があります。 |
| `ipbypass` | IP バイパスルールが設定された WAF があります。 |

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.webtech.waf` | string | 有効な WAF のメーカー。既定値: **auto**。 |

`dynamic.webtech.waf` に指定できる値:

| 値 | 意味 |
|---|---|
| `auto` | Syhunt が WAF のメーカーを自動的に判定しようとします。 |
| `waf.akamai` | Akamai |
| `waf.aws` | AWS |
| `waf.barracuda` | Barracuda |
| `waf.cloudflare` | CloudFlare |
| `waf.f5` | F5 |
| `waf.fortinet` | Fortinet |
| `waf.imperva` | Imperva |
| `waf.msazureappgat` | Microsoft Azure Application Gateway |
| `waf.modsecurity` | ModSecurity |
| `waf.nginx` | Nginx |
| `waf.ogasec` | OGASEC |
| `waf.radware` | Radware |
| `waf.sucuri` | Sucuri |
| `waf.unknown` | その他 |

### 技術のバージョンの推定

Syhunt Dynamic は、アプリケーションとその応答のさまざまな側面を分析することで、Web サーバーで動作している技術とコンポーネントのバージョンを推定することもできます。これにより、ユーザーが入力しなくても技術スタックを把握でき、より徹底したテストが可能になります。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.webtech.guess.enabled` | boolean | **true**（既定）: バナーやシグネチャが隠されていても、Syhunt HunterSense を使用して Web サーバーソフトウェアのバージョンの検出を試みます（推奨）。これはマスタースイッチです。<br>**false**: Web サーバーソフトウェアの推定を無効にします。 |
| `dynamic.webtech.guess.apache` | boolean | **true**（既定）: Apache のバージョンを検出します。<br>**false**: Apache のバージョンの推定を無効にします。 |
| `dynamic.webtech.guess.nginx` | boolean | **true**（既定）: Nginx のバージョンを検出します。<br>**false**: Nginx のバージョンの推定を無効にします。 |
| `dynamic.webtech.guess.php` | boolean | **true**（既定）: PHP のバージョンを検出します。<br>**false**: PHP のバージョンの推定を無効にします。 |
| `dynamic.webtech.guess.phusion` | boolean | **true**（既定）: Phusion Passenger のバージョンを検出します。<br>**false**: Phusion Passenger のバージョンの推定を無効にします。 |
| `dynamic.webtech.guess.modssl` | boolean | **true**（既定）: ModSSL のバージョンを検出します。<br>**false**: ModSSL のバージョンの推定を無効にします。 |
| `dynamic.webtech.guess.openssl` | boolean | **true**（既定）: OpenSSL のバージョンを検出します。<br>**false**: OpenSSL のバージョンの推定を無効にします。 |

### クロールの範囲

これらのオプションは、Syhunt Dynamic のクローラーが探索する範囲を制限します。既定ではクロールに制限はないため、スキャナーはサイトを幅広く探索できます。それでも、サイトの構造とコンテンツを案内し、マッピングを高速化する組み込みルール（Syhunt では*最適化*と呼んでいます）が適用されます。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.crawling.limitdepth` | boolean | **true**: 深さの制限を使用します。これはマスタースイッチです。<br>**false**（既定）: 深さの制限を無効にします。 |
| `dynamic.crawling.maxdepth` | integer | 最大の深さ（深さの制限が有効になっている必要があります）。既定: **0**（無制限を意味します）。 |
| `dynamic.crawling.limittobase` | boolean | **true**: クロールを開始 URL のパスと、明示的に許可された URL に限定します。これはマスタースイッチです。<br>**false**（既定）: 開始 URL のパスと明示的に許可されたパスへのクロールの限定を無効にします。このオプションを有効にした場合、たとえば対象が `https://example.com/demo/` で、アプリケーションが `https://example.com/test/` にリンクしていると、/test/ は無視されます。Web アプリケーションのパスは相互に絡み合っていることが多く、スキャンが制限されすぎるため、このオプションは既定で無効になっています。 |
| `dynamic.lists.ignore.allowedpaths` | stringlist | クロールを許可するパス（例: /store/login.php）。既定: 空のリスト。 |

以下のリストは、マスタースイッチを有効にしなくても使用できます。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.lists.starturls` | stringlist | 追加の開始 URL（例: /url1.php,/url2.php）。既定では、Syhunt Dynamic は指定された対象 URL に含まれるパスをスキャンの開始点として使用します。このキーを使用すると、スキャンの開始パスを追加できます。たとえば、対象が `https://example.com/demo/` で、**/demo/** から直接リンクされていなくても **/demov2/** と **/demov3/** もスキャンに含めたい場合は、これらのパスをこのリストに追加すると、それらもスキャンされます。既定: 空のリスト。 |
| `dynamic.lists.ignore.urls` | stringlist | 無視するパス（例: /about1.php,/about2.php）。既定: 空のリスト。 |
| `dynamic.lists.ignore.logoutpaths` | stringlist | 無視するログアウトパス（例: /logout.php）。既定: 空のリスト。Syhunt Dynamic には、最も一般的なログアウトパスを検出する設定があらかじめ含まれています。 |
| `dynamic.lists.ignore.form.names` | stringlist | 名前で無視するフォーム（例: search1,search2）。既定: 空のリスト。 |

### 認証

これらのオプションは、Web フォーム認証、Basic や Bearer などのサーバー認証方式、またはその両方を有効にします。[認証付きスキャン](../scanning/authenticated-scanning.md)を参照してください。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.formauth.type` | string | フォーム認証の種類。指定できる値: **None**、**Standard**、**Smart**、**Recorder**、**Selenium-Auto**、**Selenium-JS**、**Basic**、**Bearer**、**Digest**、**NTLM**。既定値は Standard で、フォーム認証が有効であることを意味します。フォーム認証は、フォームのユーザー名とパスワードの両方のフィールドが空でない限り有効なままです。 |
| `dynamic.formauth.username` | string | フォームのユーザー名。既定: 空。 |
| `dynamic.formauth.password` | string | フォームのパスワード。既定: 空。 |
| `dynamic.formauth.token.encrypted` | string | Bearer 認証用のトークン。既定: 空。 |
| `dynamic.formauth.script.recorderjson.encrypted` | stringlist | [認証用の Recorder JSON](../scanning/authenticated-scanning.md#auth_recorder)。既定: 空。この JSON は、フォーム認証の種類が Recorder に設定されている場合にのみ使用されます。 |
| `dynamic.formauth.script.seleniumjs.encrypted` | stringlist | [認証用の Selenium Node.JS スクリプト](../scanning/authenticated-scanning.md#auth_selenium)。既定: 空。このスクリプトは、フォーム認証の種類が Selenium-JS に設定されている場合にのみ使用されます。 |
| `dynamic.lists.cookies` | stringlist | セッション Cookie（例: ck1=value;ck=value）。既定: 空。 |
| `dynamic.lists.cookiesforced` | stringlist | 強制 Cookie（例: ck1=value;ck=value）。既定: 空。 |

### 脆弱性の除外リスト

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.lists.ignore.vulnsbyrules` | stringlist | 無視する脆弱性（ID またはルールで指定）（例: vuln:v1:dast-my.js-xss-748）。既定: 空。 |

<a id="prefs_dynamic"></a>

## Dynamic の設定

Dynamic の設定はグローバルです。`scanurl` コマンド、Web UI、REST API、Lua API、PowerShell モジュール、従来のインターフェースのいずれから開始したかにかかわらず、すべての DAST スキャンに適用されます。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.checks.dos` | boolean | **true**（既定）: DoS（サービス拒否）テストを実行します。<br>**false**: DoS テストを無効にします。 |

### ブラウザーのエミュレーション

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.emulation.redirect.autofollowinstarturl` | boolean | **true**（既定）: 開始 URL での別ドメインへのリダイレクトを自動的に処理します。<br>**false**: 別ドメインへのリダイレクトの処理を無効にします。 |
| `dynamic.emulation.mode` | string | ブラウザーのエミュレーションモード。有効なオプション: **Chrome**、**Edge**、**Firefox**、**MSIE**、**Opera**、**Safari**。既定値は Chrome です。 |
| `dynamic.emulation.javascript.execution` | boolean | **true**（既定）: JavaScript のエミュレーションを有効にします。<br>**false**: JavaScript の実行とエミュレーションを完全に無効にします。 |
| `dynamic.emulation.javascript.simuser` | boolean | **true**（既定）: ユーザーの操作（キー入力、マウスクリックなど）をシミュレートします。<br>**false**: ユーザー操作のシミュレーションを完全に無効にします。 |
| `dynamic.emulation.doxhrcalls` | boolean | **true**（既定）: XHR 呼び出しを実行します。<br>**false**: XHR 呼び出しのサポートを完全に無効にします。 |
| `dynamic.emulation.javascript.analyzejs` | boolean | **true**（既定）: JavaScript コードを分析します。<br>**false**: JS コードの分析を無効にします。 |
| `dynamic.emulation.javascript.analyzexhr` | boolean | **true**（既定）: XHR 呼び出しを分析します。<br>**false**: XHR 呼び出しの分析を無効にします。 |
| `dynamic.emulation.cookies.accept` | boolean | **true**（既定）: Cookie を受け入れます。<br>**false**: Cookie のサポートを完全に無効にします。 |
| `dynamic.emulation.cookies.maxsize` | integer | Cookie の最大サイズ (kb)。既定: **4**（4 kb を意味します）。 |
| `dynamic.emulation.cookies.maxnumber` | integer | サイトあたりの Cookie の最大数。既定: **50**。 |
| `dynamic.emulation.autofill.forms` | boolean | **true**（既定）: Web フォーム（名前、住所、電話番号、メールアドレスなど）に自動入力します。<br>**false**: フォームの自動入力を無効にします。 |
| `dynamic.emulation.autofill.loginforms` | boolean | **true**（既定）: ログイン用の Web フォームに自動入力します。<br>**false**: ログインフォームの自動入力を無効にします。 |
| `dynamic.emulation.redirect.autofollow` | boolean | **true**（既定）: リダイレクトを自動的にたどります。<br>**false**: リダイレクトの自動追跡を無効にします。 |
| `dynamic.emulation.intelparser` | boolean | **true**（既定）: インテリジェントな HTML 解析を使用します（不正な形式の HTML に対応）。<br>**false**: インテリジェントな HTML 解析を無効にします。 |
| `dynamic.emulation.usenavbehavior` | boolean | **true**（既定）: ブラウザーの動作を使用します。<br>**false**: ブラウザーの動作を無効にします。 |
| `dynamic.emulation.referer.send` | boolean | **true**（既定）: Referer を送信します。<br>**false**: Referer の送信を無効にします。 |
| `dynamic.emulation.useragent` | string | ユーザーエージェント。既定値は Chrome ブラウザーのユーザーエージェントです。 |
| `dynamic.emulation.forceuseragent` | boolean | **true**（既定）: 指定したユーザーエージェントをあらゆる状況で強制します。<br>**false**: 指定したユーザーエージェントをあらゆる状況で強制することはしません。 |

### クロールの範囲と時間制限

これらのグローバル設定は、クローラーが到達する範囲と、各スキャンの実行時間を制限します。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.crawling.max.linkspersite` | integer | サーバーあたりの最大リンク数。既定: **10000**。 |
| `dynamic.crawling.max.linksnumber` | integer | ページあたりの最大リンク数。既定: **250**。 |
| `dynamic.crawling.max.urlsize` | integer | URL の最大長（バイト）。既定: **16384**。 |
| `dynamic.crawling.max.filesize` | integer | 応答の最大サイズ (kb)。既定: **1024**。 |
| `dynamic.crawling.analyze.robots` | boolean | **true**（既定）: robots.txt を分析します（存在する場合）。<br>**false**: robots.txt ファイルの分析を無効にします。 |
| `dynamic.options.logout.prevent` | boolean | **true**（既定）: クロールやテストの際に、Syhunt Dynamic が Web アプリケーションのログアウトページに誤ってアクセスしないようにします。これにより、意図しないセッションの終了を防げます。<br>**false**: ログアウト防止の仕組みを無効にします。 |
| `dynamic.options.logout.detect` | boolean | **true**（既定）: セッションが途中で終了した場合、必要に応じて再ログインします。<br>**false**: 再ログインを無効にします。 |

| 設定項目 | 型 | 説明 |
|---|---|---|
| `syhunt.dynamic.options.timelimit.enabled` | boolean | **false**（既定）: 時間制限を使用しません。<br>**true**: 時間制限を有効にします。これはマスタースイッチです。 |
| `syhunt.dynamic.options.timelimit.value` | integer | スキャンの時間制限パラメーターは、スキャンの最大所要時間を決定します。既定: 空（無制限を示します）。時間制限には、**1d**（1 日）、**3h**（3 時間）、**2h30m**（2 時間 30 分）、**50m**（50 分）などの形式を指定できます。この最大時間に達すると、スキャンは自動的にキャンセルされます。 |

### 遅延

リクエスト間の遅延をミリ秒単位で設定します。DAST では通常数百万件のリクエストが発生し、わずかな遅延でもスキャンにかかる時間が大幅に増えるため、使用はお勧めしません。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.options.delay.enabled` | boolean | **false**（既定）: リクエスト間の遅延を使用しません。<br>**true**: リクエスト間の遅延を有効にします。これはマスタースイッチです。 |
| `dynamic.options.delay.value` | integer | 遅延 (ms)。既定: **3000**。 |
| `dynamic.options.delay.userandom` | boolean | **false**（既定）: ランダムな遅延を使用しません。<br>**true**: リクエスト間のランダムな遅延を有効にします。 |

### 回避

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.evasion.detection.honeypot` | boolean | **true**（既定）: 対象アプリケーションがハニーポットかどうかを検出します。<br>**false**: ハニーポットの検出を無効にします。 |
| `dynamic.evasion.detection.waf` | boolean | **true**（既定）: アプリケーションが WAF（Web アプリケーションファイアウォール）の背後にあるかどうかの検出を試みます。<br>**false**: WAF の検出を無効にします。 |
| `dynamic.evasion.reqdistrand` | boolean | **true**: クロール中にリクエストをランダムに分散させます（実験的機能）。<br>**false**（既定）: リクエストのランダムな分散を無効にします。 |
| `dynamic.evasion.evadeflt` | boolean | **true**（既定）: フィルター回避を使用します。<br>**false**: フィルター回避を無効にします。これはマスタースイッチです。 |
| `dynamic.checks.sub.xssev` | boolean | **true**（既定）: 回避技術: 一般的な XSS フィルター回避技術。<br>**false**: 一般的な XSS フィルター回避技術を無効にします。 |
| `dynamic.checks.sub.utf8dev` | boolean | **true**（既定）: 回避技術: UTF-8 デコード。<br>**false**: UTF-8 デコードによる回避技術を無効にします。 |

### プロトコル

以下の既定値の使用をお勧めします。これらは Web トラフィックを効率的に処理するよう最適化されており、最高のスキャンパフォーマンスが得られます。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.protocol.version` | string | プロトコルのバージョン。指定できる値: HTTP/1.1 と HTTP/1.0。既定: **HTTP/1.1**。これは推奨値でもあります。 |
| `dynamic.protocol.ssl.type` | string | SSL の種類。指定できる値: all、SSLv2、SSLv3、TLSv1、TLSv1_1、TLSv1_2、TLSv1_3、SSHv2。既定: **all**。特定の SSL の種類に限定せず、対応するすべての SSL の種類で動作するため、これは推奨値でもあります。 |
| `dynamic.protocol.keepalive` | boolean | **true**（既定）: Keep-Alive のサポートを有効にします（推奨）。<br>**false**: Keep-Alive のサポートを無効にします。Keep-Alive は接続を高速化するため、スキャン速度が低下します。 |
| `dynamic.protocol.usegzip` | boolean | **true**（既定）: GZIP 圧縮のサポートを有効にします（推奨）。<br>**false**: GZIP 圧縮のサポートを無効にします。GZIP 圧縮は接続を高速化するため、スキャン速度が低下します。 |
| `dynamic.protocol.mknocache` | boolean | **true**（既定）: no-cache リクエストを送信します。<br>**false**: no-cache リクエストを無効にします。 |
| `dynamic.protocol.timeout.value` | integer | タイムアウト (ms)。既定: **10000**。 |
| `dynamic.protocol.retries` | integer | タイムアウト後の再試行回数。既定: **2**。 |
| `syhunt.dynamic.options.augmented.jndiserver` | string | Log4Shell 検出用の JNDIExploit サーバー（ポートなしのホスト）。既定: 空。 |
| `dynamic.lists.protocol.customhdr` | stringlist | カスタムリクエストヘッダー（例: X-Custom:AValue）。既定: 空。 |

### 脆弱性の除外リスト

レポート内の各 DAST 脆弱性エントリの末尾には除外 ID が記載されています。これは検出結果を抑制する最も簡単で推奨される方法です。より広範なシナリオには、[除外ルール](../scanning/ignore-rules.md)を使用してください。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `dynamic.lists.ignore.vulnsbyrules` | stringlist | 無視する脆弱性（ルールまたは ID で指定）。既定: 空のリスト。 |

---
<a id="prefs_code"></a>

## Code の設定

Code の設定はグローバルです。`scancode` コマンド、DAST 内の SAST、Web UI、REST API、Lua API、PowerShell モジュール、従来のインターフェースのいずれから開始したかにかかわらず、すべての SAST スキャンに適用されます。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `code.checks.inflt` | boolean | **true**（既定）: アプリケーションのソースコードにおける入力フィルタリングを分析します。ユーザー入力が適切に処理されていることを確認して誤検出の可能性を減らすため、誤検知を排除するうえで非常に重要です。<br>**false**: 入力フィルタリングの分析を無効にします。 |
| `code.options.target.tfsver` | string | TFS のバージョン互換性。指定できる値: latest、2017、2015、2013、2012、2010。既定: **latest**（2018 以降を意味します）。 |

### 脆弱性の除外リスト

レポート内の各 SAST 脆弱性エントリの末尾には除外 ID が記載されています。これは検出結果を抑制する最も簡単で推奨される方法です。より広範なシナリオには、[除外ルール](../scanning/ignore-rules.md)を使用してください。SAST では、`code.lists.ignore.vulnsbyrules` よりも、スキャン対象のリポジトリに [`.vulnignore` ファイル](../scanning/code-scanning.md#advanced_vulnignore)を置く方法をお勧めします。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `code.lists.ignore.vulnsbyrules` | stringlist | 無視する脆弱性（ルールまたは ID で指定）。既定: 空のリスト。 |

### 時間制限

| 設定項目 | 型 | 説明 |
|---|---|---|
| `syhunt.code.options.timelimit.enabled` | boolean | **false**（既定）: 時間制限を使用しません。<br>**true**: 時間制限を有効にします。これはマスタースイッチです。 |
| `syhunt.code.options.timelimit.value` | integer | スキャンの時間制限パラメーターは、スキャンの最大所要時間を決定します。既定: 空（無制限を示します）。時間制限には、**1d**（1 日）、**3h**（3 時間）、**2h30m**（2 時間 30 分）、**50m**（50 分）などの形式を指定できます。この最大時間に達すると、スキャンは自動的にキャンセルされます。 |

---

<a id="prefs_forensic"></a>

## Forensic の設定

Forensic の設定はグローバルです。`scanlog` コマンドと従来のインターフェースのどちらから開始したかにかかわらず、すべての FAST スキャンに適用されます。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `insight.lists.ignorelist.paths` | stringlist | 無視するパスのリスト（例: /robots.txt,robots2.txt）。既定: 空のリスト。 |
| `insight.lists.ignorelist.srcips` | stringlist | 無視する IP のリスト（例: 1.1.1.1,2.2.2.2）。既定: 空のリスト。 |
| `insight.options.logformat` | string | ログ形式。指定できる値: auto、common、apache、iis、ncsa、nginx。既定: **auto**（ログ形式を自動検出することを示します）。 |
| `insight.options.profileatk` | boolean | **true**（既定）: 攻撃者のプロファイルを作成します。<br>**false**: 攻撃者のプロファイリングを無効にします。 |
| `insight.options.resolveip` | boolean | **true**: 攻撃者の IP アドレスを名前解決します（低速）。<br>**false**（既定）: IP の名前解決を無効にします（高速）。 |

---

<a id="prefs_hybrid"></a>

## その他の Hybrid の設定

これらのグローバル設定は、`scancode` または `scanurl` コマンド、Web UI、REST API、Lua API、PowerShell モジュール、従来のインターフェースのいずれから開始したかにかかわらず、すべてのスキャンに適用されます。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `hybrid.report.defaultlanguage` | string | レポートの言語 ID。[利用可能なレポートの言語](../integrations/command-line.md#report)の一覧を参照してください。既定: **EN**（英語のレポート）。 |
| `hybrid.report.company.logo.urldark` | string | 暗い背景用の組織のロゴの URL（例: `http://www.mycompany.com/logo.png`）。既定: 空。 |
| `hybrid.lists.riskfine` | stringlist | リスクの再定義。各行は [一意のチェック ID=深刻度] の形式にする必要があります（例: C-1603660271-7241=low）。既定: 空のリスト。 |
| `syhunt.hybrid.advanced.ai.openai.apikey.encrypted` | string | Syhunt の AI を活用した機能を有効にするための OpenAI キー。既定: 空。 |
| `syhunt.hybrid.advanced.ai.options.exrepsolut` | boolean | **true**（既定）: 修正例を取得するために、脆弱なコードの抜粋を共有します。対象の各リポジトリのルートにある `.syhunt-ci.yml` ファイルに `ai_reviewconsent: true` が必要です。<br>**false**: 修正に関する同意ファイルがあっても、修正例を取得するための脆弱なコードの抜粋の共有を無効にします。 |

---

<a id="prefs_tracker"></a>

## トラッカーの設定

トラッカーの設定項目は、`scancore -tracker:set` で、`-to` でトラッカーを指定し、`-v` で値を指定して設定します（[例](../integrations/command-line.md#cli_trackers)）。設定はそのトラッカーにのみ適用されます。

トラッカーの作成とその設定項目の設定の例については、[コマンドライン: 課題管理システムの使用](../integrations/command-line.md#clitrackerexbegin)を参照してください。


適用されるキーはトラッカーの種類によって異なります。たとえば、メールトラッカーは `smtp.targetport` を使用しますが、GitHub トラッカーはこれを無視します。表の後のセクションに、各種類のトラッカーで通常必要となるキーを示します。

| 設定項目 | 型 | 説明 |
|---|---|---|
| `project.name` | string | プロジェクト名（例: owner/repo）。既定: 空。 |
| `auth.username` | string | ユーザー名。既定: 空。 |
| `auth.password` | string | パスワード。既定: 空。 |
| `auth.token.encrypted` | string | 認証トークン。サービスの PAT（個人用アクセストークン）を設定するために使用できます。既定: 空。 |
| `auth.targethost` | string | ホスト名。既定: 空。 |
| `api.url` | string | API またはサーバーの URL。既定: 空。 |
| `custom.fields` | stringlist | カスタムフィールド。既定: 空のリスト。 |
| `custom.labels` | stringlist | カスタムラベル。既定: 空のリスト。 |
| `scan.minseverity` | string | 最小の深刻度。指定できる値: Info、Low、Medium、High。既定: **Info**。 |
| `notifyonfailonly` | boolean | **true**: 失敗条件を満たした場合にのみ通知します。<br>**false**（既定）: 常に通知します（事前に設定された合否条件とは関係なく）。 |

### トラッカーの種類別のキー

| トラッカー | 設定するキー |
|---|---|
| **Email** | `auth.targethost`（SMTP ホスト）、`auth.username` と `auth.password`（認証情報）、および以下のメール用のキー。 |
| **GitHub** | `project.name`（`owner/repo`）、`auth.token.encrypted`（個人用アクセストークン）、必要に応じて `custom.labels`（例: `Vulnerability`）。 |
| **GitLab** | `project.name`（`owner/repo`）、`api.url`（GitLab サーバーの URL）、`auth.token.encrypted`（個人用アクセストークン）、必要に応じて `custom.labels`。 |
| **Jira** | `project.name`（Jira プロジェクト）、`api.url`（Jira サーバーの URL）、`auth.username` と `auth.password`、必要に応じて `custom.labels`、`custom.fields`、`jira.defitname`。 |
| **DefectDojo** | `api.url`（サーバーの URL）、`auth.token.encrypted`（API トークン）、必要に応じて `scan.minseverity`、`custom.labels`（タグ。例: `scan`）、および以下の DefectDojo 用のキー。 |
| **Faraday** | `api.url`（サーバーの URL）、`project.name`（ワークスペース。既定は `my_workspace`）、`auth.username` と `auth.password`。 |

### メール

| 設定項目 | 型 | 説明 |
|---|---|---|
| `smtp.targetport` | integer | SMTP ポート。既定: **587**。 |
| `message.from` | string | 送信者のアドレス。既定: 空。 |
| `message.tolist` | string | 受信者のアドレス、またはカンマ区切りのアドレスのリスト。既定: 空。 |
| `message.subject` | string | メッセージの件名。既定: 空。 |

### Jira

| 設定項目 | 型 | 説明 |
|---|---|---|
| `jira.defitname` | string | 既定の課題タイプ。既定: **Task**。 |

カスタムフィールドを ID ではなく名前で参照するには、`custom.fields` を使用します。SelectList 型のカスタムフィールドは、`customfield_10100.value=ACustomValue` のように宣言します。

### DefectDojo

| 設定項目 | 型 | 説明 |
|---|---|---|
| `scan.testtitle` | string | コンテキスト: テストのタイトル。既定: 空。 |
| `scan.engagementname` | string | コンテキスト: エンゲージメント名。既定: 空。 |
| `scan.producttypename` | string | コンテキスト: 製品タイプ名。既定: 空。 |
| `scan.productname` | string | コンテキスト: 製品名。既定: 空。 |
| `scan.active` | boolean | **true**（既定）: 検出結果をアクティブとしてマークします。<br>**false**: 非アクティブとしてマークします。 |
| `scan.verified` | boolean | **true**（既定）: 検出結果を検証済みとしてマークします。<br>**false**: 未検証としてマークします。 |
| `scan.skipduplicates` | boolean | **true**: 重複をスキップします。<br>**false**（既定）: 重複をスキップしません。 |
| `scan.closeoldfindings` | boolean | **true**: 古い検出結果をクローズします。<br>**false**（既定）: 古い検出結果をクローズしません。 |
| `scan.pushtojira` | boolean | **true**: 検出結果を Jira に送信します。<br>**false**（既定）: Jira に送信しません。 |
