# 課題管理システム

> **対象:** Syhunt Hybrid 7.2

**目次**

- [GitHub Issues](#tracker_github)
- [GitLab Issues](#tracker_gitlab)
- [Jira](#tracker_jira)
- [課題管理システムへの脆弱性の送信](#tracker_submit)
- [トラッカー設定項目の短縮名](#shortnames)

Syhunt で課題管理システム（トラッカー）を設定すると、ワンクリックで脆弱性をプロジェクトに送信できます。トラッカーは Web UI で*コネクター*として作成します。[コマンドライン](command-line.md#cli_trackers)から管理することもできます。

<a id="tracker_github"></a>
<a id="tracker_githubbegin"></a>

## GitHub Issues

**1. `repo` スコープを持つ個人用アクセストークンを作成します**（まだ持っていない場合）。

1. GitHub にログインします。
2. アバター（右上隅）をクリックし、**Settings** を選択します。
3. 左側のメニューを下にスクロールし、**Developer settings** を選択します。
4. **Personal access tokens** を選択し、**Generate new token** を選択します。
5. 必要に応じて、トークンのメモを入力します。
6. `repo` スコープを選択します。
7. **Generate token** をクリックします。
8. トークンを安全な場所に保管します。ページから移動したり、ページを更新したりすると、トークンは二度と表示できません。

**2. GitHub トラッカーを追加します。**

1. Web UI で **Connectors** を開きます。<br>![](../../images/menu_connectors.png)
2. **Add** をクリックします。<br>![](../../images/connector_add.png)
3. トラッカーの名前（例: `MyProjectName`）を入力します。
4. 種類を **GitHub** に設定します。
5. **Create** をクリックし、続いて **Close** をクリックします。
6. 一覧で新しいトラッカーをクリックします。設定画面が開きます。
7. GitHub プロジェクトを `owner/repo` の形式で入力します。
8. 個人用アクセストークンを入力し、**Save** をクリックします。
9. トラッカーを再度開き、**Run Test** をクリックします。<br>![](../../images/webui_runtest_button.png)

すべて正しく設定されていれば、`https://github.com/<owner>/<repo>/issues` にテスト用の Issue が作成されます。そうでない場合は、エラーメッセージに修正すべき点が表示されます。

<a id="tracker_gitlab"></a>
<a id="tracker_gitlabbegin"></a>

## GitLab Issues

> [!TIP]
> Syhunt を GitLab CI および GitLab セキュリティダッシュボードと連携させる方法については、[GitLab](gitlab.md) を参照してください。

**1. `api` スコープを持つ個人用アクセストークンを作成します**（まだ持っていない場合）。

1. GitLab にログインします。
2. アバター（右上隅）をクリックし、**Settings** を選択します。
3. User Settings メニューで **Access Tokens** を選択します。
4. 名前と、必要に応じて有効期限を入力します。
5. `api` スコープを選択します。
6. **Create personal access token** をクリックします。
7. トークンを安全な場所に保管します。ページから移動したり、ページを更新したりすると、トークンは二度と表示できません。

**2. GitLab トラッカーを追加します。**

1. Web UI で **Connectors** を開きます。<br>![](../../images/menu_connectors.png)
2. **Add** をクリックします。<br>![](../../images/connector_add.png)
3. トラッカーの名前（例: `MyProjectName`）を入力します。
4. 種類を **GitLab** に設定します。
5. **Create** をクリックし、続いて **Close** をクリックします。
6. 一覧で新しいトラッカーをクリックします。設定画面が開きます。
7. GitLab プロジェクトを `owner/repo` の形式で入力します。
8. GitLab サーバーの URL（例: `https://gitlab.com/` または独自サーバーの URL）を入力します。
9. 個人用アクセストークンを入力し、**Save** をクリックします。
10. トラッカーを再度開き、**Run Test** をクリックします。<br>![](../../images/webui_runtest_button.png)

すべて正しく設定されていれば、`https://<gitlab_server>/<owner>/<repo>/issues` にテスト用の Issue が作成されます。そうでない場合は、エラーメッセージに修正すべき点が表示されます。

<a id="tracker_gitlabend"></a>
<a id="tracker_jira"></a>

## Jira

1. Web UI で **Connectors** を開きます。<br>![](../../images/menu_connectors.png)
2. **Add** をクリックします。<br>![](../../images/connector_add.png)
3. トラッカーの名前（例: `MyProjectName`）を入力します。
4. 種類を **JIRA** に設定します。
5. **Create** をクリックし、続いて **Close** をクリックします。
6. 一覧で新しいトラッカーをクリックします。設定画面が開きます。
7. 有効な Jira プロジェクト名を入力します。
8. Jira サーバーの URL（例: `http://<IP>:8080/`）を入力します。
9. 既定の課題タイプを使用しない場合は、有効な課題タイプ名を入力します。
10. Jira の認証情報（ユーザー名とパスワード）を入力し、**Save** をクリックします。
11. トラッカーを再度開き、**Run Test** をクリックします。<br>![](../../images/webui_runtest_button.png)

すべて正しく設定されていれば、Jira プロジェクトにテスト用の課題が作成されます。そうでない場合は、エラーメッセージに修正すべき点が表示されます。

<a id="tracker_submit"></a>

## 課題管理システムへの脆弱性の送信

1. 実行中のスキャンの **Vulnerabilities** タブを開くか、**Scans** を開いて一覧からスキャンをクリックし、その **Vulnerabilities** タブに移動します。
2. 1 つ以上の脆弱性を選択し、**Send To** をクリックしてトラッカーを選択します。

   ![](../../images/trackers_sendto.png)

Syhunt は、検出された脆弱性の概要をトラッカーに自動的に送信することもできます。

- **スケジュールされたスキャン**から: スケジュール画面で設定した場合。
- **CLI** から: `scanurl` または `scancode` の `-tk` パラメーターを使用（[コマンドライン](command-line.md#cli_trackers_send)を参照）。
- **PowerShell** または **CI ワークフロー**から: `-tracker` パラメーターを使用。

```powershell
# PowerShell, existing tracker
Start-CodeScan -pfcond "medium" -tracker "YOURTRACKERNAME"

# PowerShell, tracker defined on the fly
Start-CodeScan -pfcond "medium" -tracker "?app=github###project=user/project###token=YOURTOKEN"

# GitHub Actions workflow, tracker defined on the fly
Start-CodeScan -pfcond "medium" -tracker "?app=github###project=${{ github.repository }}###token=${{ secrets.GITHUB_TOKEN }}"
```

<a id="shortnames"></a>

## トラッカー設定項目の短縮名

`-tk` または `-tracker` で[トラッカーの設定項目](../reference/preferences.md#prefs_tracker)を渡す場合は、以下の短縮名を使用します。短縮名のない設定は、これらのパラメーターでは設定できません。

| 短縮名 | 設定項目 ID | 型 |
|---|---|---|
| `app` | `tracker.defaultapp` | string |
| `project` | `tracker.project.name` | string |
| `token` | `tracker.auth.token.encrypted` | string |
| `from` | `tracker.message.from` | string |
| `to` | `tracker.message.tolist` | string |
| `subject` | `tracker.message.subject` | string |
| `notifyonfailonly` | `tracker.notifyonfailonly` | boolean |
| `apiurl` | `tracker.api.url` | string |

**DefectDojo 固有:**

| 短縮名 | 設定項目 ID | 型 |
|---|---|---|
| `producttypename` | `tracker.scan.producttypename` | string |
| `testtitle` | `tracker.scan.testtitle` | string |
| `engagementname` | `tracker.scan.engagementname` | string |
| `productname` | `tracker.scan.productname` | string |
| `minseverity` | `tracker.scan.minseverity` | string |
| `pushtojira` | `tracker.scan.pushtojira` | boolean |
| `verified` | `tracker.scan.verified` | boolean |
| `closeoldfindings` | `tracker.scan.closeoldfindings` | boolean |
| `skipduplicates` | `tracker.scan.skipduplicates` | boolean |
| `active` | `tracker.scan.active` | boolean |
| `autocreatecontext` | `tracker.scan.autocreatecontext` | boolean |
