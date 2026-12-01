# DefectDojo

> **対象:** Syhunt Hybrid 7.2

![](../../images/defectdojo_screenshot.png)

[DefectDojo](https://www.defectdojo.org/) は、アプリケーションセキュリティの脆弱性管理を自動化します。サードパーティの検出結果のインポート、マージと重複排除、Jira との連携、テンプレート、レポート生成、セキュリティメトリクスなどの機能により、セキュリティテストを効率化します。

バージョン 6.9.17 以降、Syhunt は DefectDojo サーバーの API に接続し、SAST または DAST の結果を自動的に送信できます。または、Syhunt で互換性のあるレポートを生成し、DefectDojo に手動でインポートすることもできます。

## 結果の自動送信

**1. DefectDojo コネクターを作成する**

1. Web UI の上部メニューで **Connectors** をクリックします。<br>![](../../images/menu_connectors.png)
2. **Add** をクリックします。**New Connector** 画面が開きます。
3. コネクターの名前（例: `MyDefectDojo`）を入力します。
4. **Type** を **DefectDojo** に設定します。
5. **Create** をクリックし、成功メッセージが表示されたら **Close** をクリックします。

**2. 設定する**

1. 一覧でコネクターをクリックします。設定画面が開きます。
2. DefectDojo サーバーの URL（例: `https://<IP>/`）を入力します。
3. API トークンを入力します。
4. **Save** をクリックします。

**3. テストする**

一覧でコネクターをクリックし、**Run Test** を選択します。すべて正しく設定されていれば、`https://<server>/engagement/active` にテストスキャンが表示されます。そうでない場合は、エラーメッセージに修正すべき点が表示されます。

**4. スキャンに関連付ける**

- **CLI:** `-tk:<connectorname>` を指定します。
- **スケジュールされたスキャン:** スケジュールされたスキャンの設定の **Notifications** タブで、**Issue Tracker #1** または **#2** にコネクターを選択します。

### CLI からのコネクターの作成

```lua
-- Add a DefectDojo tracker
scancore -tracker:add
-- Enter the type (DefectDojo) and a name for the tracker, then press Enter.

-- Configure it
scancore -tracker:set to:mytrackername -key:api.url -v:"https://serverurl/"
scancore -tracker:set to:mytrackername -key:auth.token.encrypted -vsecret

-- Test it
scancore -tracker:send -tid:TEST -to:mytrackername

-- Optional settings
scancore -tracker:set to:mytrackername -key:scan.minseverity -v:Info
scancore -tracker:set to:mytrackername -key:scan.testtitle -v:"Syhunt Scan"
scancore -tracker:set to:mytrackername -key:scan.engagementname -v:"Syhunt Hybrid Scan"
scancore -tracker:set to:mytrackername -key:scan.producttypename -v:"Research and Development"
scancore -tracker:set to:mytrackername -key:scan.productname -v:Syhunt
scancore -tracker:set to:mytrackername -key:scan.autocreatecontext -v:true
scancore -tracker:set to:mytrackername -key:scan.active -v:true
scancore -tracker:set to:mytrackername -key:scan.verified -v:true
scancore -tracker:set to:mytrackername -key:scan.closeoldfindings -v:false
scancore -tracker:set to:mytrackername -key:scan.skipduplicates -v:false
scancore -tracker:set to:mytrackername -key:scan.pushtojira -v:false
```

その後、トラッカーを PowerShell または CLI に渡します。

```powershell
# PowerShell: existing tracker with its saved settings
Start-CodeScan -pfcond "medium" -tracker "mytrackername"

# PowerShell: existing tracker, overriding settings for this run only
Start-CodeScan -pfcond "medium" -tracker "mytrackername?productname=Syhunt###autocreatecontext=true"

# PowerShell: tracker defined on the fly
Start-CodeScan -pfcond "medium" -tracker "?app=defectdojo###apiurl=https://serverurl/###token=YOURTOKEN###productname=Syhunt###testtitle=Syhunt Scan###autocreatecontext=true"
```

CLI では、`-tracker` の代わりに `-tk` を使用します。

```
scancode <target> -pfcond:medium -tk:"mydefectdojotrackername?productname=Syhunt###autocreatecontext=true"
```

> [!NOTE]
> `-tk` と `-tracker` では、設定項目に[短縮名](issue-trackers.md#shortnames)を使用する必要があります。

## 互換性のあるレポートの生成

結果を手動でインポートするには、エクスポートファイル名に二重拡張子 `.sast.json` または `.dast.json` を付けて、Syhunt に DefectDojo 互換のレポートを生成させます。DefectDojo にファイルをインポートする際は、**GitLab SAST** または **GitLab DAST** 形式を選択します。

| スキャン | 例 |
|---|---|
| SAST | `scancode <target> -xout:anyfilename.sast.json` |
| DAST | `scanurl <target> -xout:anyfilename.dast.json` |

- **GitHub、GitLab、PowerShell:** スキャン関数の `outputex` パラメーターにファイル名を渡します。
- **Jenkins:** スキャン関数の `outFilename` パラメーターにファイル名を渡します。

> [!NOTE]
> 現在、DefectDojo のドキュメントに記載されているのは GitLab SAST のサポートのみです。DAST のインポートには[いくつかの制限](https://github.com/DefectDojo/django-DefectDojo/issues/5863)がある場合があります。
