# Syhunt ドキュメント

**Syhunt Hybrid** とそのモジュール（Syhunt Dynamic (DAST)、Syhunt Code および Mobile (SAST/MAST)、Syhunt API、Syhunt Forensic）のドキュメントです。

Syhunt を初めてお使いの方は、まず[ウェルカムガイド](getting-started/welcome-guide.md)、次に[クイックスタート](getting-started/quick-start.md)をお読みください。

## はじめに

| ガイド | 説明 |
|---|---|
| [ウェルカムガイド](getting-started/welcome-guide.md) | ライセンスの有効化、最新情報の入手、サポートの探し方。 |
| [クイックスタート](getting-started/quick-start.md) | Syhunt でできることと、次に読むべきドキュメント。 |
| [ダウンロード](getting-started/download.md) | インストーラーの入手先。 |
| [概念実証 (PoC) テスト計画](getting-started/poc-test-plan.md) | 主要機能を段階的に評価する手順。 |
| [よくある質問](getting-started/faq.md) | よく寄せられる質問。 |

## インストール

| ガイド | 説明 |
|---|---|
| [インストールの概要と Windows](installation/install-windows.md) | エディション、Windows へのセットアップ、Sandcat ブラウザー拡張機能、ネットワーク要件、更新とアンインストール。 |
| [Linux](installation/install-linux.md) | Kali、Ubuntu、Debian、Fedora、RHEL 系およびその他のディストリビューションへの段階的なセットアップ。 |
| [macOS](installation/install-macos.md) | Apple Silicon および Intel Mac、Parallels Desktop でのセットアップ。 |
| [Web UI](installation/web-ui.md) | Web UI の有効化、ユーザー、ロール、パスワードポリシー。 |
| [Wine のインストール](installation/wine.md) | Linux 版および macOS (Carbon) 版向けの Wine64 のセットアップ。 |
| [移行に関する注意事項](installation/migration-notes.md) | バージョン間のアップグレード時の変更点。 |
| [パフォーマンスチューニング](installation/performance-tuning.md) | 長時間かかるスキャンへの対処。 |

## スキャン

| ガイド | 説明 |
|---|---|
| [動的スキャン (DAST)](scanning/dynamic-scanning.md) | 稼働中の Web アプリケーションのブラックボックススキャン。 |
| [認証付きスキャン](scanning/authenticated-scanning.md) | ログインが必要な領域のスキャン。 |
| [ソースコードスキャン (SAST/MAST)](scanning/code-scanning.md) | Web およびモバイルのソースコードのホワイトボックススキャン。 |
| [Web API スキャン](scanning/api-scanning.md) | 仕様書に基づく API のスキャン。 |
| [スキャン方式 (Hunt Methods)](scanning/hunt-methods.md) | スキャン方式の選び方。 |
| [エンジンモード](scanning/engine-modes.md) | エンジンモードの選択。 |
| [除外ルール](scanning/ignore-rules.md) | 検出結果の抑制。 |
| [スキャンのスケジュール設定](scanning/scheduling.md) | スキャンの自動実行。 |
| [フォレンジックログ分析](scanning/forensic-log-analysis.md) | Web サーバーのログからの攻撃の調査。 |
| [レポート](scanning/reporting.md) | レポートのカスタマイズとエクスポート。 |

## 連携

| ガイド | 説明 |
|---|---|
| [コマンドライン (CLI)](integrations/command-line.md) | `scanurl`、`scancode`、`scancore` など。 |
| [PowerShell](integrations/powershell.md) | `Start-DynamicScan` と `Start-CodeScan`。 |
| [Web API](integrations/web-api.md) | HTTP 経由でのスキャンの開始と結果の取得。 |
| [Lua API](integrations/lua-api.md) | Lua による Syhunt のスクリプト操作。 |
| [GitHub](integrations/github.md) | GitHub Actions と GitHub Issues。 |
| [GitLab](integrations/gitlab.md) | GitLab CI、セキュリティダッシュボード、GitLab Issues。 |
| [Bitbucket](integrations/bitbucket.md) | Bitbucket Pipelines。 |
| [Azure DevOps](integrations/azure-devops.md) | Azure DevOps および TFS のリポジトリ。 |
| [Jenkins](integrations/jenkins.md) | Jenkins のパイプラインとエージェント。 |
| [課題管理システム](integrations/issue-trackers.md) | GitHub、GitLab、Jira の課題管理システム。 |
| [DefectDojo](integrations/defectdojo.md) | DefectDojo への結果の送信。 |
| [Faraday](integrations/faraday.md) | Faraday への結果の送信。 |

## リファレンス

| ドキュメント | 説明 |
|---|---|
| [技術仕様](reference/technical-specifications.md) | 機能、システム要件、用語集。 |
| [設定項目](reference/preferences.md) | CLI から設定できるすべての設定項目。 |
| [脆弱性チェック](reference/vulnerability-checks.md) | Web アプリケーションのチェック項目一覧。 |

## サポート

| ドキュメント | 説明 |
|---|---|
| [バグの報告とサポート](support/reporting-bugs.md) | 誤検知、デバッグログ、サポートチケット。 |
