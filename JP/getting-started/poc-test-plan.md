# 概念実証 (PoC) テスト計画

> **対象:** Syhunt Hybrid 7.2

> [!NOTE]
> このテスト計画は、全機能を備えたエディションである **Syhunt Hybrid** 向けに作成されています。Syhunt Community は機能と脆弱性チェックが制限されているため、一部のテストケースは実施できず、すべての脆弱性が検出されるわけではありません。

## はじめに

このテスト計画では、Syhunt Hybrid の主要な各部分の機能、精度、正しい動作を検証します。Syhunt Hybrid を導入・有効化した後にお客様の環境で実施することを想定しており、実際の利用を想定したさまざまな条件で実行する動的スキャンと静的スキャンで構成されています。最後まで進めると、製品の主な機能と連携オプションに習熟でき、Syhunt はユーザビリティに関するフィードバックを収集できます。

### テストケース

| フェーズ | テストケース |
|---|---|
| **1. 動的監査** | [D1: 稼働中の Web サイトの脆弱性をスキャンする](#D1) |
| | [D2: ブラウザーで手動ログインし、アクセス制限のある Web サイトをスキャンする](#D2) |
| | [D3: 自動ログインし、アクセス制限のある Web サイトをスキャンする](#D3) |
| | [D4: Web サイトのマッピングのみを行う（JavaScript 実行を伴うクロールテスト）](#D4) |
| | [D5: 増分動的スキャンを実行する](#D5) |
| | [D6: 動的スキャンを同時に実行する](#D6) |
| **2. ソースコード監査** | [S1: ローカルのソースコードファイルをスキャンする](#S1) |
| | [S2: リモートの Git リポジトリをスキャンする](#S2) |
| **3. 連携** | [N1: コマンドラインからコードスキャンを開始する](#N1) |
| | [N2: コマンドラインから動的スキャンを開始する](#N2) |
| | [N3: 報告された脆弱性から課題管理システムの課題を作成する](#N3) |
| | [N4: F5 BIG-IP ASM 互換のエクスポートを生成する](#N4) |
| **4. レポート** | [R1: 標準 HTML レポートを生成する](#R1) |
| | [R2: 完全版 HTML レポートを生成する](#R2) |
| | [R3: スキャン結果を XML でエクスポートする](#R3) |
| | [R4: 報告された脆弱性を編集する](#R4) |
| | [R5: スキャン間の比較レポートを生成する](#R5) |

<a id="envreq"></a>

## 環境要件

この計画の結果は、Intel Core i9、64 GB の RAM、1 TB の SSD、インターネット接続を備えた Windows 11 x64 で得られたものです。高速な SSD とインターネット接続があり、少なくとも[最小システム要件](../reference/technical-specifications.md#specsbegin)を満たしていることを確認してください。

この計画は、テストを実行する Windows マシンに Syhunt Hybrid がすでにインストールされ、Web UI が有効になっていることを前提としています。そうでない場合は、以下を実行してください。

1. Syhunt から提供されたリンクからセットアップ実行ファイルをダウンロードし、ダブルクリックしてインストーラーの指示に従います（*Next → Next → Finish*）。**Finish** をクリックすると Syhunt Hybrid が起動します。
2. [Syhunt Web UI を有効化](../installation/web-ui.md#firststeps)します。
3. Web UI のホームページで、ダウンロードリンクが記載されたメールにある Pen-Tester Key を入力し、**Apply** をクリックします。成功メッセージが表示されれば、Syhunt でテストを行う準備は完了です。

<a id="preyserver"></a>

### Prey Server

Prey Server は、デモ用に意図的に脆弱性を持たせた Web アプリケーション一式を同梱した、ポータブルな Apache/PHP Web サーバーです。

1. <https://syhunt.fra1.cdn.digitaloceanspaces.com/tools/hybrid_xtras/syhunt-vulnphpserver.zip> からダウンロードします。
2. 任意のフォルダーに展開します。
3. `PreyServer.exe` を実行します。
4. `mysql\start.exe` を実行して MySQL サーバーを起動します。
5. ブラウザーで <http://127.0.0.1/syhunt/vulndemo> を開きます。次のようなウェルカムページが表示されます。

![](../../images/preyserverwin_welcome.png)

### Git for Windows

Git 関連のテストケースには [Git for Windows](https://gitforwindows.org/) が必要です。既定の設定でインストールし、コマンドプロンプトから `git` コマンドが動作することを確認してください。

<a id="scantime"></a>

## スキャンの所要時間の目安

- **動的スキャン（フェーズ 1）**は、推奨される対象に対してそれぞれ約 **5 分**かかります。[D5](#D5) の増分スキャンはその約半分です。
- **コードスキャン（フェーズ 2）**は、推奨される対象に対して約 **10 秒**かかります。参考までに、約 20 万行の大規模な Java + JavaScript プロジェクトでは約 4 分かかり、同じコードベースの増分再スキャンはその約半分です。つまり Syhunt は 1 時間あたり約 600 万行のコードを分析し、同じ対象を繰り返しスキャンする場合は 1 時間あたり約 1,200 万行を分析します。

## フェーズ 1: 動的監査

<a id="D1"></a>

### D1. 稼働中の Web サイトの脆弱性をスキャンする

**操作:** <http://127.0.0.1/syhunt/vulndemo> の脆弱性をスキャンします。

**期待される結果:** スキャンが完了すると、**Vulnerabilities** タブに 001 から 012 までのすべてのテストケースが表示されます。

[![](../../images/poctestplan_d1.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d1.png)

**手順:**

1. Prey Server が動作していることを確認します（[Prey Server](#preyserver) を参照）。
2. Syhunt Hybrid のホームページ `https://127.0.0.1:8018/syhunt/` を開き、Dynamic の **New Scan** ボタンをクリックします。<br>![](../../images/dynamic_icon.png)
3. 対象 URL として `http://127.0.0.1/syhunt/vulndemo` を入力します。<br>![](../../images/vulndemo_target.png)
4. 推奨設定ですべての脆弱性をチェックする **Application Scan (Default)** スキャン方式を選択します。
5. **Start Scan** をクリックします。

<a id="D2"></a>

### D2. ブラウザーで手動ログインし、アクセス制限のある Web サイトをスキャンする

**操作:** Web フォーム認証を使用する <http://127.0.0.1/syhunt/restricted> をスキャンします。

**期待される結果:** スキャンが完了すると、**Vulnerabilities** タブに 001 から 003 までのすべてのテストケースが表示されます。

[![](../../images/poctestplan_d2.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d2.png)

**手順:**

1. Prey Server が動作していることを確認します（[Prey Server](#preyserver) を参照）。
2. [Syhunt Sandcat](../installation/install-windows.md#sandcat) ブラウザー拡張機能が有効になっていることを確認します。
3. ブラウザーで <http://127.0.0.1/syhunt/restricted> にアクセスします。
4. ユーザー名 **test**、パスワード **CUBPzjVy** でログインします。
5. ブラウザーのツールバーにある Syhunt Sandcat アイコンをクリックし、**Scan This Site** をクリックします。<br>![](../../images/sandcat_scanthissite.png)
6. Web サイトのスクリーンショットと緑色の **Session Ready** メッセージが表示された画面が開きます。
7. **Application Scan (Default)** スキャン方式を選択します。
8. **Start Scan** をクリックします。

<a id="D3"></a>

### D3. 自動ログインし、アクセス制限のある Web サイトをスキャンする

**操作:** HTTP Basic 認証を使用する <http://127.0.0.1/syhunt/restricted_b> をスキャンします。

**期待される結果:** スキャンが完了すると、結果に 001 から 003 までのすべてのテストケースが表示されます。

[![](../../images/poctestplan_d3.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d3.png)

**手順:**

1. Prey Server が動作していることを確認します（[Prey Server](#preyserver) を参照）。
2. `https://127.0.0.1:8018/syhunt/` を開き、Dynamic の **New Scan** ボタンをクリックします。<br>![](../../images/dynamic_icon.png)
3. 対象 URL として `http://127.0.0.1/syhunt/restricted_b` を入力します。<br>![](../../images/poctestplan_d3b.png)
4. **Application Scan (Default)** スキャン方式を選択します。
5. **Preferences** をクリックします。<br>![](../../images/poctestplan_d3c.png)
6. **Authentication** タブで、**Authentication** を **Basic** に設定します。
7. ユーザー名 **test**、パスワード **test** を入力し、**Save** をクリックします。
8. **Start Scan** をクリックします。

<a id="D4"></a>

### D4. Web サイトのマッピングのみを行う（JavaScript 実行を伴うクロールテスト）

**操作:** <http://test.syhunt.com/spider> をクロールします。

**期待される結果:** スキャンが完了したら、左サイドバーのサイトツリーを展開すると、`/passed/` ディレクトリ配下の 001 から 009 までのすべてのテストケースを含むサイト構造が表示されます。

![](../../images/spidertest_sitetree.png)

**手順:**

1. `https://127.0.0.1:8018/syhunt/` を開き、Dynamic の **New Scan** ボタンをクリックします。<br>![](../../images/dynamic_icon.png)
2. 対象 URL として `http://test.syhunt.com/spider` を入力します。<br>![](../../images/spidertest_target.png)
3. **Spider Only** スキャン方式を選択します。
4. **Start Scan** をクリックします。

<a id="D5"></a>

### D5. 増分動的スキャンを実行する

**操作:** <http://127.0.0.2/syhunt/vulndemo> を 2 回スキャンします。

**期待される結果:** 1 回目のスキャンは約 4 分、2 回目はその約半分（約 2 分）かかります。各スキャンの後、結果に 001 から 012 までのすべてのテストケースが表示されます。

[![](../../images/poctestplan_d5.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d5.png)

**手順:**

1. [D1](#D1) の手順に従いますが、`127.0.0.1` では増分スキャンが有効になっていないため、対象として `127.0.0.1` の代わりに `127.0.0.2` を使用します。
2. 同じ手順を繰り返して、`127.0.0.2` を 2 回目にスキャンします。

<a id="D6"></a>

### D6. 動的スキャンを同時に実行する

**操作:** <http://127.0.0.1/syhunt/vulndemo> に対して 2 つのスキャンを同時に実行します。

**期待される結果:** スキャンが完了すると、各スキャンの **Vulnerabilities** タブに 001 から 012 までのすべてのテストケースが表示されます。右サイドバーには、各スキャンのステータスが赤色で表示されます。

[![](../../images/poctestplan_d6.png)](https://www.syhunt.com/pub/screenshots/poctestplan/d6.png)

**手順:**

1. [D1](#D1) の手順に従います。
2. スキャンが終了する前に Syhunt Hybrid のホーム画面に戻り、[D1](#D1) の手順 2 から 5 を繰り返して、同じ対象に対する 2 つ目のスキャンを開始します。

## フェーズ 2: ソースコード監査

<a id="S1"></a>

### S1. ローカルのソースコードファイルをスキャンする

**操作:** ユーザーインターフェースから、ローカルのアーカイブに対するコードスキャンを開始します。

**期待される結果:** スキャンが完了すると、**Vulnerabilities** タブに 001 から 009 までのすべてのテストケースが表示されます。

**手順:**

1. ブラウザーで <https://github.com/syhunt/vulnphp/archive/master.zip> をダウンロードします。
2. Syhunt Hybrid のホームページを開き、Code の **New Scan** ボタンをクリックします。<br>![](../../images/code_icon.png)
3. **File** タブで **Choose File** をクリックし、ダウンロードした `master.zip` ファイルを選択します。
4. **Code Scan (Default)** スキャン方式が選択されていることを確認します。
5. **Start Scan** をクリックします。

このテストは、他の言語の脆弱なサンプルでも繰り返すことができます（テストケースの数はアーカイブによって異なります）。

| 言語 | アーカイブ |
|---|---|
| Java | <https://github.com/syhunt/vulnjava-wavsep/archive/master.zip> |
| Lua | <https://github.com/syhunt/vulnlua/archive/master.zip> |
| PHP | <https://github.com/syhunt/vulnphp/archive/master.zip> |

<a id="S2"></a>

### S2. リモートの Git リポジトリをスキャンする

**操作:** リモートの Git リポジトリに対するコードスキャンを開始します。

**期待される結果:** スキャンが完了すると、結果に 001 から 009 までのすべてのテストケースが表示されます。

**手順:**

1. Syhunt Hybrid のホームページを開き、Code の **New Scan** ボタンをクリックします。<br>![](../../images/code_icon.png)
2. プロジェクト URL として `https://github.com/syhunt/vulnphp.git` を入力します。
3. **Code Scan (Default)** スキャン方式が選択されていることを確認します。
4. **Start Scan** をクリックします。

このテストは、他の言語のリポジトリでも繰り返すことができます（テストケースの数はリポジトリによって異なります）。

| 言語 | リポジトリ |
|---|---|
| Java | `https://github.com/syhunt/vulnjava-wavsep.git` |
| Lua | `https://github.com/syhunt/vulnlua.git` |
| PHP | `https://github.com/syhunt/vulnphp.git` |

## フェーズ 3: 連携

<a id="N1"></a>

### N1. コマンドラインからコードスキャンを開始する

**操作:** コマンドラインインターフェースから <https://github.com/syhunt/vulnphp> をスキャンします。

**期待される結果:** スキャンが完了すると、結果に 001 から 009 までのすべてのテストケースが表示されます。

**手順:**

1. Syhunt Hybrid のインストールフォルダーでコマンドプロンプトを開きます（[コマンドライン](../integrations/command-line.md#intro)を参照）。
2. 次を実行します。

   ```
   scancode https://github.com/syhunt/vulnphp.git
   ```

<a id="N2"></a>

### N2. コマンドラインから動的スキャンを開始する

**操作:** コマンドラインインターフェースから <http://127.0.0.1/syhunt/vulndemo> をスキャンします。

**期待される結果:** スキャンが完了すると、結果に 001 から 012 までのすべてのテストケースが表示されます。

**手順:**

1. Prey Server が動作していることを確認します（[Prey Server](#preyserver) を参照）。
2. Syhunt Hybrid のインストールフォルダーでコマンドプロンプトを開きます（[コマンドライン](../integrations/command-line.md#intro)を参照）。
3. 次を実行します。

   ```
   scanurl 127.0.0.1/syhunt/vulndemo
   ```

<a id="N3"></a>

### N3. 報告された脆弱性から課題管理システムの課題を作成する

**操作:** 報告された脆弱性から GitHub の Issue を作成します。

**期待される結果:** GitHub コネクターを追加して脆弱性を送信すると、その脆弱性が GitHub リポジトリに Issue として表示されます。

**手順:**

1. GitHub アカウントをお持ちでない場合は作成し、テスト用のリポジトリを作成します。
2. [課題管理システム](../integrations/issue-trackers.md)の説明に従って、Syhunt に GitHub コネクターを追加します。
3. メニューから **Scans** を開きます。<br>![](../../images/menu_scans.png)
4. ステータスが **Vulnerable** のスキャンをクリックし、**Vulnerabilities** タブに切り替えます。
5. GitHub に送信する脆弱性を選択します。
6. **Send To → *コネクター名*** をクリックして送信します。<br>![](../../images/trackers_sendto.png)

<a id="N4"></a>

### N4. F5 BIG-IP ASM 互換のエクスポートを生成する

**操作:** スキャンの ASM エクスポートファイルを生成します。

**期待される結果:** **Download** をクリックすると、ブラウザーで互換 XML ファイルが開きます。このファイルは BIG-IP ASM にインポートできます。

**手順:**

1. メニューから **Scans** を開きます。<br>![](../../images/menu_scans.png)
2. ステータスが **Vulnerable** のスキャンを右クリックし、**Generate Report** を選択します。
3. **Complete** レポートテンプレートを選択します。
4. **Format** を **XML ASM generic scanner format** に設定します。
5. **Generate** をクリックし、続いて **Download** をクリックします。

## フェーズ 4: レポート

<a id="R1"></a>

### R1. 標準 HTML レポートを生成する

**操作:** 脆弱性を CVSS 3 で並べ替えて、スキャンのレポートを生成します。

**期待される結果:** **Generate** をクリックすると、ブラウザーで HTML レポートをダウンロードできます。

![](../../images/report.png)

**手順:**

1. メニューから **Scans** を開きます。<br>![](../../images/menu_scans.png)
2. ステータスが **Vulnerable** のスキャンをクリックし、**Vulnerabilities** タブに切り替えて **Export** をクリックします。
3. **Standard** レポートテンプレートがまだ選択されていない場合は選択します。
4. **CVSS** 並べ替え方式がまだ選択されていない場合は選択します。
5. **Generate**（タブの左下隅）をクリックし、続いて **Download** をクリックします。

<a id="R2"></a>

### R2. 完全版 HTML レポートを生成する

**操作:** 脆弱性を CVSS 3 で並べ替えて、スキャンの完全版レポートを生成します。

**期待される結果:** **Generate** をクリックすると、ブラウザーで HTML レポートをダウンロードできます。

**手順:**

1. メニューから **Scans** を開きます。<br>![](../../images/menu_scans.png)
2. ステータスが **Vulnerable** のスキャンをクリックし、**Vulnerabilities** タブに切り替えて **Export** をクリックします。
3. **Complete** レポートテンプレートを選択します。
4. **CVSS** 並べ替え方式がまだ選択されていない場合は選択します。
5. **Generate**（タブの左下隅）をクリックし、続いて **Download** をクリックします。

<a id="R3"></a>

### R3. スキャン結果を XML でエクスポートする

**操作:** スキャンの XML 結果ファイルを生成します。

**期待される結果:** **Download** をクリックすると、ブラウザーで XML 結果ファイルをダウンロードできます。

![](../../images/xmlexport.png)

**手順:**

1. メニューから **Scans** を開きます。<br>![](../../images/menu_scans.png)
2. ステータスが **Vulnerable** のスキャンをクリックし、**Vulnerabilities** タブに切り替えて **Export** をクリックします。
3. **Complete** レポートテンプレートを選択します。
4. 出力形式を **XML** に設定します。
5. **Generate** をクリックし、続いて **Download** をクリックします。

<a id="R4"></a>

### R4. 報告された脆弱性を編集する

**操作:** 報告された脆弱性の詳細を編集します。

**期待される結果:** 脆弱性の編集画面が開きます。変更を保存した後に生成するレポートには、編集した情報が含まれます。

![](../../images/hybrid_vulnerability_edit.png)

**手順:**

1. メニューから **Scans** を開きます。<br>![](../../images/menu_scans.png)
2. ステータスが **Vulnerable** のスキャンをクリックし、**Vulnerabilities** タブに移動します。
3. 脆弱性をクリックします。詳細画面が開きます。
4. **Notes** タブでメモを追加します。
5. **Save** をクリックします。

<a id="R5"></a>

### R5. スキャン間の比較レポートを生成する

**操作:** 2 つのスキャンを比較するレポートを生成します。

**期待される結果:** 生成されたレポートは比較画面と一致し、テストケース 007 から 009 が削除済みとして表示されます。

[![](../../images/poctestplan_r5.png)](https://www.syhunt.com/pub/screenshots/poctestplan/r5.png)

**手順:**

1. [S1](#S1) の手順に従いますが、アーカイブをフォルダーに展開し、そのフォルダーをスキャンします。
2. スキャンが完了したら、そのフォルダーからテストケース 007 から 009 を削除します。
3. フォルダーを再度スキャンします。
4. メニューから **Scans** を開きます。<br>![](../../images/menu_scans.png)
5. 最新の 2 つのスキャンを選択し、画面上部の **Compare** をクリックします。<br>![](../../images/sesman_comparison2.png)
