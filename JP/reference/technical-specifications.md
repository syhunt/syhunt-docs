# 技術仕様

> **対象:** Syhunt Hybrid 7.2.1

**目次**

- [A. ライセンスの権利](#License)
- [B. アーキテクチャと脆弱性データベース](#Architecture)
- [C. ソースコード分析 (SAST)](#SAST)
- [C2. モバイルおよび APK 分析 (MAST)](#MAST)
- [D. 動的分析 (DAST)](#DAST)
- [D2. 拡張分析 (OAST)](#OAST)
- [D3. ハイブリッド拡張分析 (HAST)](#HAST)
- [D4. API 分析 (AAST)](#AAST)
- [D5. フォレンジックログ分析 (FAST)](#FAST)
- [E. 管理コンソール](#Console)
- [F. スキャン機能](#Features)
- [G. システム要件](#Specs)
- [H. 用語集](#Glossary)

このドキュメントでは、高い精度と深いカバレッジを備えたアプリケーションセキュリティテストツールである **Syhunt Hybrid** の技術仕様について説明します。Syhunt Hybrid は、拡張 HAST（ハイブリッドアプリケーションセキュリティテスト）、DAST（動的）、SAST（静的）、MAST（モバイル）を組み合わせて、アプリケーションの脆弱性と弱点を特定します。

<a id="License"></a>

## A. ライセンスの権利

- Syhunt Hybrid のライセンスの有効期間は通常 **12 か月**です。
- ライセンスには、バージョンアップデートとテクニカルサポート、および英語の技術ドキュメントが含まれます。
- ライセンスでは、1 台のデバイス（追加のシートを購入した場合はそれ以上）から、無制限の数の資産に対して年間無制限の回数のスキャンを実行できます。各ライセンスには、管理者 1 名とその他のユーザー 1 名の、合計 2 名の Web UI ユーザーが含まれます。ユーザーは追加購入できます。
- ライセンスによって、対応するすべてのプログラミング言語が含まれるものと、少なくとも 1 つの言語が含まれるものがあります。必要に応じて言語を追加購入できます。

<a id="Architecture"></a>

## B. アーキテクチャ

Syhunt Hybrid は、次の特長を持つアプリケーションセキュリティ評価ツールです。

- **ハイブリッド:** 複数の分析手法（後述の DAST、OAST、SAST、MAST、FAST）を組み合わせます。
- **オンプレミス:** お客様の環境に導入されるため、分析対象のソースコードと結果が内部ネットワークの外に出ることはありません。
- **モジュール型:** 1 つの管理コンソールで、すべてのモジュールの設定と結果をまとめて扱えます。
- **非同期:** 各スキャンの完了を待たずに、複数のスキャンを同時に実行します。
- **マルチプロセス:** 各スキャンは個別のオペレーティングシステムのプロセスとして実行されます。
- **Web とコマンドラインからアクセス可能:** レスポンシブな Web インターフェースと、動的スキャンやコードスキャンの開始などのタスクを行う CLI を備えています。

<a id="typoftest"></a>

### テストの種類

| 種類 | 説明 |
|---|---|
| **[SAST](#SAST)** | Web アプリケーションのソースコードの静的分析。 |
| **[MAST](#MAST)** | モバイルアプリケーション（Android および iOS）のソースコードと Android APK ファイルの静的分析。 |
| **[DAST](#DAST)** | ディープクロールとパラメーターインジェクションによる Web アプリケーションの動的分析。 |
| **[OAST](#OAST)** | 帯域外 (OOB) の手法を使用した Web アプリケーションの拡張動的分析。 |
| **[HAST](#HAST)** | ハイブリッド拡張分析: 静的分析の結果を自動的に使用して、拡張動的分析を強化します。 |
| **[AAST](#AAST)** | API 仕様に基づく Web API の動的分析。 |
| **[FAST](#FAST)** | Web サーバーのログファイルのフォレンジック分析。 |

<a id="typoftestend"></a>
<a id="vdb"></a>

### 脆弱性データベース

Syhunt には、以下の公開脆弱性リストと標準をカバーする内部の脆弱性データベースが含まれています。データベースは定期的に更新されるため、ツールは国際的なデータベースで公開される新しい脆弱性に常に対応しています。

| 標準 | 対象範囲 |
|---|---|
| **CWE/SANS Top 25** | Most Dangerous Software Errors、2023 以降 |
| **OWASP Top 10** | Web Application Security Risks、2021 以降 |
| **OWASP Mobile Top 10** | Mobile Risks、2024 以降 (PLUS) |
| **OWASP PHP Top 5** | |
| **CWE** | Common Weakness Enumeration |
| **CVE** | Common Vulnerabilities and Exposures |
| **ISO/IEC 27001** | |
| **WASC** | Web Application Security Consortium Threat Classification |
| **WAVSEP** | Web Application Vulnerability Scanner Evaluation Project |
| **NIST SAMATE** | Software Assurance Metrics and Tool Evaluation project |
| **PCI DSS** | Payment Card Industry Data Security Standard、3.2、3.2.1 以降 |

<a id="integrations"></a>

### 連携

| カテゴリ | システム |
|---|---|
| **課題管理** | Jira 7.13.0 以降<br>GitHub<br>GitLab |
| **バージョン管理** | パブリックおよびプライベートの Git リポジトリ<br>Azure DevOps および TFS のリポジトリ（TFVC および Git）<br>GitHub および GitLab<br>ブランチ |
| **API とスクリプト** | Lua 5.1 API<br>Web API (REST)<br>PowerShell<br>JSON および XML<br>Selenium |
| **セキュリティダッシュボード** | OWASP DefectDojo<br>GitLab Security Dashboard<br>Faraday |
| **アプリケーションの脆弱性管理 (WAF)** | F5 BIG-IP Application Security Manager (ASM)<br>Imperva SecureSphere<br>ModSecurity CRS<br>OGASEC WAF |
| **CI/CD** | GitHub Actions<br>GitLab CI および Security Dashboard<br>Bitbucket Pipelines<br>Jenkins Pipeline |
| **ブラウザー** | Syhunt Sandcat 拡張機能（Chromium ベースのブラウザー）<br>Google Chrome<br>Mozilla Firefox |
| **メール** | SMTP |

以下の例は、各連携方法で Git リポジトリをスキャンする方法を示しています。

```lua
-- Command prompt
scancode git://sub.domain.com/repo.git
scancode https://github.com/user/repo.git -rb:master
scancode https://dev.azure.com/user/projectname

-- GitLab CI script
- Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf' -outputex 'gl-sast-report.json'

-- GitHub Actions script
- Start-CodeScan -pfcond 'fail-if:risk=mediumup' -output 'report.pdf'

-- Jenkins pipeline script
syhunt.scanCode([target: 'https://github.com/someuser/somerepo.git', branch: 'master', pfcond: 'fail-if:risk=mediumup'])

-- PowerShell
$MyScan = @{
  target = 'https://github.com/someuser/somerepo.git';
  branch = 'master';
  pfcond = 'fail-if:risk=mediumup';
  output = 'report.pdf'
}
Start-CodeScan @MyScan

-- Lua script
code:scanurl('https://github.com/someuser/somerepo.git', 'master')

-- Web API (REST, raw JSON), POST /syhunt/launch.lua
{
  "sourcetarget": "https://github.com/someuser/somerepo.git",
  "sourcebranch": "master",
  "apikey": "YOUR_API_KEY"
}
```

<a id="Languages"></a>

### 対応言語と環境

| 言語 | 環境とフレームワーク |
|---|---|
| **C#** | ASP.NET Web Forms (ASPX)<br>ASP.NET Core MVC<br>.NET MAUI（iOS および Android）<br>Xamarin（iOS および Android）<br>Blazor<br>Razor Pages |
| **Dart** | Flutter（iOS および Android）<br>サーバーサイド |
| **Java** | JEE<br>JSP<br>Android<br>Spring Framework |
| **JavaScript** | クライアントサイド<br>サーバーサイド<br>Node.js（素の Node.js、Express.js、Koa.js）<br>Angular（2 以降）<br>AngularJS<br>JScript（クラシック ASP）<br>Electron（デスクトップ） |
| **Kotlin** | Ktor |
| **Lua** | ngx_lua<br>mod_lua<br>CGILua<br>Lua Pages |
| **Objective-C、C、C++** | iOS |
| **Object Pascal** | Delphi<br>Delphi XE<br>Lazarus<br>DWS |
| **Perl** | |
| **PHP** | |
| **Python** | CGI<br>mod_python<br>PSP<br>WSGI<br>Django |
| **Ruby** | Rails<br>ERB<br>mod_ruby |
| **Swift** | iOS |
| **TypeScript** | |
| **VB** | VB.NET (ASP.NET)<br>VBScript（クラシック ASP） |

<a id="SAST"></a>

## C. ソースコード分析 (SAST)

| | |
|---|---|
| **モジュール** | Syhunt Code、Syhunt Mobile |
| **説明** | Web およびモバイルアプリケーションのソースコードを分析し、セキュリティ上の脆弱性を検出します。 |
| **分析の種類** | SAST (Static Application Security Testing)<br>MAST (Mobile Application Security Testing) |
| **対象アプリケーション** | Web アプリケーション（Web サービスを含む）<br>モバイルアプリケーション（Android および iOS）<br>デスクトップアプリケーション |
| **対象の言語とプラットフォーム** | APK (Android)<br>ASP.NET およびクラシック ASP<br>.NET MAUI / Xamarin（iOS および Android）<br>Blazor / Razor Pages<br>Dart（Android および iOS）<br>HTML<br>Java（Android を含む）<br>JavaScript<br>Kotlin（Android を含む）<br>Lua<br>Objective-C、C、C++ (iOS)<br>Object Pascal (Delphi)<br>Perl<br>PHP<br>Python<br>Ruby<br>Swift (iOS)<br>TypeScript |
| **Git との連携** | あり |

機能:

- 対応するすべての言語と環境で、既知のアプリケーションの脆弱性を検出します。
- HTML に埋め込まれたコード、出力の短縮記法、文字列補間に対応しています。
- クライアントサイドとサーバーサイドの両方の脆弱性を検出します。
- AngularJS、jQuery、fullPage、Bootstrap、Moment.js の脆弱なバージョンなど、ローカルまたはリモートの古く脆弱なスクリプトを検出します。
- コードベース全体、コードの断片、設定ファイルを分析します。
- 増分分析を行います。コードベースのスキャンで得られた主要な結果とデータが自動的に保存され、以降のスキャンの高速化に使用されます。
- 1 回のスキャンで複数のプログラミング言語を監査します。
- TypeScript に対応しており、コードが JavaScript にコンパイルされる前に脆弱性を検出します（クライアントサイドとサーバーサイド、Node.js、Angular）。
- 特定の HTML マーカー、JavaScript、XHR リクエスト、エントリポイント、注目すべきキーワードなど、コードの重要な箇所を特定し、それらの間を移動できるようにします。
- 設計の不十分なコード、つまりシステムを攻撃にさらすプログラミングエラーによって生じる脆弱性を検出します。
- DeepSeek、OpenAI、OpenAI 互換のエンドポイント、その他の新しい AI API エンドポイントの使用を含む、**シャドー AI** を検出します。
- 設定ファイルを分析して脅威を評価し、サーバー、環境、アプリケーションの設定レベルでの対策を特定します。
- 入力のフィルタリングと検証を認識し、誤検知のない正確な結果を提供します。

### リアルタイムのスキャン表示

![](../../images/code_scan2.png)

インターフェースには、実行中のコードスキャンの状況がリアルタイムで表示されます。表示内容は次のとおりです。

- 分析済みのファイルと脆弱なファイルのツリー
- スキャンの所要時間
- 分析済みのスクリプトと脆弱なスクリプトの数
- 検出された脆弱性の数（合計および深刻度別）
- 分析した行数
- 検出された脆弱性の一覧

![](../../images/javacodescan3.png)

また、1 か所の修正で検出された複数の脆弱性を解消できる、コード内の箇所も強調表示されます。

<a id="MAST"></a>

## C2. モバイルおよび APK 分析 (MAST)

Syhunt Code は、Android および iOS のソースコードと Android APK ファイルに対してモバイルアプリケーションのセキュリティテストを実行し、OWASP Mobile Top 10 と CWE/SANS Top 25 の主要なリスクをカバーします。たとえば次のとおりです。

1. 不適切な認証情報の使用
2. 不十分なサプライチェーンセキュリティ
3. 安全でない認証/認可
4. 不十分な入出力の検証
5. 安全でない通信
6. 不十分なプライバシー制御
7. 不十分なバイナリ保護
8. セキュリティの設定ミス
9. 安全でないデータストレージ
10. 不十分な暗号化

<a id="DAST"></a>

## D. 動的分析 (DAST)

| | |
|---|---|
| **モジュール** | Syhunt Dynamic Augmented |
| **説明** | 動的な Web アプリケーションと Web サーバーのセキュリティ上の脆弱性を検出します。 |
| **分析の種類** | DAST (Dynamic Application Security Testing)<br>OAST (Out-of-Band Application Security Testing) |
| **対象アプリケーション** | Web アプリケーションと Web サーバー |
| **対象の言語とプラットフォーム** | ASP.NET およびクラシック ASP<br>HTML および JavaScript<br>Java<br>Lua<br>Perl<br>PHP<br>Python<br>Ruby |
| **最適化された HTTP サーバー** | Apache<br>Apache Tomcat<br>Microsoft IIS<br>NGINX<br>OpenResty |
| **プロトコル** | HTTP 1.0 および 1.1<br>HTTPS（SSL 2、SSL 3、TLS 1〜TLS 1.3）<br>IPv6<br>プロキシ（HTTP、SOCKS 4、SOCKS 5） |
| **HTTP の機能** | Keep-Alive<br>GZIP 圧縮<br>認証: Basic、Bearer、Digest (MD5/SHA-256/SHA-512)、フォームベース、NTLM\* |

\* NTLM は Windows でのみ利用できます。Kerberos のサポートを予定しています。

機能:

- 対応するすべての言語と環境で、既知の Web アプリケーションの脆弱性を検出します。
- DAST と OAST を組み合わせた**拡張動的分析**を行います。
- DAST、OAST、SAST を組み合わせた**ハイブリッド拡張分析**を行います。
- 増分分析を行います。対象 URL のスキャンで得られた主要な結果とデータが自動的に保存され、以降のスキャンの高速化に使用されます。
- ログインフォームの自動検出 (Smart および Standard)、記録されたブラウザーでのログイン (Recorder)、Selenium ベースのログイン（Selenium-Auto および Node.js スクリプト）、HTTP 認証、Sandcat 拡張機能による手動ログインなど、幅広い[認証方式](../scanning/authenticated-scanning.md#methods)に対応しています。
- 認証付きスキャンで、認証済みセッションがスキャンの最初から最後まで維持されたかどうかを報告します。
- 古く脆弱なスクリプト、サーバーソフトウェア、その他のコンポーネントを検出します。
- クライアントサイドとサーバーサイドの両方の脆弱性を検出します。
- インバンド、推論型、帯域外 (OOB) の脆弱性を検出します。
- ColdFusion、Flash、Server-Side Includes (SSI) を含む、対応するすべての言語で既知の脆弱性を持つアプリケーションを検出します。
- インジェクション手法により、DeepSeek、OpenAI、その他の新しい AI システムの使用を含む**シャドー AI** を検出します。
- サイト構造、ログインフォーム、HTTP 認証に対するブルートフォース攻撃を自動的に実行します。
- ログアウトページを自動的に検出し、スキャン中は回避します（任意で手動設定も可能）。
- 侵襲的なスキャンと非侵襲的なスキャンの両方に対応しています。
- アプリケーションの可用性に影響する可能性のあるサービス拒否 (DoS) テストを無効にできます。
- アプリケーションへの接続の再試行回数とタイムアウトを設定できます。
- Drupal、Joomla、Wix、WordPress などのコンテンツ管理システムで構築されたアプリケーションに対応しています。
- シングルページアプリケーション (SPA) に対応しています。
- アプリケーションで使用されている技術を特定し、それに応じてスキャン時間を最適化します。
- Apache、NGINX、PHP、mod_ssl、OpenSSL、Phusion Passenger など、サーバーソフトウェアとコンポーネントの隠されたバージョンを特定します (Hunter-Sense™)。
- URL とフォーム（GET および POST）にデータを注入し、パラメーターを操作します。
- 対応するすべての言語とプラットフォームをカバーするため、インジェクションのバリエーションを適用します。
- コードインジェクション、Expression Language インジェクション、NoSQL インジェクション、リモートコマンド実行、SQL インジェクションについて、誤検知率 0% の時間ベースのインジェクションチェックを実行します。
- 推論型（応答時間）、インバンド（エラーメッセージまたは出力）、帯域外 (OOB)、パッシブの各手法を使用して、SQL インジェクション、NoSQL インジェクション、OS コマンドインジェクション、情報漏えい、コードインジェクションなどの脆弱性を検出します。
- Angular、AngularJS、React などの一般的なフレームワークで構築された、AJAX を多用するアプリケーションをディープクロールするためのオプションの AJAX クローラーを備えており、プリレンダリングとローカルストレージに対応しています。

### ブラウジングとクロール

Syhunt は、次の機能に対応した最新のブラウザーをエミュレートしながら、すべてのリンクとエントリポイントを含む対象アプリケーションの構造をマッピングします。

| 領域 | 対応内容 |
|---|---|
| **Web 標準** | HTML5<br>CSS3 |
| **HTML の解析** | 相対パス<br>標準的な HTML<br>標準以外の、または不正な形式の HTML<br>フォームの認識 |
| **ブラウザーのエミュレーション** | Google Chrome<br>Mozilla Firefox<br>Microsoft Edge<br>Referer の送信<br>プリレンダリング<br>ローカルストレージ |
| **JavaScript** | JavaScript の分析と実行<br>DOM のエミュレーション<br>ブラウザーの動作<br>XHR (XMLHttpRequest) / AJAX 呼び出し<br>外部 JavaScript ファイル |
| **ユーザー操作のシミュレーション** | キー入力<br>マウスクリック<br>フォームの自動入力<br>自動ログイン<br>誤ったログアウトの防止 |
| **Cookie** | Cookie の管理<br>セッションの管理 |
| **リダイレクト** | HTTP<br>Meta refresh<br>JavaScript |
| **プロセスの分離** | 各スキャンは個別のプロセスとして実行 |
| **robots.txt** | 存在する場合は分析 |

Syhunt は、動的に生成されるコンテンツを含む大規模で複雑な Web サイトを処理し、アプリケーションのマッピング中にループを防ぎます。また、次のようなスキャンの深さの制限を設定できます。

- サーバーあたりおよびページあたりの最大リンク数
- URL の最大サイズ（バイト）と HTTP 応答の最大サイズ（キロバイト）

### サイト設定

![](../../images/technologies_tab.png)

Syhunt Dynamic では、資産ごとにスキャンプロファイルを作成し、次の項目を指定できます。

- スキャン時間を最適化するための、アプリケーションで使用されている技術（サーバーサイド言語、Web サーバー、オペレーティングシステム、データベース）
- 開始 URL
- 対象にログインした状態でスキャンするための SSL 証明書と認証情報
- 特定のパス、フォーム、脆弱性など、スキャンから除外するオブジェクト
- 深さとレイヤーの制限
- カスタムの 404 エラーページを検出するためのシグネチャ
- 手動で設定した Cookie とセッショントークン

### リアルタイムのスキャン表示

![](../../images/dynamic_scan.png)

インターフェースには、実行中の動的スキャンの状況がリアルタイムで表示されます。表示内容は次のとおりです。

- 検出されたパスと脆弱なパスのサイトツリー（サイトマップとサイト構造）
- スキャンの所要時間
- 脆弱な URL の数
- POST、認証、JavaScript を使用している URL の数
- エントリポイントの数
- タイムアウトの数
- 検出された脆弱性の数（合計および深刻度別）
- 実行したセキュリティチェックの数
- 検出された Web 技術
- 対象のオペレーティングシステムの種類
- 対象のプログラミング言語
- 到達した深さ
- 検出された脆弱性の一覧

### 手動テストとブラウザーを利用したテスト

![](../../images/liveheaders2.png)

Syhunt Dynamic は、手動テストとブラウザーを利用したテストに対応しています。バージョン 7.2 以降は [Syhunt Sandcat ブラウザー拡張機能](../installation/install-windows.md#sandcat)を使用して行います。バージョン 7.1 以前には、内蔵の Sandcat Browser が含まれていました。主な機能は次のとおりです。

- Web アプリケーションへの手動ログイン
- CAPTCHA、トークン、その他の二要素認証の仕組みを使用したログイン後のスキャン
- 手動でのクロール/ナビゲーション後のスキャン
- URL とエントリポイントの取得

従来の Sandcat Browser（7.1 以前）では、ほかにも HTTP ヘッダーのライブ表示、一般的な Web ファイル形式（CSS、Flash、HTML、BMP、GIF、ICO、JPG、PNG、SVG、JavaScript、JSON、テキスト、XML）のプレビュー、JavaScript の自動難読化解除、リクエストの再送、ファザー、スクリプト実行機能、リクエストローダー付きの HTTP/XHR エディターを提供していました。

<a id="OAST"></a>

## D2. 拡張分析 (OAST)

| | |
|---|---|
| **モジュール** | Syhunt Signal |
| **説明** | 動的な Web アプリケーションにおける帯域外のセキュリティ上の脆弱性を検出します。 |
| **分析の種類** | OAST (Out-of-Band Application Security Testing) |
| **対象アプリケーション** | Web アプリケーション |

Syhunt Dynamic Augmented は、オンラインサービスの **Syhunt Signal** と連携して、自動化された帯域外テストを実行します。Syhunt Signal は次のことを行います。

- 本来であれば検出できない、高リスクの帯域外 (OOB) 脆弱性のバリエーションをスキャナーが検出できるようにします。
- スキャン中に脆弱な対象サーバーから強制的に送信されたリクエストを待ち受け、スキャナーに通知します。
- 受信したアラートを、それを引き起こした攻撃リクエストと自動的に関連付けます。
- 検出された OOB 脆弱性をレポートとユーザーインターフェースに追加します。
- 誤検知はゼロです。
- 環境や OS に固有のコマンドと手法を使用して脆弱な対象からデータを自動的に取得し、スキャン結果に追加します。
- 有効なインターネット接続が必要です。

Syhunt Signal が検出する帯域外の脆弱性の種類:

- コマンド実行
- リモートファイルインクルージョン (RFI)
- サーバーサイドリクエストフォージェリ (SSRF)
- SQL インジェクション
- XML 外部エンティティ (XXE) インジェクション

<a id="HAST"></a>

## D3. ハイブリッド拡張分析 (HAST)

Syhunt Hybrid は、Syhunt Dynamic、Syhunt Signal、Syhunt Code の結果を組み合わせて**ハイブリッド拡張分析**（拡張 HAST）を行います。この分析では、静的分析の結果を自動的に使用して、拡張動的分析を強化します。ハイブリッド拡張分析は次のことを行います。

- SAST、DAST、OAST を組み合わせます。
- クライアントサイド JavaScript コードのハイブリッド分析 (SAST-in-DAST) を行います。
- ソースコードから得られたエントリポイントなどの情報を使用して推論型、インバンド、帯域外の攻撃をシミュレートし、脆弱性を動的に検出・確認します。

<a id="AAST"></a>

## D4. API 分析 (AAST)

| | |
|---|---|
| **モジュール** | Syhunt API |
| **説明** | Web API のセキュリティ上の脆弱性を検出します。 |
| **分析の種類** | AAST (API Application Security Testing)<br>OAST (Out-of-Band Application Security Testing) |
| **対象アプリケーション** | Web API |
| **仕様の形式** | API Blueprint、OpenAPI 2 および 3、Swagger 1〜3、Postman Collection 1〜2.1、GraphQL（REST アノテーション付き）、I/O Docs、Google Discovery、RAML、WADL |

API スキャンは、開始 URL ではなく API 仕様から開始します。Syhunt は仕様から API をマッピングし、API が仕様どおりに動作することを検証してから、動的スキャンと同じインジェクション手法でエンドポイントをテストし、OWASP Top 10 と OWASP API Security Top 10 の両方をカバーします。[Web API スキャン](../scanning/api-scanning.md)を参照してください。

<a id="FAST"></a>

## D5. フォレンジックログ分析 (FAST)

| | |
|---|---|
| **モジュール** | Syhunt Forensic |
| **説明** | 動的な Web アプリケーションに対する攻撃を検出します。 |
| **分析の種類** | FAST (Forensic Application Security Testing) |
| **対象アプリケーション** | Web アプリケーション |

Syhunt Forensic は、Web サーバーのログに対してオンデマンドでヒューリスティックなセキュリティ分析を行い、攻撃を検出します。主な内容は次のとおりです。

- Web アプリケーションを侵害しようとする試みの発生源（IP アドレス）、国、種類、手法の特定
- 攻撃セッションの再構築（正当なトラフィックと悪意のあるトラフィック、自動化された攻撃と手動の攻撃を正確に区別）
- 侵入、バックドアの設置、使用された侵入ツールの検出
- OWASP Top 10 の脆弱性を悪用しようとする試みと、防御回避技術の使用の検出
- Apache、Microsoft IIS、NGINX のログへの対応と、形式の自動検出

[フォレンジックログ分析](../scanning/forensic-log-analysis.md)を参照してください。

<a id="Console"></a>

## E. 管理コンソール

![](../../images/webui_v7.1.1.png)

管理コンソールは、モジュールの設定と、SAST、DAST、FAST の各スキャンの結果をまとめて扱います。管理コンソールの特長は次のとおりです。

- 完了したスキャンと実行中のスキャンの、保存された結果にアクセスできます。
- 情報セキュリティやセキュアコーディングの予備知識がなくても使用できます。
- スキャンの前と実行中に、ユーザーの操作はほとんど、またはまったく必要ありません。
- 実行中の各分析の進捗とリスクレベルをグラフィカルに表示します。
- ライセンス情報（ライセンスの種類、有効期限、対応するプログラミング言語）を表示します。
- 脆弱性検出ルールを無効にし、どのルールが無効になっているかを確認できます。
- 特定の 1 つ以上の脆弱性を無視できます。
- スキャンを即座に一時停止、再開、キャンセルできます。
- スキャン結果を検索、削除、エクスポート、インポートできます。
- 資産を追加・管理できます。
- ターゲットの一覧を CSV またはリストファイルとしてエクスポート・インポートできます。
- ツールの設定をエクスポート・インポートできます。
- 検出された脆弱性の一覧をリアルタイムで表示します。
- スキャン方式ごとにスキャンの概要レポートを生成します。
- 特定の月のすべてのセッションを一覧表示します。
- 対応するすべてのプログラミング言語の構文を強調表示します。
- *（従来のインターフェース）* 一般的なインジェクション文字列のジェネレーター、ハッシュジェネレーター、エンコーダーとデコーダー、HTML 関数、テキスト操作機能を備えた、手動テスト用のメモ帳を含みます。
- 新しい機能を追加するための拡張機能開発キット (EDK) を含みます。

### ユーザーのアクセス制御

- Web UI では、[厳格なパスワードポリシー](../installation/web-ui.md#passwords)が適用されます。
  - 管理者と管理者以外のパスワードの最小文字数
  - 最近使用したパスワードの再利用の禁止
  - 複雑さのルール: ユーザー名やユーザーのフルネームの一部を含まないこと。大文字、小文字、数字、英数字以外の文字をそれぞれ 1 つ以上含むこと。同一文字が 3 つ以上連続しないこと（`AAA` など）、昇順または降順に連続する 3 文字を含まないこと（`123`、`321`、`ABC`、`CBA` など）。
- Web UI には、ブルートフォース攻撃からの保護機能が組み込まれており、セッション ID を安全に生成し、パスワードを安全にハッシュ化します。
- [ロールベースのアクセス](../installation/web-ui.md#roles): Administrator、Operator、Restricted Operator、Viewer。

### スキャンのスケジュール設定

スケジュールされたスキャンでは、次の項目に対応しています。

- 時刻、日付、または曜日
- スキャンの種類（動的またはコード）
- スキャン対象
- スキャンの時間制限
- レポートの生成（レポートテンプレートを選択可能）
- スキャン完了時のレポートのメール送信
- 課題管理システムやセキュリティダッシュボードへの通知
- 最小の深刻度に基づく失敗条件
- 非表示のスキャン（ウィンドウなし）
- サードパーティのスケジューラーやその他のツールで使用するための、コマンドラインのエクスポート

### 脆弱性のアラート

管理コンソールでは、脆弱性のアラートを表示・編集できます。これには、ステータスや深刻度の変更、コメントの追加が含まれます。

![](../../images/hybrid_vulnerability_edit.png)

各アラートには次の情報が含まれます。

- 脆弱性の名前と説明
- 場所（URL またはファイル）
- CVE、CWE、NVD、OSVDB など、既知の脆弱性データベースへの参照（ある場合）
- CVSS スコア（バージョン 2 および 3）
- 深刻度（High、Medium、Low、Informational）
- Syhunt の一意のチェック ID
- スキャンごとに脆弱性に固有のトラック ID
- 修正ガイド
- 影響を受けるパラメーターと変数
- 影響を受ける行番号
- 脆弱なコードの短い抜粋（該当する場合）
- 修正コードの例（該当する場合）
- 動的分析の場合は、リクエスト、ヘッダー、HTTP 応答
- 取得されたデータ（ある場合）
- ユーザーのメモ

<a id="Features"></a>

## F. スキャン機能

### レポートと結果

![](../../images/report2022b.png)

Syhunt はスキャン結果を提示し、検出された脆弱性に関するレポートを生成します。主な機能は次のとおりです。

- 検出された脆弱性の深刻度に基づいて合否テストを行います。
- 同じ対象またはコードベースの 2 つのスキャンを比較し、新規、変化なし、解消済みの脆弱性をレポートと管理コンソールに表示します。
- 英語、ドイツ語、スペイン語、フランス語、イタリア語、日本語、韓国語、ポルトガル語のレポートを、脆弱性の説明と解決策を翻訳した状態で生成します。
- 指定したアドレスに結果を自動的にメール送信します。
- 検出された脆弱性の一意の種類ごとにアラートを生成します。
- 痕跡から、アプリケーションが侵害されたかどうかを確認します。
- 深刻度を伝え、対応の優先順位付けに役立てるため、基本スコアやその他のメトリクスを含む CVSS 2.0 および 3.0 に対応しています。
- PDF と HTML（閲覧用）、XML、JSON、CSV（他のツール用）でレポートを生成します。
- モバイル、タブレット、デスクトップ向けのレスポンシブな HTML レポートを生成します。
- 同様の脆弱性のインスタンスを 1 つの項目にまとめます。
- 脆弱性を CVSS 3、CVSS 2（0.0 None〜10.0 Critical）、または 4 段階の深刻度（High、Medium、Low、Informational）で並べ替えます。
- 独自のタイトル、ロゴ、メモ、フッターを使用し、テンプレートとセクションを選択して、カスタムレポートを作成します。
- 選択した複数のセッションを対象とするレポートを生成します。
- 認証済みページのスクリーンショットをレポートに自動的に追加します。

### レポートテンプレート

| テンプレート | 内容 |
|---|---|
| **Standard** | 標準的な管理レポート。 |
| **Comparison** | スキャンの結果を以前のスキャンと比較し、違いがわかりやすいグラフと表を示します。 |
| **Compliance** | 最新版の OWASP Top 10、CWE/SANS Top 25 Most Dangerous Software Errors、PCI DSS に対する合否レポート。 |
| **Compliance (Mobile)** | 最新版の OWASP Mobile Top 10、CWE/SANS Top 25 Most Dangerous Software Errors、PCI DSS に対する合否レポート。 |
| **Complete** | 比較、コンプライアンス、およびすべての技術的な詳細と脆弱性の詳細。 |

レポートには次の内容が含まれます。

- スキャンの一般的な詳細: 開始日、対象、ステータス、所要時間、スキャン方式
- グラフと統計: 脆弱性の合計数と深刻度別の合計数
- 脆弱性の詳細: 管理コンソールで各アラートに表示されるすべての情報
- カバレッジの詳細: マッピングされた構造、検出されたフォーム、メールアドレス、JavaScript ファイル、その他のリソースの一覧、検出された技術とプラットフォーム
- 有効なライセンスのバージョンと簡単な説明

<a id="huntmethods"></a>

### スキャン方式

| 方式 | 対象 |
|---|---|
| **Application Scan (Dynamic)** | Web サイトの構造をマッピングし、パッシブ分析とアクティブな攻撃を行います。 |
| **Application Code Scan** | ソースコード内のあらゆる種類の脆弱性。 |
| **Application Scan (Server-Side Focused)** | サーバーサイドの脆弱性のみ（動的またはコード）。 |
| **Spider Only** | パッシブ分析や攻撃を行わず、Web サイトの構造のマッピングのみを行います。 |
| **Passive Scan** | 攻撃を行わず、パッシブ分析を伴って Web サイトの構造をマッピングします。 |
| **CWE Top 25** | CWE Top 25 Most Dangerous Software Errors。 |
| **OWASP Top 10** | OWASP Top 10 Web Application Security Risks。 |
| **PHP Top 5** | OWASP PHP Top 5（PHP に限定されません）。 |
| **Fault Injection** | XSS、SQL インジェクション、ファイルインクルージョン、コマンド実行などのデータインジェクションの欠陥。 |
| **Structure Brute Force** | 一般的なバックアップファイル、管理ページ、同様の情報露出。 |
| **Backup Files** | バックアップファイル、隠しファイル、古いファイル（Structure Brute Force より控えめな方法）。 |
| **Complete Penetration Test** | すべての動的テストを網羅的に実行します。時間がかかります。 |
| **SQL Injection** | SQL および NoSQL インジェクション。 |
| **XSS** | クロスサイトスクリプティングと XSS 対策フィルターの回避。 |
| **File Inclusion** | ローカルおよびリモートのファイルインクルージョン（LFI および RFI）。 |
| **Malicious Content** | マルウェア、バックドア、隠されたエントリポイント、侵入の兆候。 |
| **Unvalidated Redirects** | リダイレクトの脆弱性。 |

CLI での名前と詳細については、[スキャン方式](../scanning/hunt-methods.md)を参照してください。

<a id="SQLI"></a>

### SQL インジェクションの検出

Syhunt は、推論型（時間ベース）、インバンド（エラーベース）、帯域外の手法を使用した動的分析と、ソースコード分析によって、SQL および NoSQL インジェクションを検出します。

| データベース | DAST（推論型） | DAST（インバンド） | SAST | OAST (OOB) |
|---|---|---|---|---|
| **NoSQL インジェクション** | ✅ | ✅ | ✅ | N/A |
| MongoDB | ✅ | ✅ | ✅ | N/A |
| **SQL インジェクション** | ✅ | ✅ | ✅ | ✅ |
| Firebird/InterBase | N/A | ✅ | ✅ | N/A |
| IBM Db2 | N/A | ✅ | ✅ | N/A |
| Informix | N/A | ✅ | ✅ | N/A |
| MariaDB / MySQL | ✅ | ✅ | ✅ | N/A |
| Microsoft Access | N/A | ✅ | ✅ | N/A |
| Microsoft SQL Server | ✅ | ✅ | ✅ | ✅ |
| Oracle | ✅ | ✅ | ✅ | ✅ |
| PostgreSQL | ✅ | ✅ | ✅ | N/A |
| SQLite | ✅ | ✅ | ✅ | N/A |
| Sybase | ✅ | ✅ | ✅ | N/A |

<a id="CodeInj"></a>

### コードインジェクションとコードの漏えいの検出

Syhunt は、推論型（時間ベース）、インバンド（出力ベース）、パッシブの手法を使用した動的分析と、ソースコード分析によって、コードインジェクションとコードの漏えいを検出します。

| 言語または環境 | DAST（推論型） | DAST（漏えい） | DAST（インバンド） | SAST（インジェクション） |
|---|---|---|---|---|
| クラシック ASP | ✅ | ✅ | ✅ | ✅ |
| ASP.NET | ✅ | ✅ | ✅ | ✅ |
| Java | ✅ | ✅ | ✅ | ✅ |
| JavaScript | ✅ | N/A | ✅ | ✅ |
| Lua（NGINX、Apache、CGILua など） | ✅ | ✅ | ✅ | ✅ |
| Object Pascal（DWS を含む） | ✅ | N/A | ✅ | ✅ |
| Perl | ✅ | ✅ | ✅ | ✅ |
| PHP | ✅ | ✅ | ✅ | ✅ |
| Python | ✅ | N/A | ✅ | ✅ |
| Ruby | ✅ | N/A | ✅ | ✅ |
| Server-Side Includes (SSI) | N/A | ✅ | N/A | N/A |

<a id="CmdInj"></a>

### OS コマンドインジェクションの検出

Syhunt は、推論型（時間ベース）、インバンド（出力ベース）、帯域外の手法を使用した動的分析と、ソースコード分析によって、OS コマンドインジェクションを検出します。

| OS | DAST（推論型） | DAST（インバンド） | SAST | OAST (OOB) |
|---|---|---|---|---|
| Unix/Linux | ✅ | ✅ | ✅ | ✅ |
| Windows | ✅ | ✅ | ✅ | ✅ |
| BSD | ✅ | ✅ | ✅ | ✅ |
| Solaris | ✅ | ✅ | ✅ | ✅ |
| macOS | ✅ | ✅ | ✅ | ✅ |
| iOS | N/A | N/A | ✅ | N/A |
| Android | N/A | N/A | ✅ | N/A |

<a id="Checks"></a>

### 脆弱性のカテゴリ

Syhunt は、Web アプリケーション、および該当する場合はモバイルアプリケーションにおいて、次の種類の脆弱性、弱点、情報露出を検出します。チェックの詳細な一覧については、[脆弱性チェック](vulnerability-checks.md)を参照してください。

- API の悪用と誤用
- 任意のファイル操作
- バックドア（Web ベース）
- 不適切なプラクティス
- 認証の不備
- 暗号化の不備
- バッファオーバーフロー
- コードインジェクション、Expression Language (EL) インジェクション、正規表現インジェクション
- コマンド実行
- 一般的なバックアップファイルとフォルダー、一般的な拡張子や二重拡張子を持つバックアップ
- フォームの一般的な弱点（メールフォームの乗っ取り、価格の隠しフィールド、オートコンプリートの有効化、暗号化されていないクレジットカード取引など）
- Cookie の操作
- クロスサイトスクリプティング (XSS)（DOM ベースの XSS、HTML5 固有の XSS、脆弱な XSS フィルター、クロスフレームスクリプティング (XFS) を含む）
- LLM を利用した Web アプリケーションにおけるクロスサイトスクリプティング (XSS)
- 危険なメソッド
- デバッグ用のエントリポイント（隠されたデバッグパラメーターを含む）
- 既定のコンテンツ
- サービス拒否 (DoS)（クライアントサイドとサーバーサイド）
- ディレクトリリスティング
- ディレクトリトラバーサル
- パス、ソースコード、データベース、パスワード、内部 IP アドレス、Web 技術などの漏えい
- 偽造: ログの偽造、クロスサイトリクエストフォージェリ (CSRF)、サーバーサイドリクエストフォージェリ (SSRF)
- 機密情報のハードコーディングやログへの記録
- HTTP ヘッダーインジェクションと HTTP レスポンス分割
- 不適切な、または悪意のあるコンテンツ
- ローカルまたはリモートのファイルインクルージョン
- 情報漏えい
- LDAP インジェクション
- JSON、XML、XPath、XXE（XML 外部エンティティ）インジェクション
- NoSQL、SQL、HQL インジェクション
- SSI (Server-Side Includes) インジェクション
- 安全でない通信
- 安全でない暗号アルゴリズムとハッシュアルゴリズム
- 安全でないデータストレージ: データ保護の欠如または不足
- 安全でない乱数
- 安全でないソルトの使用
- HTTP セキュリティヘッダーの欠如または脆弱性
- セキュリティの設定ミス
- クライアントサイドの機密情報
- ソースコードと HTML 内の不審なコメント
- 制御されていない書式文字列
- 暗号化されていないログイン
- 未検証のリダイレクト
- ローカルストレージの使用と、ローカルストレージに保存された機密データ
- 脆弱なパスワードハッシュ
- 脆弱なプロトコル

<a id="Specs"></a>
<a id="specsbegin"></a>

## G. システム要件

Syhunt Hybrid は 64 ビットの Windows、macOS (Apple Silicon)、Linux で動作し、実行しているプラットフォームにかかわらず、Android、iOS、macOS、BSD、Linux、Windows、Solaris、Unix など、あらゆるプラットフォーム向けに構築されたアプリケーションを分析できます。

| 要件 | 詳細 |
|---|---|
| **CPU** | 最小 4 個の論理プロセッサ（vCPU/スレッド）、8 個以上を推奨。ネイティブ実行には Intel/AMD x86-64 アーキテクチャが必要です。Windows 11 では Microsoft の Prism x86/x64 エミュレーションにより ARM64 にも対応していますが、現在 Linux では対応していません。 |
| **メモリ** | 4 GB の空き RAM（8 GB を推奨）¹ |
| **ディスク** | 2 GB の空きディスク容量² |
| **インターネット接続** | コードスキャンと動的スキャンで推奨。一部の機能では必須（[インターネット接続の要件](../installation/install-windows.md#sysreq_net)を参照） |
| **オペレーティングシステム**（64 ビット） | Windows 11、または Windows Server 2019/2022/2025（x64 または ARM64）<br>macOS Sequoia 15.4.1 以降 (Apple Silicon)<br>Linux: Ubuntu Server/Desktop 22.04 LTS 以降、Debian 12 以降、Kali 2024.3 以降<br>非公式にサポートされるシステム³（以下に示す Linux ディストリビューションなど） |
| **Git** | 任意（Git リポジトリのスキャン用）: Linux/macOS では Git、Windows では Git for Windows |
| **Java** | Linux と macOS では Java または Java Headless |
| **Wine** | お使いの OS またはディストリビューション向けのネイティブバイナリがまだ提供されていない場合は Wine64 Stable |

¹ 同時スキャンで必要となる可能性のある追加の RAM は含みません。<br>
² スキャンセッションのデータ用の容量は含みません。この容量は、分析する Web サイトやコード、スキャンの頻度によって異なります。<br>
³ *非公式にサポート*とは、製品のテストに成功し、インストール手順が文書化されているものの、Syhunt がその OS 固有の問題についてテクニカルサポートを提供しないことを意味します。互換性の問題、エラー、バグが発生する可能性があります。最高のパフォーマンスと互換性を得るには、公式にサポートされている OS を使用してください。

<a id="linuxcompat_begin"></a>

### 対応する Linux ディストリビューション

| ステータス | ディストリビューション |
|---|---|
| ✅ 公式サポート | Ubuntu Server/Desktop 22.04 以降<br>Debian 12 以降<br>Kali Linux 2024.3 以降 |
| ✅ 公式サポート外（過去に動作実績あり） | Fedora 32 以降<br>CentOS 7.7 以降（Minimal または Everything）<br>Kali Linux 2019 以降<br>Parrot OS 4.1、4.7 以降<br>Linux Mint 19.2 以降<br>openSUSE Leap 15.1 以降<br>MX Linux 19.1 以降<br>KDE neon 2020.03 以降<br>Deepin 15.9<br>Manjaro 19<br>Arch Linux 2019 以降 |
| ❌ 非対応 | elementary OS 5.1（動作確認済み）および 5.0<br>CentOS 6.1（動作確認済み）<br>Solus 4.1（不安定） |

各ディストリビューションのインストール手順は、[Linux インストールガイド](../installation/install-linux.md)にあります。

<a id="linuxcompat_end"></a>
<a id="specsend"></a>
<a id="Glossary"></a>

## H. 用語集

| 用語 | 定義 |
|---|---|
| **アクティブな攻撃** | ブルートフォース、インジェクション、サービス拒否などの攻撃を行うセキュリティ分析。 |
| **資産** | 分析可能な URL、ソースコードファイル、またはリポジトリ。 |
| **拡張動的分析** | DAST と OAST の組み合わせ。 |
| **DAST** | Dynamic Application Security Testing: 実行中の Web アプリケーションとやり取りして、脆弱性と弱点を検出するテスト。ブラックボックステストとも呼ばれます。 |
| **DOM** | Document Object Model。 |
| **FAST** | Forensic Application Security Testing。 |
| **HAST** | Hybrid Application Security Testing: SAST と DAST の組み合わせ。 |
| **ハイブリッド拡張分析** | SAST、DAST、OAST の組み合わせ。 |
| **インジェクション** | アプリケーションのエントリポイントにデータを送信し、その応答を分析して、コードが脆弱かどうかを判定すること。 |
| **Lua** | ブラジルで生まれた、アプリケーションの拡張用に設計された軽量で拡張性の高いスクリプト言語。 |
| **MAST** | Mobile Application Security Testing: アプリケーションのソースコードまたはパッケージを分析して、脆弱性を示すプログラミングエラーや状態を検出するテスト。 |
| **NVD** | National Vulnerability Database。米国政府の脆弱性データベース。 |
| **OAST** | Out-of-Band Application Security Testing: Web アプリケーションに他のサーバーへ接続させることで、本来であれば検出できない脆弱性を明らかにするテスト。 |
| **OOB** | 帯域外 (Out-of-band)。 |
| **OSVDB** | Open Source Vulnerability Database。 |
| **OWASP** | Open Worldwide Application Security Project。 |
| **パッシブ分析** | 攻撃を行ったり注意を引いたりすることなく、脆弱性と情報露出を検出するセキュリティ分析。 |
| **PLUS** | Hybrid Platinum Plus ライセンスでのみ利用できる機能。 |
| **概念実証 (PoC)** | 製品が意図したとおりに動作することを示す一連の操作。 |
| **ルール** | 1 つ以上の脆弱性チェックを有効または無効にするオプション。 |
| **SAST** | Static Application Security Testing: アプリケーションのソースコードを分析して、脆弱性を示すプログラミングエラーや状態を検出するテスト。ホワイトボックステストとも呼ばれます。 |
| **XHR** | XMLHttpRequest。JavaScript から HTTP または HTTPS のリクエストを送信するための API。 |
