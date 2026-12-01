# スキャンのスケジュール設定

> **対象:** Syhunt Hybrid 7.2

<a id="begin"></a>
<a id="scheduling_begin"></a>

## スキャンをスケジュールする方法

1. まだの場合は、[Web UI を有効化](../installation/web-ui.md#firststeps)します。
2. Syhunt Web UI で **New → Scheduled Scan** をクリックします。<br>![](../../images/scheduler_new.png)
3. **Schedule New** 画面が開きます。
4. **General** タブで、スケジュールするスキャンの名前（例: `MyScan`）を入力し、対象の詳細を入力して、スキャン方式を選択します。
5. **Report** タブで、レポート生成のオプションを設定します。
6. **Schedule** タブで、スキャンを実行するタイミングを定義します。<br>![](../../images/scheduler_scheduletab.png)
7. **Save** をクリックします。
8. `https://127.0.0.1:8018/syhunt/?n=scanschedule` のスケジュールされたスキャンの一覧に、新しいスケジュールが表示されることを確認します。

## レポートのメール送信

**1. Email コネクターを作成する**

1. Web UI の上部メニューで **Connectors** をクリックします。<br>![](../../images/menu_connectors.png)
2. **Add** をクリックします。**New Connector** 画面が開きます。
3. コネクターの名前（例: `MyEmail`）を入力します。
4. **Type** を **Email** に設定します。
5. **Create** をクリックし、成功メッセージが表示されたら **Close** をクリックします。

**2. コネクターを設定する**

1. 作成したコネクターをクリックします。設定画面が開きます。
2. 送信者と受信者のメールアドレスを入力します。
3. SMTP ホストと認証情報を入力します。
4. **Save** をクリックします。

**3. スケジュールされたスキャンにコネクターを関連付ける**

1. 上部メニューから **Scans** を開き、**Scheduled Scans** をクリックします。
2. レポートをメールで送信したいスケジュールされたスキャンをクリックします。設定ダイアログが開きます。
3. **Notifications** タブで、**Email the report when the scan is finished** を選択します。<br>![](../../images/scheduler_emailtab.png)
4. 一覧からメールコネクター（上のスクリーンショットでは `MyEmail`）を選択します。
5. **Save** をクリックします。

## 結果の確認

過去のスキャンや実行中のスキャンの結果は、いつでも確認できます。Syhunt Hybrid のホームページを開き、上部メニューの **Scans** をクリックしてください。


<a id="end"></a>
