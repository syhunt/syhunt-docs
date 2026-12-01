# 移行に関する注意事項

現在のリリースからインストールするリリースまでの、各バージョンの注意事項をお読みください。

## Syhunt 7.2 への移行

- **従来のデスクトップインターフェースは廃止されました。** 以下に示すデスクトップ UI は含まれなくなり、刷新された Web UI に置き換えられました。

  ![](../../images/screenshot-syhunthybridv6.png)

- **Linux での機能の同等化。** Selenium ベースの認証や Deep AJAX クローラーなど、これまで Windows でのみ利用できた機能が Linux でも利用できるようになりました。
- **Forensic Scanner は CLI 専用です。** `scanlog` コマンドを使用してください。今後のアップデートで、フォレンジックスキャンの結果を Web UI で表示できるようになる予定です。
- **ターゲットを確認してください。** [Targets 画面](https://127.0.0.1:8018/syhunt/?n=targets)を開き、ターゲットの横に警告アイコンがないか確認します。アイコンにカーソルを合わせると、対応が必要な設定項目や設定が表示されます。特に次の点に注意してください。
  - **Selenium-Py** 認証方式は非推奨になりました。新しい方式（Smart、Recorder、Selenium-Auto、Selenium-JS のいずれか）に切り替えてください。
  - **AI-Powered Login** は提供終了となりました。Smart、Recorder、Selenium-Auto のいずれかに切り替えてください。
- **Plus 拡張機能は標準で組み込まれています。** 別途 Plus 拡張機能のセットアップをインストールする必要はなくなりました。7.2 のインストーラーに必要なコンポーネントがすべて含まれています。

## Syhunt 7.0 への移行

Windows Server では、**WebView2 Runtime** がインストールされていることを確認してください。インストールされていない場合、Syhunt はユーザーインターフェースの起動時に警告を表示します。[Evergreen Standalone Installer](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) から入手できます。

## Syhunt 6.9.26.1 への移行

このリリースでは、Syhunt Dynamic のサイト設定の動作が変わります。同じドメイン上の異なる開始 URL パスに、それぞれ独自の設定を持たせることができるようになりました。たとえば、`https://mydomain/`、`https://mydomain/admin/`、`https://mydomain/members/` は別々の開始 URL となり、それぞれが独自のサイト設定を持ちます。

この変更は、オンデマンドスキャンの開始時、スケジュールされたスキャン、動的ターゲット画面、および `scancore` CLI ツールで設定する設定項目に適用されます。

既存のサイト設定を確認してください。開始 URL にパスが含まれている（サイトのルートではない）場合、その設定は既定値で表示されるようになるため、認証情報やクロールの制限など、以前の設定を作成し直す必要があります。

## Syhunt 6.9.9 への移行

- Linux では、`scanupdate` を使用せず、このアップデートを手動でダウンロードしてインストールしてください。
- Git リポジトリに対するスケジュールされたコードスキャンやパイプラインのコードスキャンが、正しいブランチを対象としていることを確認してください。以前のリリースでは既定で `master` ブランチが使用されていましたが、6.9.9 以降はブランチ名が既定で空になり、明示的に設定しない限り Git クライアントがリポジトリの既定のブランチを選択します。
- 新しい[インターネット接続の要件](install-windows.md#sysreq_net)を満たしていることを確認してください。

## Syhunt 6.9.7 以降への移行

バージョン 6.9.6 までの Syhunt for Windows は、ユーザーデータを `%AppData%\Local\Syhunt` に保存していました。アーキテクチャ改善の一環として、バージョン 6.9.7 以降では `%ProgramData%\Syhunt` に保存されます。

アップグレードの前に、後でインポートできるよう設定をエクスポートしてください。

1. Syhunt Hybrid 6.9.6（またはお使いの旧バージョン）を起動します。
2. ![](../../images/menu.png) **Menu → Import & Export → Export Preferences** を選択します。
3. バックアップファイルを、見つけやすい場所にわかりやすい名前で保存します。
4. Syhunt 6.9.7 以降をインストールします。
5. ![](../../images/menu.png) **Menu → Import & Export → Import Preferences** を選択し、バックアップファイルを選んで **Open** をクリックします。
6. スケジュールされたスキャンを含む、以前のインストールのすべての設定がインポートされ、有効になります。

### *（任意）* セッション履歴と出力の移行

- 過去のセッションを残すには、`%AppData%\Local\Syhunt\Sessions` 内のファイルとフォルダーを `%ProgramData%\Syhunt\Sessions` に移動します。Past Sessions 画面に再び表示されます。
- 必要に応じて、`%AppData%\Local\Syhunt\Output` も `%ProgramData%\Syhunt\Output` に移動します。
- `%AppData%\Local\Syhunt\` 配下のその他のフォルダーには一時データが含まれており、安全に削除できます。

### AppData 強制モード

Windows では、Syhunt 6.9.7.1 以降で ProgramData の代わりにローカルの AppData フォルダーを引き続き使用するよう強制できます。Syhunt の既定の場所に `LocalAppData.json` という名前の空のファイルを作成してください（既定の場所については[コマンドラインガイド](../integrations/command-line.md)を参照してください）。

> [!WARNING]
> スキャンスケジューラーなど、一部の主要な機能はこのモードでは動作**しません**。
