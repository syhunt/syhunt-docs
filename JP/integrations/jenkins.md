# Jenkins

> **対象:** Syhunt Hybrid 7.2

**目次**

- [はじめに](#intro)
- [Syhunt エージェントの有効化](#agents)
- [Syhunt をインストールする前に (Windows)](#preinstall_win)
- [Syhunt をインストールする前に (Linux)](#preinstall_linux)
- [パイプラインへの Syhunt の追加](#pipeline_integration)
- [`scanURL` 関数](#scanurl)
- [`scanCode` 関数](#scancode)
- [合否条件](#pfcond)
- [スキャンのスケジュール設定](#sched)

<a id="intro"></a>

## はじめに

Jenkins のパイプラインスクリプトから Syhunt のスキャンを実行して、Syhunt Dynamic、Syhunt Code、Syhunt Mobile を継続的デリバリーのパイプラインに組み込んだり、スキャンをスケジュールしたりできます。

### Syhunt のインストール先

Syhunt は次のいずれかにインストールできます。

1. **Jenkins マシン自体**: Syhunt と Jenkins サーバーを同じマシンで実行します。
2. **Jenkins エージェントとして動作する別のマシン**: メインの Jenkins サーバーが SSH 経由でリモートから呼び出します。

DevOps 環境では CI エージェントの使用が一般的なベストプラクティスであるため、2 つ目の方法を強くお勧めします。セキュリティとパフォーマンスのため、本番環境でも専用のマシンをエージェントとして使用してください。

Windows でも Linux でも、**Jenkins を導入・設定した後に Syhunt をインストールしてください**。そうすると、Syhunt のインストーラーが Jenkins を検出し、必要な拡張機能を自動的にインストールします。先に Syhunt をインストールした場合は、Syhunt のインストーラーを再度実行してください。

Syhunt はデバイス単位でライセンスされることにご注意ください。エージェントマシンごとに個別のライセンスが必要です。

<a id="agents"></a>

## Syhunt エージェントの有効化

メイン（コントローラー）とエージェントの両方の Jenkins を導入・設定したら、エージェントをコントローラーから利用できるようにします。

1. コントローラーの Jenkins ダッシュボードで、サイドバーの **Manage Jenkins** をクリックします。<br>![](../../images/jenkins_manage.png)
2. **System Configuration** で **Manage Nodes and Clouds** をクリックします。<br>![](../../images/jenkins_managenodes.png)
3. **Nodes** 画面で、サイドバーの **New Node** をクリックします。<br>![](../../images/jenkins_newnode.png)
   1. ノードに名前を付けます。<br>![](../../images/jenkins_nodename.png)
   2. **Permanent Agent** を選択し、**OK** をクリックします。
   3. **# of executors** を **2** に設定します。<br>![](../../images/jenkins_labels.png)
   4. **Remote root directory** にエージェント上の Jenkins ディレクトリを設定します。Linux では `/var/lib/jenkins` です。Windows では `.jenkins` ディレクトリ（通常は `C:\Users\<youruser>\.jenkins` または `C:\windows\system32\config\systemprofile\AppData\Local\Jenkins\.jenkins`）を使用します。エージェント上にどちらが存在するかを確認してください。
   5. 後でノードを参照するときに使用するラベル（例: `Syhunt`）を付けます。
   6. **Usage** は既定値のままにします。<br>![](../../images/jenkins_launchmethod.png)
   7. **Launch method** を **Launch agents via SSH** に設定します。
   8. エージェントマシンのホスト名または IP アドレスを入力します。
   9. **Credentials** で **Add** をクリックし、エージェントの Jenkins ユーザーのユーザー名とパスワードを入力します。
   10. **Host Key Verification Strategy** を設定します。
       - SSH の認証情報がない場合は、**Non verifying Verification Strategy** を使用します。<br>![](../../images/jenkins_hostkey.png)
       - [Jenkins のドキュメント](https://www.jenkins.io/doc/book/using/using-agents/)の説明に従ってエージェント上で Jenkins の SSH 認証情報を作成した場合は、**Manually provided key Verification Strategy** を使用します。特に本番環境では、セキュリティを高めるために検証方式を使用することをお勧めします。
   11. **Availability** は既定値のままにします。
   12. **Save** をクリックします。
4. まだの場合は、以下の説明に従ってエージェントマシンに Syhunt をインストールします。

<a id="preinstall_win"></a>

## Syhunt をインストールする前に (Windows)

Jenkins を導入・設定した後に、次の操作を行います。

1. `scanCode()` で Git の URL をスキャンする場合は、[Git for Windows](https://gitforwindows.org/) をインストールします。
2. [インストールガイド](../installation/install-windows.md)の説明に従って Syhunt をインストールします。

<a id="preinstall_linux"></a>

## Syhunt をインストールする前に (Linux)

Jenkins を導入・設定した後、Jenkins ユーザーを現在のユーザー（`root` でない場合）または任意の別のユーザーに変更します。オペレーティングシステムや Jenkins のリポジトリが露出するおそれがあるため、Jenkins を `root` として実行することはお勧めしません。

1. Jenkins の設定ファイルを編集します。
   - CentOS: `sudo vi /etc/sysconfig/jenkins`
   - Ubuntu: `sudo vi /etc/default/jenkins`
2. `JENKINS_USER="jenkins"` を `JENKINS_USER="userofyourchoice"` に変更します。
3. 新しいユーザーに Jenkins の主要なディレクトリの所有権を与えます。
   ```bash
   sudo chown -R userofyourchoice:userofyourchoice /var/lib/jenkins
   sudo chown -R userofyourchoice:userofyourchoice /var/log/jenkins
   sudo chown -R userofyourchoice:userofyourchoice /var/cache/jenkins
   ```
4. Jenkins を再起動します。
   ```bash
   sudo systemctl restart jenkins
   ```
5. そのユーザーでログインした状態で、[Linux インストールガイド](../installation/install-linux.md)の説明に従って Syhunt をインストールします。`scanCode()` で Git の URL をスキャンする場合は、Git もインストールします（同じガイドで説明しています）。

<a id="pipeline_integration"></a>

## パイプラインへの Syhunt の追加

1. Jenkins ダッシュボードでパイプラインを開きます。
2. サイドバーの **Configure** をクリックします。
3. **Pipeline** タブで、**Use Groovy Sandbox** が選択されている場合はオフにします。
4. パイプラインスクリプトの適切な位置に、次のようなコードを追加します。

   ```groovy
   def rootDir = pwd()
   def syhunt = load "${rootDir}/../workspace@script/syhunt/syhunt.groovy"
   syhunt.scanURL([target: 'http://somewebsite.com/', huntMethod: 'appscan', pfcond: 'fail-if:risk=mediumup'])
   ```

   完全な例:

   ```groovy
   #!/usr/bin/env groovy

   // If you're not using an agent, change the next line to just: node {
   node ("Syhunt") {
       stage('Scan') {
           def rootDir = pwd()
           def syhunt = load "${rootDir}/../workspace@script/syhunt/syhunt.groovy"
           syhunt.scanURL([target: 'http://somewebsite.com/', huntMethod: 'appscan', pfcond: 'fail-if:risk=mediumup'])
       }
   }
   ```
5. **Save** をクリックします。

### ビルドの実行

パイプラインを実行すると、コンソール出力は次のようになります。

```
[Pipeline] echo
Preparing to scan URL: http://somewebsite.com/
[Pipeline] echo
VULNERABLE!
Found 2 vulnerabilities
SYHUNT URLSCAN 6.8.5.4 PLATINUM EDITION (c) 2020 Syhunt
...
[Pipeline] echo
Build problem: found Medium risk vulnerabilities.
[Pipeline] }
[Pipeline] // stage
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: FAILURE
```

<a id="scanurl"></a>

## `scanURL` 関数

Syhunt Dynamic のスキャンを開始します。

| パラメーター | 説明 |
|---|---|
| `target` **（必須）** | スキャンする URL（例: `http://www.somesite.com`）。 |
| `huntMethod` | 使用する[スキャン方式](../scanning/hunt-methods.md)。省略した場合は既定の方式が使用されます。 |
| `pfcond` | [合否条件](#pfcond)を満たした場合に、ビルドを失敗させます。 |
| `timelimit` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。上限に達するとスキャンは中止されます。既定では無制限です。 |

次のキーを持つマップを返します。

| キー | 説明 |
|---|---|
| `outFilename` | 生成されたレポートのファイル名。 |
| `outResultHTML` | 生成されたレポートの内容（HTML テキスト）。 |

<a id="scancode"></a>

## `scanCode` 関数

Syhunt Code のスキャンを開始します。

| パラメーター | 説明 |
|---|---|
| `target` **（必須）** | リポジトリの URL、またはローカルのソースコードフォルダーやファイル。 |
| `huntMethod` | 使用する[スキャン方式](../scanning/hunt-methods.md)。省略した場合は既定の方式が使用されます。 |
| `pfcond` | [合否条件](#pfcond)を満たした場合に、ビルドを失敗させます。 |
| `branch` | スキャンする Git ブランチ。省略した場合は、Git クライアントが既定のブランチを取得します。ローカルのフォルダーやファイルの場合は不要です。 |
| `timelimit` | 最大スキャン時間（例: `1d`、`3h`、`2h30m`、`50m`）。既定では無制限です。 |

`scanURL()` と同じマップを返します。

```groovy
syhunt.scanCode([target: 'https://github.com/someuser/somerepo.git', huntMethod: 'normal', pfcond: 'fail-if:risk=mediumup'])
syhunt.scanCode([target: 'C:\\www\\', huntMethod: 'normal', pfcond: 'fail-if:risk=mediumup'])
```

<a id="pfcond"></a>

## 合否条件

| 条件 | 失敗となる場合 |
|---|---|
| `high` または `fail-if:risk=high` | 高 (High) リスクの脆弱性または脅威が見つかった場合。 |
| `medium` または `fail-if:risk=mediumup` | 中 (Medium) または高 (High) リスクの脆弱性または脅威が見つかった場合。 |
| `low` または `fail-if:risk=lowup` | 低 (Low)、中 (Medium)、または高 (High) リスクの脆弱性または脅威が見つかった場合。 |

<a id="sched"></a>
<a id="sched_begin"></a>

## スキャンのスケジュール設定

1. Jenkins ダッシュボードでパイプラインを開きます。
2. サイドバーの **Configure** をクリックします。
3. **Build Triggers** タブで **Build periodically** を選択し、スケジュールを入力します。
4. **Save** をクリックします。

<a id="sched_end"></a>
