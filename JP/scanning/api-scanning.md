# Web API スキャン

> **対象:** Syhunt API 7.2

**目次**

- [API スキャンの仕組み](#api_begin)
- [対応する仕様の形式](#specformats)
- [API スキャンの実行](#running)
- [デモ用の仕様](#demospecs)
- [脆弱性が報告されないようにする](#advanced_vulnignore)
- [API 向けのスキャン方式](#huntmethods_begin)
- [API スキャンのスケジュール設定](#scheduling_begin)
- [スキャン前の要件](#apiscanreq)
- [仕様のホスティングとアップロード](#specsources)
- [誤ったスキャンを防ぐための保護機能](#safeguards)
- [仕様の形式に関する要件](#specreqs)

<a id="begin"></a>
<a id="api_begin"></a>

## API スキャンの仕組み

API スキャンは[従来の動的スキャン](dynamic-scanning.md)とほぼ同じように動作します。Syhunt は API のエンドポイントにテストデータを注入し、その応答を分析して、API が特定のアプリケーションレベルの攻撃に対して脆弱かどうかを調べます。

違いは開始点です。動的スキャンは URL から開始してサイトをクロールしますが、API スキャンは **API 仕様**（URL またはファイル）から開始します。Syhunt はクロールの代わりに仕様から API をマッピングし、続いて**スキーマ検証**の手順を実行します。これは、セキュリティテストを開始する前に、API が存在し仕様どおりに動作することを確認する機能テストの一種です。大きな不一致が見つかった場合は、誤解を招く結果にならないよう、スキャンが自動的に停止して警告が表示されます。

<a id="specformats"></a>

## 対応する仕様の形式

- API Blueprint
- OpenAPI 2 および 3
- Swagger 1、2、3
- Postman Collection 1、2、2.1
- GraphQL（REST アノテーション付き）
- I/O Docs
- Google Discovery
- RAML
- WADL

<a id="specformatsend"></a>

スキャンの前に、Syhunt は仕様の URL が有効で対応形式であることを確認し、互換性のないものや無効なものは拒否します。基本ライセンスは主要な形式（OpenAPI 2 および 3、Swagger 1〜3、API Blueprint）に対応しており、これらで現在使用されている API 仕様の 95% 以上をカバーします。その他のライセンスでは、GraphQL、I/O Docs、Google Discovery、RAML、WADL が追加される場合があります。

API はブラックボックスであるため、Syhunt が API をスキャンするには仕様が必要です。仕様は、テストの指針となる構造とエンドポイントの定義を提供します。Syhunt は幅広い形式に対応していますが、[API Blueprint](https://apiblueprint.org/) をお勧めします。簡潔で人が読みやすい Markdown 構文、充実したドキュメント機能、開発・テストのワークフローへの統合のしやすさが、使いやすさを重視する Syhunt の方針に合致しています。

<a id="running"></a>

## API スキャンの実行

1. ⚠️ [スキャン前の要件](#apiscanreq)を満たしており、対象の API をスキャンする権限があることを確認します。Syhunt には、直接管理していない API のスキャンを防ぐ[保護機能](#safeguards)が備わっています。
2. まだの場合は、[Web UI を有効化](../installation/web-ui.md#firststeps)します。
3. Web UI で、API の **New Scan** ボタンをクリックします。<br>![](../../images/newscanbutton_api.png)
4. API の仕様の URL（例: `http://mysite/api/openapi.json`）を入力します。試してみる場合は、[デモ用の仕様](#demospecs)のいずれかを使用してください。

   > [!NOTE]
   > 仕様の URL ではなく API 自体の URL を入力した場合や、仕様が無効な場合は、**Invalid target** エラーが表示されます。
5. スキャン方式を選択します。推奨設定ですべての脆弱性をチェックする **Application Scan (Default)** をお勧めします。[スキャン方式](hunt-methods.md)を参照してください。
6. エンジンモードを選択するか、デフォルトのモードをそのまま使用します。[エンジンモード](engine-modes.md)を参照してください。
7. *（任意）* 対象 URL の横にある **Preferences** をクリックして、API の設定をカスタマイズします。
8. **Start Scan** をクリックします。

スキャン中はいつでも **View Report** をクリックして、その時点までの結果を HTML レポートで確認できます。

コマンドラインからスキャンする場合は、[コマンドライン: API スキャン](../integrations/command-line.md#cli_api_begin)を参照してください。

<a id="demospecs"></a>

## デモ用の仕様

Web UI には、デモやテスト用にシミュレートされた脆弱な API が含まれています。以下のいずれかの仕様の URL をスキャナーに指定してください。これらの仕様はローカルからアクセス可能なエンドポイントのみを参照しており、実際の脆弱性は含まれていません。脆弱な動作をシミュレートするだけなので、安全にテストと学習を行えます。

| 形式 | 仕様の URL |
|---|---|
| API Blueprint | `http://spec.syhunt.test/vulnapisim.apib` |
| OpenAPI 3 | `http://spec.syhunt.test/vulnapisim_openapi3.json` |
| Swagger 2 | `http://spec.syhunt.test/vulnapisim_swagger2.json` |
| Postman 2.1 | `http://spec.syhunt.test/vulnapisim_postman2.1.json` |
| Postman 1 | `http://spec.syhunt.test/vulnapisim_postman1.json` |

<a id="advanced_vulnignore"></a>

## 脆弱性が報告されないようにする

API スキャンの検出結果は、レポートに表示される除外 ID を使用して、[動的スキャンと同じ方法](dynamic-scanning.md#advanced_vulnignore)で抑制できます。

<a id="huntmethods_begin"></a>

## API 向けのスキャン方式

動的スキャンで利用できる[スキャン方式](hunt-methods.md)のほとんどは API スキャンでも機能しますが、**Top 10** 方式には重要な違いがあります。

- Web アプリケーションの場合は、**OWASP Top 10 for Web Applications**（インジェクション、認証の不備、クロスサイトスクリプティングなど）をカバーします。
- API の場合は、OWASP Top 10 for Web Applications **と** **OWASP API Security Top 10** の**両方**をカバーします。後者では、オブジェクトレベルの認可の不備 (BOLA)、過剰なデータ露出、レート制限の欠如、API 固有の設定ミスなど、API 特有のリスクが追加されます。

これは Syhunt の基本方針を反映しています。Web アプリケーションのリスクの多くは API レベルでも現れるため、従来の OWASP Top 10 は API にとっても依然として非常に重要です。両方のリストを適用することで、API が Web アプリケーションから引き継ぐリスクと API 固有のリスクの両方をカバーする、真に包括的な Top 10 評価が可能になります。

API に適用できない方式は利用できません。そのような方式で API スキャンを開始すると、Syhunt はスキャンを中止して警告を表示します。

<a id="scheduling_begin"></a>

## API スキャンのスケジュール設定

API スキャンは、動的スキャンと同じ方法でスケジュールできます。[スキャンのスケジュール設定](scheduling.md)を参照してください。

<a id="apiscanreq"></a>

## スキャン前の要件

1. ⚠️ **API 仕様（URL またはファイル）が必要です。** API はブラックボックスであるため、仕様なしで正確かつ完全なスキャンを行うことはできません。仕様は、テストの指針となるエンドポイント、パラメーター、期待される動作を定義します。
   - セキュリティチームが API 仕様にアクセスできるとは限りません。その場合は、開始前に開発チームに仕様を依頼してください。適切なドキュメントや仕様のない API は、効果的にテスト、レビュー、監視できないため、セキュリティリスクとして扱ってください。
2. ⚠️ **このソフトウェアは、システム管理者または対象の責任者のみが使用してください。直接管理していない API はスキャンしないでください。**
   - 管理していない API をスキャンする必要がある場合は、事前にその所有者または管理者から書面による許可を得てください。
   - Syhunt には、組織の管理下にない API の誤ったスキャンを防ぐ[保護機能](#safeguards)が備わっています。
   - スキャンの前に、API のソースコードとデータベースをバックアップすることをお勧めします。まれに、安全でない脆弱な API に対するインジェクションテストによって、データベースが汚染されたり、API の動作に影響するようにファイルが変更されたりすることがあります。
3. [インターネット接続の要件](../installation/install-windows.md#sysreq_net)を満たしていることを確認します。
4. スキャンを開始する前に、[Syhunt EULA](https://www.syhunt.com/en/?n=Legal.EULA) を読んで同意します。

<a id="specsources"></a>

## 仕様のホスティングとアップロード

Syhunt 7.1.11 以降では、任意の場所にホストされた仕様にリンクするか、仕様ファイルをアップロードできます。

| 提供元 | 仕組み | インクルード（参照されるファイル） |
|---|---|---|
| **ホスト** | 仕様の URL を入力します。 | 対応。ただし、インクルードされるすべてのファイルが、メインの仕様と同じパスまたはその配下にある必要があります。 |
| **アップロード** | Syhunt は `http://spec.syhunt.test/<specfilename.ext>` のような内部 URL でファイルを提供します。 | 非対応。ファイルは単体で完結している必要があります。 |
| **ローカル**（Windows のみ） | ファイルを `C:\ProgramData\Syhunt\UserData\Specs` に配置します。ファイルは `http://localspec.syhunt.test/<specfilename.ext>` で利用可能になり、露出を抑えるため内部ネットワークからのみアクセスできます。 | 対応。Syhunt がインクルードされるファイルを自動的に取得します。 |

<a id="safeguards"></a>

## 誤ったスキャンを防ぐための保護機能

Syhunt は、次のいずれかの条件を満たさない限り、API スキャンを自動的に中止します。

1. 仕様で参照されている API ホストが内部ネットワーク（プライベート IP 範囲またはループバックアドレス）上にある。
2. API のドメインが Targets リストに追加され、明示的に許可されている。たとえば、仕様が `api.mydomain.com` を指している場合は、次のいずれかの方法で `mydomain.com` を Targets リストに追加します。
   - Web UI の `http://127.0.0.1:8017/syhunt/?n=targets` から追加する
   - CLI から追加する: `scancore -tg:https://mydomain.com -prefset:enabled -v:true`

どちらの条件も満たさない場合は、エラーメッセージで問題が説明されます。

この保護機能は、組織が管理していない外部やサードパーティの API を、ユーザーが意図せずスキャンすることを防ぎます。スキャンを許可された範囲内にとどめ、意図しないテストや無許可のテストからユーザーと外部システムの両方を守ります。

<a id="specreqs"></a>

## 仕様の形式に関する要件

Syhunt は、標準に準拠していない仕様や記述が緩やかな仕様も受け入れられるよう相当な努力をしていますが、公式の形式から大きく外れた仕様は拒否される場合があります。また、Syhunt は形式が不正な仕様や準拠していない仕様のサポートを約束するものではありません。仕様が拒否された場合は、修正するか、サードパーティ製ツールを使用して準拠させるか、最高の互換性と安定性を得るために API Blueprint に変換してください。

<a id="sysreq_begin"></a>

## システム要件

[技術仕様](../reference/technical-specifications.md#specsbegin)を参照してください。
