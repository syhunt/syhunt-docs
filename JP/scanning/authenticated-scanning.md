# 認証付きスキャン

> **対象:** Syhunt Dynamic 7.2.0.24

**目次**

- [はじめに](#intro)
- [利用可能な認証方式](#methods)
- [バージョン 7.2 の新機能](#whatsnew)
- [認証の設定とテスト](#auth_various)
- [ログイン手順の記録 (Recorder)](#auth_recorder)
- [手動ログインによるスキャン (Sandcat)](#auth_manual)
- [Selenium ベースの認証](#auth_selenium)
- [認証付きのスケジュールされたスキャン](#auth_scheduled)
- [コマンドラインからの認証付きスキャン](#auth_cli)
- [フォームの自動入力のカスタマイズ](#autocomplete)
- [誤ったログアウトの防止](#prevlogout)
- [クライアント SSL 証明書の使用](#clientcerts)

<a id="intro"></a>

## はじめに

バージョン 7.2 以降、Syhunt Dynamic は **Standard**、**Recorder**、**Selenium-Auto**、**Selenium-JS**、**Smart**、**Basic**、**Bearer**、**Digest**、**NTLM**、**Manual** という幅広い認証方式に対応しています。

ほとんどの方式は自動化されています。Syhunt Dynamic は、Target Preferences 画面で設定された認証情報と設定を使用してログインします。方式に応じて、ログインフォームの自動検出、記録されたブラウザーでのログインの再生、Selenium スクリプトの実行、または HTTP 認証メカニズムの使用を行います。方式が対応している場合、Syhunt Dynamic は認証済みセッションを監視し、セッションが失われると自動的に再ログインします。

**手動認証**では、Syhunt Sandcat ブラウザー拡張機能を使用して、Edge または Chrome ですでにログインしているブラウザーセッションからスキャンを開始します。Syhunt Dynamic はスキャン中ずっとそのセッションを監視し、スキャンが終了する前にセッションが失われたかどうかを報告します。

<a id="methods"></a>

## 利用可能な認証方式

| 方式 | 説明 |
|---|---|
| **None** | 認証は無効です。 |
| **Standard** | ブラウザーセッションを使用せず、直接 HTTP リクエストを送信する従来のフォームベースのログイン。 |
| **Smart** | まず Selenium-Auto を試し、必要に応じて Standard にフォールバックします。 |
| **[Recorder](#auth_recorder)** | Edge、Chrome、またはその他の Chromium ベースのブラウザーで記録したログイン手順を再生します。 |
| **[Pre (Manual)](#auth_manual)** | Syhunt Sandcat 拡張機能を介して、Edge または Chrome でログインしたブラウザーセッションを使用します。他の方式と異なり、Target Preferences 画面で設定するのではなく、Sandcat から開始します。 |
| **[Selenium-Auto](#auth_selenium)** | Selenium のログインスクリプトを自動的に生成して実行します。コーディングは不要です。 |
| **[Selenium-JS](#auth_selenium)** | ユーザーが用意した Node.js のカスタムログインスクリプトを実行します。セキュリティ上の理由から、スクリプトは CLI からのみ入力できます。 |
| **Bearer** | Bearer トークンでリクエストを認証します。REST サービス、Web API、モバイルアプリ、最新の Web アプリケーションで一般的です。 |
| **Basic** | HTTP Basic 認証。 |
| **Digest** | HTTP Digest 認証。 |
| **NTLM** | Windows や Active Directory 環境で一般的な NTLM 認証。 |

<a id="whatsnew"></a>

## バージョン 7.2 の新機能

バージョン 7.2 では、Syhunt Dynamic の認証フレームワークを大幅に刷新した **Syhunt Authenticator 2.0** が導入されました。

- **すべての方式を 1 つのモジュールで。** 以前のオーセンティケーターは主に Selenium ベースのログインを扱っていましたが、現在はすべての認証方式を管理し、より一貫した設定操作を実現しています。
- **設定場所を 1 か所に。** これまで Web フォーム認証とサーバーサイドの方式（Basic、Digest、NTLM）に分かれていた設定が、Target Preferences 画面にまとめられました。
- **新しい方式:**
  - **Recorder**: ブラウザーでのログイン手順を記録して再生します。
  - **Smart**: 互換性を高めるために Selenium-Auto と Standard を組み合わせます。
  - **Selenium-Auto**: コードを書かずに Selenium のログインスクリプトを生成して実行します。
  - **Selenium-JS**: Node.js で書かれたカスタムログインスクリプトを実行します。
- **削除された方式。** 従来の **Selenium-Python** 方式と **AI-Powered** 方式は廃止されました。別途 Python 環境やサードパーティの依存関係をインストール・保守する必要がなくなり、外部コンポーネントやソフトウェアサプライチェーン攻撃へのリスクも低減されます。Selenium-Auto は AI-Powered ログインに代わるもので、Python や AI との連携を必要とせずに、ほぼ同じように動作します。

その結果、よりシンプルで安全な、Syhunt Dynamic のスキャンワークフローとより緊密に統合された認証設定が実現しました。

<a id="auth_various"></a>

## 認証の設定とテスト

1. Web UI で **Targets** 画面を開きます。<br>![](../../images/menu_targets.png)
2. URL がまだターゲットの一覧にない場合は追加します。<br>![](../../images/target_add.png)
3. ターゲットを開き、**Authentication** タブに移動します。<br>![](../../images/target_auth_tab.png)
4. 認証方式を選択します。
5. 認証情報を入力します。
6. **Run Test** をクリックして、認証が機能することを確認します。<br>![](../../images/webui_runtest_button.png)
   - 成功すると、**Success** メッセージとログイン後のページのスクリーンショットが表示されます。<br>![](../../images/target_auth_success.png)
   - 失敗すると、**Failed** メッセージとデバッグログが表示されます。

方式ごとの手順については、[Recorder](#auth_recorder)、[Selenium](#auth_selenium)、または[手動ログイン](#auth_manual)を参照してください。

<a id="auth_recorder"></a>

## ログイン手順の記録 (Recorder)

**Recorder** 方式では、Syhunt Dynamic は Edge、Chrome、またはその他の Chromium ベースのブラウザーで記録されたログインを再生してログインします。スクリプトを書く代わりに、自分がログインする操作を記録し、その記録を JSON としてエクスポートして Target Preferences 画面に貼り付けます。Syhunt Dynamic は、スキャン中にログインが必要になるたびに記録された手順を再生します。

> [!NOTE]
> **Linux ユーザーの方へ:** 記録中に入力ミスを修正するために Backspace キーを使用しないでください。入力を間違えた場合は、記録をやり直してください。私たちのテストでは、Backspace のキー入力を含む記録が Linux で正しく再生されないことがありました。

**1. ログインを記録する**

1. Edge、Chrome、またはその他の Chromium ベースのブラウザーで、スキャンする Web サイトにアクセスします。
2. ページを右クリックし、**Inspect**（メニューの一番下）を選択します。<br>![](../../images/recorder_inspect.png)
3. **Recorder** タブを開きます。<br>![](../../images/recorder_inspectrecorder.png)
4. **Create recording** をクリックします。<br>![](../../images/recorder_create.png)
5. 記録の名前を入力し、赤い **Start recording** ボタンをクリックします。<br>![](../../images/recorder_start.png)
6. 通常どおりログインします。
7. 完了したら、**End recording** をクリックします。<br>![](../../images/recorder_end.png)
8. ログアウトし、上部の **Replay** をクリックして、記録が正しく再生されることを確認します。<br>![](../../images/recorder_replay.png)
9. 画面右側の **Show code** をクリックします。<br>![](../../images/recorder_showcode.png)
10. JSON コードを手動で選択し、右クリックして **Copy** を選択します。

    > [!TIP]
    > *すべて選択* の後に *コピー* を使用しないでください。Chrome の UI の小さな不具合により、JSON 全体が選択されません。

**2. 記録を Syhunt に追加する**

1. Web UI で **Targets** 画面を開きます。<br>![](../../images/menu_targets.png)
2. ログイン URL がまだターゲットの一覧にない場合は追加します。<br>![](../../images/target_add.png)
3. ターゲットを開き、**Authentication** タブに移動します。<br>![](../../images/target_auth_tab.png)
4. **Recorder** を選択します。
5. JSON を **Recorded Login Sequence** フィールドに貼り付けます。<br>![](../../images/recorder_jsonenter.png)
6. **Run Test** をクリックして、Syhunt が記録を再生できることを確認します。<br>![](../../images/recorder_runtest.png)

<a id="auth_manual"></a>

## 手動ログインによるスキャン (Sandcat)

ブラウザー（Edge、Chrome、Brave、またはその他の Chromium ベースのブラウザー）に Syhunt Sandcat 拡張機能をインストールしておくと、対象の Web サイトにログインして確立したセッションを使用して、ブラウザーから直接スキャンを開始できます。

1. [Syhunt Sandcat](../installation/install-windows.md#sandcat) 拡張機能がインストールされ、有効になっていることを確認します。
2. ブラウザーで、スキャンする Web サイトにアクセスします。
3. 認証情報を使用してログインします。
4. ブラウザーのツールバーにある Sandcat アイコンをクリックし、**Scan This Site** をクリックします。<br>![](../../images/sandcat_scanthissite.png)
5. 新しい画面が開きます。緑色の **Session Ready** メッセージが表示されれば、セッションが取得されています。
6. **Start Scan** をクリックします。

レポートのセッション詳細のセクションには、手動で開始したセッションがスキャンの最初から最後まで維持されたかどうか（**Authenticated Session Maintained: Yes**）が表示されます。

<a id="auth_selenium"></a>

## Selenium ベースの認証

**1. ターゲットを設定する**

1. 上部メニューから **Targets** を開きます。<br>![](../../images/menu_targets.png)
2. URL がまだターゲットの一覧にない場合は追加します。<br>![](../../images/target_add.png)
3. URL をクリックします。Target Preferences 画面が開きます。
4. **Authentication** タブで、**Selenium-Auto** または **Selenium-JS** を選択します。Selenium-Auto はスクリプトを自動的に生成し、Selenium-JS はユーザーが作成したスクリプトを実行します。
5. ユーザー名とパスワードを入力します。
6. **Save** をクリックします。Target Preferences ウィンドウが閉じます。
7. **Selenium-JS** を選択した場合は、[CLI](../integrations/command-line.md) からスクリプトを入力します。例:

   ```
   scancore -tg:http://yourtargetapp.com -prefset:dynamic.formauth.script.seleniumjs.encrypted -fromfile:path/to/myseleniumscript.js
   ```

   スクリプトを作成する際の注意点:
   - ログインフォームに入力して送信する部分から書き始めます。
   - 先頭で `driver.get()` を、末尾で `driver.quit()` を呼び出さないでください。どちらも Syhunt が処理します。
   - Authentication タブで入力したユーザー名とパスワードには、プレースホルダー `@user@` と `@pass@` を使用します。例: `username_field.sendKeys('@user@')`、`password_field.sendKeys('@pass@')`。

**2. テストする**

1. 設定した URL を再度クリックし、**Run Test** をクリックします。<br>![](../../images/webui_runtest_button.png)
2. 画面上部に **Successful login** とログイン後のページのスクリーンショットが表示されれば、今後のスキャンに向けた設定は完了です。
3. 何度か再試行しても失敗する場合は、Selenium スクリプトを調整してもう一度試してください。

認証付きスキャンのレポートの上部には、ログイン後の対象のスクリーンショットと、セッションが最初から最後まで維持されたかどうかが表示されます。

<a id="auth_scheduled"></a>

## 認証付きのスケジュールされたスキャン

1. **Scans** 画面を開き、**Scheduled Scans** をクリックします。
2. スケジュールされた動的スキャンをクリックし、ターゲットフィールドの横にある **Preferences** ボタンをクリックします。
3. **Authentication** タブで認証方式を選択し、認証情報を入力します。

<a id="auth_cli"></a>

## コマンドラインからの認証付きスキャン

方法は 2 つあります。

- **A.** スキャンの開始時に `scanurl` に認証情報を渡す。
- **B.** 事前に `scancore` で認証情報を保存しておく。

方法 B のほうが、`scanurl` のコマンドラインにパスワードが露出しないため安全です。

```lua
-- Method A: form authentication specified when launching the scan.
-- The credentials are not stored in the Dynamic settings.
scanurl http://127.0.0.1 -atype:Form -auser:yourusername -apass:yourpassword

-- Method B: authentication stored for a specific website.
-- The credentials are saved in the Dynamic settings and reused in every scan of this target.
-- Available types: None, Smart, Standard, Basic, Bearer, Digest and Selenium-Auto.
-- None disables authentication.
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.type -v:Standard
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.username -v:myuser
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.password -vsecret
-- For Bearer authentication, set the token instead:
scancore -tg:http://127.0.0.1 -prefset:dynamic.formauth.token -vsecret
scanurl http://127.0.0.1
```

`-vsecret` を指定すると、値の入力を求められます（伏せ字で 2 回）。そのため、値がコマンドラインに表示されることはありません。[設定項目](../reference/preferences.md)を参照してください。

<a id="autocomplete"></a>

## フォームの自動入力のカスタマイズ

> [!NOTE]
> これは **Standard**、**Smart**、**Selenium-Auto** の各方式に適用され、主に高度なシナリオを想定しています。

Syhunt Dynamic は、ほとんどのアプリケーションでログインフォームのフィールドを自動的に検出して入力します。フォームで標準以外のフィールド名、カスタムコントロール、または自動的に識別できない追加のフィールドが使用されている場合にのみ、フィールドを手動で設定する必要があります。

たとえば、次のフォームには追加の隠しフィールドと標準以外の名前があります。

```html
<input name="ClientUTBox" id="ClientUTBox" type="hidden" value="1234">
<input name="ClientUNBox" id="ClientUNBox" type="text" class="InputBox"/>User Name
<input name="ClientPWBox" id="ClientPWBox" type="password" class="InputBox">Password
```

入力方法を Syhunt に指示するには:

1. 上部メニューから **Targets** を開きます。<br>![](../../images/menu_targets.png)
2. ターゲットの URL（一覧にすでに追加されている必要があります）をクリックします。Target Preferences 画面が開きます。
3. **Authentication** タブで **Optional** をクリックして、追加のオプションを表示します。
4. **Custom Fields** をクリックし、次の行を追加します。

   ```
   ClientUTBox=1234
   ClientUNBox=@syhunt_web_form_username
   ClientPWBox=@syhunt_web_form_password
   ```
5. **Save** をクリックしてカスタムフィールドを保存し、画面下部の **Save** をクリックします。

または、コマンドラインから同じフィールドを設定することもできます。

```
scancore -tg:"[targeturl]" -prefset:dynamic.formauth.fields.encrypted -v:[ClientUTBox=1234],[ClientUNBox=@syhunt_web_form_username],[ClientPWBox=@syhunt_web_form_password]
```

`@` で始まる値は内部変数で、Target Preferences 画面で入力したユーザー名とパスワードをそれらのフィールドに挿入します。完了したら **Run Test** をクリックし、設定した認証情報とカスタムフィールドでログインできることを確認します。

<a id="prevlogout"></a>

## 誤ったログアウトの防止

Syhunt Dynamic は、ほとんどのログアウトページを検出し、クロール中にそれらを回避します。万一ログアウトページにアクセスしても、通常は自動的に再ログインして処理を続行できます。

カスタムのログアウト URL や特殊なログアウトの仕組みを持つアプリケーションでは、ログアウトページを一覧に登録して、クローラーが完全に回避するようにできます。

1. **Targets** 画面を開きます。<br>![](../../images/menu_targets.png)
2. ターゲットを開きます。
3. **Crawling** タブに移動します。
4. **Exclusions** で **Logout URLs** をクリックし、ログアウト URL（例: `/getmeout.php`）を追加します。
5. **Save** をクリックします。ダイアログが閉じます。

<a id="clientcerts"></a>

## クライアント SSL 証明書の使用

対象がクライアント SSL 証明書を必要とする場合は、次のように設定します。

1. **Admin → Connectors** を開きます。
2. **Add** をクリックします。
3. **Type** を **Web Certificate** に設定し、証明書の名前を入力して **Create** をクリックします。
4. 一覧で新しい証明書をクリックします。Web Certificate 画面が開きます。
5. 証明書ファイルを選択し、**Save** をクリックします。
6. **Targets** 画面を開き、証明書が必要な Web サイトをクリックします。Target Preferences 画面が開きます。
7. **Advanced** タブの **Certificate** で、一覧から証明書を選択します。
