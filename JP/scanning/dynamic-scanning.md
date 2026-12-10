# 動的スキャン (DAST)

> **対象:** Syhunt Dynamic 7.2

**目次**

- [動的スキャンの実行方法](#dynamic_begin)
- [ブラウザーでの手動ログイン](#manuallogin)
- [コマンドラインからのスキャン](#cli)
- [IPv6 アドレスのスキャン](#ipv6)
- [脆弱性が報告されないようにする](#advanced_vulnignore)
- [スキャン前の要件](#dynscanreq)
- [関連ガイド](#related)

<a id="begin"></a>
<a id="dynamic_begin"></a>

## 動的スキャンの実行方法

標準的な動的スキャン（ブラックボックススキャンとも呼ばれます）では、Syhunt が Web アプリケーションにデータを注入し、その応答を分析して、コードが特定の Web アプリケーション攻撃に対して脆弱かどうかを判定します。

<a id="languages"></a>

### 主な対応言語

ASP (Classic) · ASP.NET · Java / JSP · JavaScript · Lua · Perl · PHP · Python · Ruby

<a id="languagesend"></a>

### スキャンの実行

次の手順に従って動的スキャンを実行し、脆弱性レポートを生成します。

1. ⚠️ [スキャン前の要件](#dynscanreq)を満たしており、対象をスキャンする権限があることを確認します。
2. まだの場合は、[Web UI を有効化](../installation/web-ui.md#firststeps)します。
3. Syhunt Web UI で、Dynamic の **New Scan** ボタンをクリックします。<br>![](../../images/dynamic_icon.png)
4. スキャンする Web サイトの URL を入力します。<br>![](../../images/dynamic_targetdef.png)
5. スキャン方式を選択します。推奨設定ですべての脆弱性をチェックする **Application Scan (Default)** をお勧めします。各方式については[スキャン方式](hunt-methods.md)で説明しています。
6. *（任意）* **Preferences** をクリックします。**Technologies** タブで、対象の Web サイトで使用されている技術を選択します。同じ画面で、サイト固有のその他の設定も変更できます。設定を確認し、**Save** をクリックします。
7. エンジンモードを選択するか、デフォルトのモードをそのまま使用します。[エンジンモード](engine-modes.md)を参照してください。
8. **Start Scan** をクリックします。

スキャンが完了したら、**View Report** をクリックして結果を HTML レポートとして開くか、**Export** をクリックして任意の形式でダウンロードします。

![](../../images/dynamic_genreport.png)

<a id="manuallogin"></a>

### ブラウザーでの手動ログイン

[Syhunt Sandcat を使用した手動認証スキャンの実行方法](authenticated-scanning.md#auth_manual)を参照してください。

<a id="cli"></a>

### コマンドラインからのスキャン

[コマンドライン: 動的スキャン](../integrations/command-line.md#cli_dynamic_begin)を参照してください。

<a id="ipv6"></a>

### IPv6 アドレスのスキャン

Syhunt Dynamic は IPv6 の対象を完全にサポートしています。アドレスを角かっこで囲んでください。例:

```
http://[2001:4860:0:2001::68]/index.php
```

<a id="advanceddyn"></a>
<a id="advanced_vulnignore"></a>

## 脆弱性が報告されないようにする

除外 ID または除外ルールを使用して、特定の脆弱性が報告されないようにすることができます。

1. メニューから **Targets** を開き、<br>![](../../images/menu_targets.png)<br>一覧から対象をクリックします。
2. **Manage** タブに移動します。
3. **Exclusions** グループで **Vulnerabilities** をクリックします。
4. 除外 ID またはルールを入力し、**Add** をクリックします。

![](../../images/dynamic_ignorelist.png)

レポート内の各脆弱性エントリの末尾には、その除外 ID が記載されています。除外 ID は、検出結果を抑制する最も簡単で推奨される方法です。より広範なシナリオには、[除外ルール](ignore-rules.md)を記述することもできます。

よくある質問については、[よくある質問](../getting-started/faq.md#dynamic_begin)を参照してください。

<a id="dynscanreq"></a>
<a id="dynscanreq_begin"></a>

## スキャン前の要件

1. ⚠️ **このソフトウェアは、システム管理者または対象の責任者のみが使用してください。直接管理していない Web サイトはスキャンしないでください。**
   - 管理していない Web サイトをスキャンする必要がある場合は、事前にその所有者または管理者から書面による許可を得てください。
   - スキャンの前に、Web サイトのソースコードとデータベースをバックアップすることをお勧めします。まれに、安全でない脆弱な Web サイトに対するインジェクションテストによって、データベースが汚染されたり、サイトの動作に影響するようにファイルが変更されたりすることがあります。
2. [インターネット接続の要件](../installation/install-windows.md#sysreq_net)を満たしていることを確認します。
3. スキャンを開始する前に、[Syhunt EULA](https://www.syhunt.com/en/?n=Legal.EULA) を読んで同意します。

<a id="dynscanreq_end"></a>
<a id="related"></a>

## 関連ガイド

- [スキャン方式](hunt-methods.md): 適切なスキャン方式を選びます。
- [認証付きスキャン](authenticated-scanning.md): ログインが必要な領域をスキャンします。
- [スキャンのスケジュール設定](scheduling.md): スキャンを自動的に実行します。
- [レポート](reporting.md): レポートをカスタマイズします。
- [技術仕様](../reference/technical-specifications.md#specsbegin): システム要件。
