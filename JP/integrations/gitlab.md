# GitLab

> **対象:** Syhunt Hybrid 7.2

**目次**

- [はじめに](#intro)
- [Syhunt ランナーの有効化](#gitlabrunner)
- [CI ファイルへの Syhunt の追加](#addyml)
- [GitLab セキュリティダッシュボード](#dashboard)
- [スキャン関数と合否条件](#dast)
- [ランナーの詳細設定](#advancedsettings)
- [GitLab Issues への脆弱性の送信](#submitissues)

<a id="intro"></a>

## はじめに

GitLab CI のパイプラインから Syhunt のスキャンを開始して、Syhunt Dynamic、Syhunt Code、Syhunt Mobile を継続的デリバリーのパイプラインとセキュリティダッシュボードに組み込んだり、スキャンをスケジュールしたりできます。また、Syhunt で GitLab を課題管理システムとして設定すると、脆弱性をプロジェクトの Issues に送信できます。

![](../../images/integrations_glcidashboard2.png)

次のジョブは、リポジトリのソースコードをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合は失敗し、PDF レポートをジョブのアーティファクトに添付して、検出結果を GitLab のセキュリティダッシュボードに追加します。

```yaml
syhunt_test:
  script:
    - Start-CodeScan -pfcond 'medium' -output 'report.pdf' -outputex 'gl-sast-report.json'
  artifacts:
    reports:
      sast: gl-sast-report.json
    paths:
      - report.pdf
    when: on_failure
  tags:
    - syhunt
```

<a id="gitlabrunner"></a>

## Syhunt ランナーの有効化

Syhunt ランナーは、スキャンのリクエストを受け取り、スキャンを実行して、結果を GitLab に返す CI サービスです。

> [!IMPORTANT]
> セキュリティとパフォーマンスのため、ランナーは別の仮想マシンまたは専用の物理マシンにインストールしてください。

1. GitLab プロジェクトでランナーの登録トークンを取得します。
   1. **Settings → CI/CD** をクリックします。
   2. **Runners** を展開します。
   3. **Set up a specific Runner manually** までスクロールします。
   4. 登録トークンをコピーし、安全な場所に保管します。このトークンはすぐに必要になります。
2. 既定の設定で [Git for Windows](https://gitforwindows.org/) をインストールします。
3. 既定の設定で Syhunt Hybrid (`syhunt-hybrid-<version>.exe`) をインストールします。
4. Syhunt Runner のセットアップをダウンロードして実行します。ランナーの登録情報の入力を求められたら、登録トークンを貼り付けて **Next** をクリックし、インストールを完了します。

GitLab の **Runners** セクションに戻り、ページを更新します (F5)。**Runners activated for this project** に `syhuntrunner` が表示されるはずです。

![](../../images/integrations_glrunner.png)

これで、CI パイプラインから Syhunt を呼び出せるようになりました。

<a id="addyml"></a>

## CI ファイルへの Syhunt の追加

リポジトリにまだ CI ファイルがない場合は、**Project overview** に移動して **Set up CI/CD** をクリックします。これにより、リポジトリに `.gitlab-ci.yml` ファイルが作成されます。

**SAST の例:** リポジトリのソースコードをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合は失敗し、PDF レポートをジョブのアーティファクトに添付して、検出結果をセキュリティダッシュボードに追加します。

```yaml
syhunt_test:
  stage: test
  script:
    - Start-CodeScan -pfcond 'medium' -output 'report.pdf' -outputex 'gl-sast-report.json'
  artifacts:
    reports:
      sast: gl-sast-report.json
    paths:
      - report.pdf
    when: on_failure
  tags:
    - syhunt
```

**DAST の例:** デプロイ後に稼働中の Web アプリケーションをスキャンし、中リスクまたは高リスクの脆弱性が見つかった場合は失敗し、PDF レポートをジョブのアーティファクトに添付して、検出結果をセキュリティダッシュボードに追加します。

```yaml
production:
  stage: deploy
  script:
    - Start-DynamicScan -target 'www.productionurl.com' -pfcond 'medium' -output 'report.pdf' -outputex 'gl-dast-report.json'
  artifacts:
    reports:
      dast: gl-dast-report.json
    paths:
      - report.pdf
    when: on_failure
  tags:
    - syhunt
  only:
    - tags
```

その他の例については、[PowerShell ガイド](powershell.md#examples)を参照してください。

<a id="dashboard"></a>

## GitLab セキュリティダッシュボード

`-outputex` のファイル名が次のいずれかの場合、Syhunt は GitLab 互換の脆弱性レポートを生成します。

- **SAST:** `gl-sast-report.json` または `<anyname>.gls.json`
- **DAST:** `gl-dast-report.json` または `<anyname>.gld.json`

連携を有効にするには、上の例のように、CI ファイルの `artifacts.reports.sast` または `artifacts.reports.dast` にもそのファイルを追加します。

**GitLab での結果の表示方法**

- 現在、GitLab がプロジェクトのセキュリティダッシュボードと脆弱性レポートに追加するのは、**成功した**パイプラインのみです。すべての検出結果をそこに表示するには、Syhunt のステップで `-pfcond` を省略してください。または、合否条件を `high` にした場合、高リスクの脆弱性が見つからなければ、中レベルから情報レベルまでのすべての検出結果がダッシュボードに表示されます。
- パイプラインの **Security** タブには、パイプラインが成功したか失敗したかにかかわらず、常にすべての脆弱性が表示されます。ただし、合否条件を満たしたためにパイプラインが失敗した場合、GitLab は脆弱性を一覧表示しているにもかかわらず、件数を 0 と表示するなど不整合が生じることがあります。これは [GitLab の既知の問題](https://gitlab.com/gitlab-org/gitlab/-/issues/352157)です。

> [!TIP]
> **大規模な**コードベースを初めてスキャンする場合は、まずダッシュボード連携なしで一度スキャンし、脆弱性の数を確認してください。多数ある場合は、アプリケーションのセキュリティを向上させるために Syhunt が報告した最初の一群を修正し、その後でダッシュボード連携を有効にしてください。

<a id="dast"></a>
<a id="sast"></a>
<a id="passfail"></a>

## スキャン関数と合否条件

CI ジョブでは、Syhunt の PowerShell 関数を呼び出します。すべてのパラメーターについては、PowerShell ガイドを参照してください。

- [`Start-DynamicScan`](powershell.md#dynamicscan)
- [`Start-CodeScan`](powershell.md#codescan)
- [合否条件](powershell.md#pfcond)

![](../../images/integrations_glpassfail.png)

<a id="advancedsettings"></a>

## ランナーの詳細設定

ランナーで複数のジョブを同時に処理できるようにするには、`C:\SyhuntRunner\config.toml` の `concurrent` の値を増やします。GitLab の[詳細設定](https://docs.gitlab.com/runner/configuration/advanced-configuration.html)のドキュメントを参照してください。

<a id="submitissues"></a>

## GitLab Issues への脆弱性の送信

GitLab の課題管理システムを設定すると、ワンクリックで脆弱性をプロジェクトに送信できます。

![](../../images/tracker_gitlab.png)

トラッカーの設定方法については[課題管理システム: GitLab](issue-trackers.md#tracker_gitlab) を、検出結果の送信方法については[課題管理システムへの脆弱性の送信](issue-trackers.md#tracker_submit)を参照してください。
