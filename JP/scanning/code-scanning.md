# ソースコードスキャン (SAST/MAST)

> **対象:** Syhunt Code 7.2

**目次**

- [コードスキャンの実行方法](#code_begin)
- [対応言語](#languages)
- [コマンドラインからのスキャン](#cli)
- [パイプラインでのウイルス対策ソフトによる干渉の防止](#advanced_pipeline)
- [脆弱性が報告されないようにする](#advanced_vulnignore)
- [関連ガイド](#related)

<a id="begin"></a>
<a id="code_begin"></a>

## コードスキャンの実行方法

Syhunt のホワイトボックススキャン（ソースコードスキャン）は、多くの種類のアプリケーションの脆弱性を発見し、レビューが必要なコードの箇所を明らかにします。その静的分析は、多数の Web およびモバイルのプログラミング言語において、2025 CWE Top 25 Most Dangerous Software Weaknesses や OWASP Mobile Top 10 のリスクを含む、非常に多くの種類の脆弱性を検出します。

<a id="languages"></a>

### 対応言語: Web

| 言語 | フレームワークとバリエーション |
|---|---|
| C# | Blazor、Razor Pages、ASP.NET Core MVC、ASP.NET Web Forms |
| ASP Classic | VBScript および JavaScript |
| Dart | |
| Java | JEE / JSP |
| JavaScript | クライアントサイドとサーバーサイド、Node.js、Angular、AngularJS、React、Express.js、Koa.js |
| Kotlin | Ktor |
| Lua | ngx_lua、mod_lua、CGILua、Lua Pages |
| Object Pascal | Delphi XE 以前、Lazarus、DWS |
| Perl | Mojolicious、PSGI/Plack、CGI |
| PHP | |
| Python | CGI、Django、mod_python、WSGI |
| Ruby | Rails、ERB |
| TypeScript | クライアントサイドとサーバーサイド、Node.js、Angular |
| VB | VB.NET、ASP.NET Web Forms |

<a id="languagesend"></a>
<a id="languagesmobile"></a>

### 対応言語: モバイル

| 言語 | プラットフォーム |
|---|---|
| Java | Android |
| Kotlin | Android |
| Swift | iOS |
| Objective-C、C、C++ | iOS |
| C# | .NET MAUI、Xamarin (Android/iOS) |
| Dart | Flutter (Android/iOS) |
| Object Pascal | Delphi XE |
| JavaScript | Node.js、Angular、AngularJS、Express.js、Koa.js を含む |

<a id="languagesmobileend"></a>

### スキャンの実行

次の手順に従ってソースコードスキャンを実行し、脆弱性レポートを生成します。

1. まだの場合は、[Web UI を有効化](../installation/web-ui.md#firststeps)します。
2. Syhunt Web UI で、Code の **New Scan** ボタンをクリックします。<br>![](../../images/code_icon.png)
3. プロジェクトの URL、またはスキャンするファイルを入力します。
4. *（任意）* プロジェクトの URL を入力した場合は、ブランチ名も入力できます。空欄の場合はメインブランチが使用されます。
5. スキャン方式を選択します。推奨設定ですべての脆弱性をチェックする **Application Code Scan (Default)** をお勧めします。各方式については[スキャン方式](hunt-methods.md)で説明しています。
6. エンジンモードを選択するか、デフォルトのモードをそのまま使用します。[エンジンモード](engine-modes.md)を参照してください。
7. **Start Scan** をクリックします。

スキャンが完了したら、**View Report** をクリックして結果を HTML レポートとして開くか、**Export** をクリックして任意の形式でダウンロードします。

![](../../images/code_genreport.png)

<a id="cli"></a>

### コマンドラインからのスキャン

[コマンドライン: コードスキャン](../integrations/command-line.md#cli_code_begin)を参照してください。

<a id="end"></a>
<a id="advancedcode"></a>
<a id="advanced_pipeline"></a>

## パイプラインでのウイルス対策ソフトによる干渉の防止

大規模なコードベースを分析する際、Syhunt はリポジトリ内のすべてのファイルを開きます。ウイルス対策ソフトのリアルタイム保護が有効になっていると、ウイルス対策ソフトもそれらのファイルをそれぞれスキャンするため、スキャンが大幅に遅くなることがあります。

Microsoft Defender が動作するマシンでの私たちのテストでは、約 10,000 ファイルの PHP リポジトリのスキャンが、Antimalware Service (`MsMpEng.exe`) の影響で 10 分長くかかり、CPU 使用率が 25% 増加しました。CI/CD パイプラインでは、この 10 分は重要です。

解決策は、Defender に**プロセス**の除外を追加することです。プロセスの除外では、Syhunt のプロセスが開くファイルをウイルス対策ソフトがスキャンしなくなります。一方、*ファイル*の除外では、実行ファイル自体のみが除外されます。

Microsoft Defender でプロセスの除外を追加するには:

1. **スタート → 設定**を開きます。
2. **プライバシーとセキュリティ**で、**ウイルスと脅威の防止**を選択します。
3. **ウイルスと脅威の防止の設定**で、**設定の管理**を選択します。
4. **除外**で **除外の追加または削除** を選択し、**プロセス**を選択します。
5. Syhunt Code スキャナーのフルパス `C:\Program Files\Syhunt Hybrid\ScanCode.exe` を入力し、**追加**をクリックします。

他のウイルス対策製品を使用している場合は、その製品のドキュメントで同等の設定を確認してください。

<a id="advanced_vulnignore"></a>

## 脆弱性が報告されないようにする

特定の検出結果を抑制するには、スキャン対象のリポジトリまたはディレクトリのルートに `.vulnignore` ファイルを作成します。1 行に 1 つの除外 ID または除外ルールを記述します。

![](../../images/code_vulnignore.png)

レポート内の各脆弱性エントリの末尾には、その除外 ID が記載されています。除外 ID は、検出結果を抑制する最も簡単で推奨される方法です。より広範なシナリオには、[除外ルール](ignore-rules.md)を記述することもできます。

<a id="related"></a>
<a id="sysreq_begin"></a>

## 関連ガイド

- [スキャン方式](hunt-methods.md): 適切なスキャン方式を選びます。
- [スキャンのスケジュール設定](scheduling.md): スキャンを自動的に実行します。
- [レポート](reporting.md): レポートをカスタマイズします。
- [技術仕様](../reference/technical-specifications.md#specsbegin): システム要件。
