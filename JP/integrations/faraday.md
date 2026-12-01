# Faraday

> **対象:** Syhunt Hybrid 7.2

![](../../images/faraday_screenshot.png)

[Faraday](https://faradaysec.com/) を使用すると、チームはアタックサーフェスを 1 か所で管理しながら、脆弱性管理の主要な手順を自動化・高速化できます。本来であれば膨大な数になるセキュリティツールと手順を、1 つのシンプルなプロセスにまとめます。

Syhunt は Faraday サーバーの API に接続し、SAST または DAST の結果を自動的に送信できます。また、Faraday には Syhunt プラグインが付属しているため、Faraday の Web UI、CLI、REST API から Syhunt の結果をアップロードすることもできます。

## 結果の自動送信

**1. Faraday コネクターを作成する**

1. Web UI の上部メニューで **Connectors** をクリックします。<br>![](../../images/menu_connectors.png)
2. **Add** をクリックします。**New Connector** 画面が開きます。
3. コネクターの名前（例: `MyFaraday`）を入力します。
4. **Type** を **Faraday** に設定します。
5. **Create** をクリックし、成功メッセージが表示されたら **Close** をクリックします。

**2. 設定する**

1. 一覧でコネクターをクリックします。設定画面が開きます。
2. Faraday サーバーの URL（例: `https://yourdashboard.apps.faradaysec.com/`）を入力します。
3. ワークスペース名を入力します。空欄の場合は `my_workspace` が使用されます。
4. ユーザー名とパスワードを入力します。
5. **Save** をクリックします。

**3. テストする**

一覧でコネクターをクリックし、**Run Test** を選択します。すべて正しく設定されていれば、Faraday のダッシュボードにテストスキャンが表示されます。そうでない場合は、エラーメッセージに修正すべき点が表示されます。

**4. スキャンに関連付ける**

- **CLI:** `-tk:<connectorname>` を指定します。
- **スケジュールされたスキャン:** スケジュールされたスキャンの設定の **Notifications** タブで、**Issue Tracker #1** または **#2** にコネクターを選択します。

### CLI からのコネクターの作成

```lua
-- Add a Faraday tracker
scancore -tracker:add
-- Enter the type (Faraday) and a name for the tracker, then press Enter.

-- Configure it
scancore -tracker:set to:mytrackername -key:api.url -v:"https://yourdashboard.apps.faradaysec.com/"
scancore -tracker:set to:mytrackername -key:auth.username.encrypted -v:yourusername
scancore -tracker:set to:mytrackername -key:auth.password.encrypted -vsecret

-- Test it
scancore -tracker:send -tid:TEST -to:mytrackername
```
