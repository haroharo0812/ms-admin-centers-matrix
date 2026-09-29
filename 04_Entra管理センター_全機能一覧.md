# Microsoft Entra 管理センター 全機能一覧（155項目）

- **ポータルURL**: https://entra.microsoft.com
- **情報基準日**: 2026年8月時点の公開情報（Microsoft Learn・Message Center告知等）
- **収載数**: 155項目（うち「未確認」を含む項目 71件）
- **利用上の前提**: 00_README.md の「利用上の前提」を参照（公開情報ベースの机上調査・実機未確認）

## 目次（階層1）

- ホーム（Home） … 1項目
- 新機能（What's new） … 1項目
- 問題の診断と解決（Diagnose & solve problems） … 2項目
- お気に入り（Favorites） … 1項目
- Entra ID … 92項目
- ID 保護（ID Protection） … 10項目
- ID ガバナンス（ID Governance） … 15項目
- 検証済み ID（Verified ID） … 3項目
- グローバル セキュア アクセス（Global Secure Access） … 20項目
- 詳細情報とサポート（Learn & support） … 1項目
- Backup and recovery … 4項目
- Security Copilot agents … 2項目
- Permissions Management … 1項目
- ポータルの設定 (歯車)（Portal settings (gear icon)） … 1項目
- Microsoft Security Copilot (上部バー)（Copilot in Microsoft Entra (top bar)） … 1項目

---

## ホーム（Home）

### 1. ホーム

- **階層**: ホーム
- **英語表記**: Home
- **機能内容**: Microsoft Entra管理センターのトップページ。テナント概要（テナント名/テナントID/ライセンス情報）、推奨されるアクション（テナントのセキュリティ・健全性改善のためのパーソナライズされた推奨事項）、展開ガイド（Entra機能展開のステップバイステップ手順）、最近のアクティビティ（最近参照したページと最近の変更）をひと目で確認できる。設定変更を行う画面ではなく、テナント状態の把握と各機能へのショートカットが目的。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。表示ブロックはテナント概要/推奨されるアクション/展開ガイド/最近のアクティビティの4種。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。表示される「推奨されるアクション」は情報システム部門が定期的に確認するのが良いと想定する（Microsoftがテナントのセキュリティ・健全性改善策として提示するため）。
- **備考**: Learn(fundamentals/entra-admin-center、ms.date 2026-06-18版)で構成要素を確認済み。各ブロックの日本語UI表記は英語版Learnからの訳のため日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/entra-admin-center>

---

## 新機能（What's new）

### 2. 新機能

- **階層**: 新機能
- **英語表記**: What's new
- **機能内容**: Microsoft Entra製品ファミリー全体のロードマップと変更告知を集約した情報ハブ。「Highlights（重要なリリース・影響の大きい変更の要約）」「Roadmap（公開プレビュー/最近のGAリリースの一覧表）」「Change announcements（破壊的変更・非推奨・廃止・UX変更・Microsoft管理化などの予告一覧）」の3タブ構成。各項目の詳細と関連ドキュメントへのリンクを参照できる。M365ロードマップと異なり管理センターへのサインインが必要。
- **主な設定値と違い**: 設定項目なし（表示・フィルター・並べ替えのみ）。Roadmapタブ: 検索/フィルター（Release Type=Public Preview・GA、State=Available・Coming Soon）/カテゴリ/リリース日範囲/列の管理。Change announcementsタブ: 検索/フィルター（Action Required=対応要否、Change Type=UX Change・Feature Change・Breaking Change・Deprecation・Retirement・End of Support）/サービス/日付範囲/列の管理。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。Change announcementsタブをフィルター「Action Required」で絞り込み、破壊的変更・廃止予定を情報システム部門が定期確認して対応計画を立てるのが良いと想定する（Microsoftが変更実装計画の準備用途として案内しているため）。
- **備考**: 全Entra IDロールでアクセス可・ライセンス要件なし（Entra ID Free含む全顧客・追加費用なし）。ゲストユーザーも参照可。政府クラウドは未提供（公開クラウドのみ）。Microsoft Graphでのプログラム取得はベータ段階。タブ名等の日本語UI表記は未確認。Learnのwhats-new-overview（updated 2026-04）で機能内容を確認済み。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/whats-new-overview>

---

## 問題の診断と解決（Diagnose & solve problems）

### 3. 問題の診断と解決

- **階層**: 問題の診断と解決
- **英語表記**: Diagnose & solve problems
- **機能内容**: シングルサインオン・デバイス・サインイン等の組み込み診断ツールと、よくある問題のトラブルシューティングガイダンスを提供するページ。AI型の会話支援「Self-Service Support」（Microsoft Graph経由の製品ログとlearn.microsoft.com公開ドキュメントを知識ベースに、原因分析と段階的な解決手順を提示）も本ページから起動する。解決しない場合は本ページから新しいサポートリクエスト作成へ進める。
- **主な設定値と違い**: 設定項目なし（診断・トラブルシューティング操作のみ）。Self-Service Supportではプレビルトのプロンプト選択/自然言語入力/「Switch to classic experience」（非AIの従来検索への切替）/New chat（会話リセット）が可能。
- **推奨される設定（想定）**: 該当なし（診断画面）。サポートリクエスト作成前にSelf-Service Supportや診断ツールでの自己解決を試みる運用が良いと想定する（Microsoftがサポート依頼前の利用手順として案内しているため）。
- **備考**: 一部診断ツールは特定ロールが必要（Learnにはサインイン診断ツールの例として課金管理者以上と記載）。Self-Service Supportはレポートリーダー以上（ヘルプデスク管理者等サポートチケット管理権限を持つロール）で利用可・無償。テナントへの操作実行は不可でガイダンス提供のみ。対象シナリオは認証/MFA失敗・デバイス登録/同期・Entra Connectプロビジョニングエラー・条件付きアクセス設定ミス・アプリSSOエラー。誤り・不完全な回答があり得る旨の注意書きあり。ページ内要素の日本語UI表記は未確認。本行はl2「新しいサポート リクエスト」の親ページとして補足追加したもの。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-get-support>

### 4. 新しいサポート リクエスト

- **階層**: 問題の診断と解決 > 新しいサポート リクエスト
- **英語表記**: Diagnose & solve problems > New support request
- **機能内容**: Microsoftへのオンラインサポートリクエストを作成する画面。「問題の説明」→「推奨される解決策」（Azureエンジニア等が作成した自己解決コンテンツの提示）→「追加詳細」（発生時期・再現手順・ログ等ファイル添付・連絡方法）→「確認と作成」の順で進む。「問題の診断と解決」ページのほか、左ナビゲーションやヘルプアイコンからも作成に到達できる。
- **主な設定値と違い**: 主要入力項目: 問題の説明（問題種別の選択。入力内容に応じ自己解決策を提示）/追加詳細（発生時期・再現手順・診断ファイルのアップロード、高度な診断情報の収集可否=「はい」でサポート側が関連サブスクリプションから診断情報を収集、「いいえ」で共有しない）/確認と作成。1リクエストにつき1つの問題に絞ることが推奨されている。
- **推奨される設定（想定）**: 状況依存（問題内容・サポートプランによる）。高度な診断情報の収集は、情報の取り扱いポリシー上問題がなければ「はい」とするのが解決迅速化の観点で良いと想定する（Microsoftのガイダンスに基づく。共有したくない場合は「いいえ」を選択可）。問題の記述は具体的・詳細に行うのが良いと想定する（自己解決策の精度とルーティングの正確性が上がるため）。
- **備考**: 作成にはサービスサポート管理者(Service Support Administrator)以上のロールが必要。サポートは有償/試用サブスクリプションが対象で、応答時間はサポートプランに依存。External IDの外部テナントでは技術問題のサポートリクエスト機能が現在利用不可（ワークフォーステナントに切替えて作成）。Azure AD B2CはAzureサブスクリプションが関連付いたテナントへの切替えが必要。画面内セクション名の日本語表記は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-get-support>

---

## お気に入り（Favorites）

### 5. お気に入り

- **階層**: お気に入り
- **英語表記**: Favorites
- **機能内容**: 左ペインの各メニュー項目に表示される星アイコンでピン留めした項目を一覧表示し、よく使う画面へ素早く移動するためのナビゲーション機能。テナント全体の設定ではなく、サインインした管理者個人の表示カスタマイズ。
- **主な設定値と違い**: 設定項目なし（星アイコンによる追加/削除の操作のみ）。
- **推奨される設定（想定）**: 該当なし（個人のナビゲーション設定のため）。
- **備考**: 未確認: Entra管理センター固有の「Favorites」機能を明示するMicrosoft Learnドキュメントは確認できず（Entra管理センター概要のLearn 2026-06版にも記載なし）。参考URLはAzureポータルの「お気に入り」管理ドキュメントで最も近い公式情報だが、Entra管理センターでの挙動（並べ替え可否・同期範囲等）は未確認。日本語表記未確認（「お気に入り」は推定表記）。
- **参考URL**: <https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-add-remove-sort-favorites>

---

## Entra ID

### 6. 概要 > 概要

- **階層**: Entra ID > 概要 > 概要
- **英語表記**: Entra ID > Overview > Overview
- **機能内容**: テナントの基本情報（テナント名・テナントID・ライセンス等）と、ユーザー数・グループ数・サインイン状況などの概況、アラートや推奨機能の紹介カードを表示するトップページ。テナント全体の状態を俯瞰する入口として機能する。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし
- **備考**: ページ構成の細部（表示カードの種類等）はLearnに一括記載がなく未確認

### 7. 概要 > 監視

- **階層**: Entra ID > 概要 > 監視
- **英語表記**: Entra ID > Overview > Monitoring
- **機能内容**: 概要ページ内のタブで、サインイン数・サインイン失敗等の主要メトリックをグラフで可視化するダッシュボード。テナントの利用動向を簡易に把握する用途。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし
- **呼び出し手順・表示条件**: Entra ID > 概要 のページ内タブ
- **備考**: 2026年版UIでの存続・表示内容は未確認

### 8. 概要 > プロパティ

- **階層**: Entra ID > 概要 > プロパティ
- **英語表記**: Entra ID > Overview > Properties
- **機能内容**: テナント名・テナントID・技術的な連絡先・グローバルプライバシー連絡先・プライバシーに関する声明のURLなど、テナントの基本属性を管理する画面。セキュリティの既定値群の管理やAzureリソースのアクセス管理への導線もここに配置される。
- **主な設定値と違い**: 技術的な連絡先／グローバルプライバシー連絡先／プライバシーに関する声明のURL（いずれも既定は未設定）。セキュリティの既定値群（条件付きアクセス未使用テナント向けの一括保護。有効/無効）。
- **推奨される設定（想定）**: プライバシー連絡先とプライバシーステートメントURLの登録が良いと想定する（未設定の場合、B2B招待時にゲストへ「条項が提示されていない」旨が表示されるとLearnに記載）。条件付きアクセス（P1）を使わないテナントではセキュリティの既定値群の有効が良いと想定する（Microsoft推奨）。
- **呼び出し手順・表示条件**: Entra ID > 概要 のページ内タブ
- **備考**: プライバシー情報の設定はLearn確認済み（Billing Administrator以上）。セキュリティの既定値群の管理導線の画面上の位置は本調査では未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/properties-area>

### 9. 概要 > 推奨事項

- **階層**: Entra ID > 概要 > 推奨事項
- **英語表記**: Entra ID > Overview > Recommendations
- **機能内容**: テナント構成をMicrosoftのベストプラクティスと比較した改善提案（Microsoft Entra recommendations）の一覧タブ。IDセキュアスコアの対象となるセキュリティ推奨事項もフィルターで確認できる。
- **主な設定値と違い**: 各推奨事項のステータス変更（対応予定／リスク受容／計画済み／サードパーティで解決／代替緩和策で解決）。リスク受容にするとスコア計算から除外される。
- **推奨される設定（想定）**: 定期的に確認し、重要度の高い推奨事項から対応するのが良いと想定する（Microsoftはスコアの絶対値より重要項目への対応を推奨）。
- **呼び出し手順・表示条件**: Entra ID > 概要 のページ内タブ
- **備考**: 閲覧はService Support Administrator以上、ステータス更新は対象領域の管理者ロールが必要。一部推奨事項の表示には有償ライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-identity-secure-score>

### 10. 概要 > テナントの管理

- **階層**: Entra ID > 概要 > テナントの管理
- **英語表記**: Entra ID > Overview > Manage tenants
- **機能内容**: アクセス可能なテナントの一覧表示・切り替え・新規テナント作成を行う画面。テナント作成は監査ログにDirectoryManagement/Create Companyとして記録され、作成者に新テナントのGlobal Administratorが自動付与される。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。一般ユーザーによるテナント作成の可否は「ユーザー設定」の「テナントを作成できないように非管理者ユーザーを制限する」で制御する。
- **推奨される設定（想定）**: テナント作成制限を有効（Yes）にし、必要な担当者のみTenant Creatorロールを付与するのが良いと想定する（統制外テナントの乱立防止という一般的ガバナンス観点）。
- **呼び出し手順・表示条件**: Entra ID > 概要 ページ上部のボタン
- **備考**: ボタン表記・画面詳細は未確認。テナント作成制限の説明はLearn確認済み
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions>

### 11. ユーザー > すべてのユーザー

- **階層**: Entra ID > ユーザー > すべてのユーザー
- **英語表記**: Entra ID > Users > All users
- **機能内容**: テナント内の全ユーザー（内部メンバー／内部ゲスト／外部メンバー／外部ゲスト）の一覧・検索・作成・招待・削除を行う中心画面。個々のユーザーを開くとプロパティ・割り当て（グループ／ロール／管理単位）・認証方法等を管理できる。
- **主な設定値と違い**: 新規ユーザー作成（UPN・表示名・パスワード自動生成・アカウント有効化=既定オン）、外部ユーザーの招待（招待メッセージ付き）、プロパティ編集、削除。作成時にグループ/ロールを最大20件割り当て可能。
- **推奨される設定（想定）**: 作成はUser Administrator、招待はGuest Inviterなど最小特権ロールでの運用が良いと想定する（Microsoft推奨）。
- **備考**: ユーザー削除はUser Administrator以上。管理者の削除には上位ロール（Privileged Authentication Administrator等）が必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users>

### 12. ユーザー > 削除されたユーザー

- **階層**: Entra ID > ユーザー > 削除されたユーザー
- **英語表記**: Entra ID > Users > Deleted users
- **機能内容**: 削除後30日以内のユーザーを表示し、復元または完全削除を行う画面。30日を経過すると自動的に完全削除され復元できない。
- **主な設定値と違い**: 設定項目なし（復元／完全削除の操作のみ）
- **推奨される設定（想定）**: 誤削除に備え、完全削除は30日の猶予を待つ運用が良いと想定する（既定の保持動作を活かす一般的観点）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users>

### 13. ユーザー > ユーザー設定

- **階層**: Entra ID > ユーザー > ユーザー設定
- **英語表記**: Entra ID > Users > User settings
- **機能内容**: 一般ユーザー（メンバー）とゲストの既定アクセス許可を制御する画面。アプリ登録の可否、管理ポータルへのアクセス制限、LinkedIn連携、テナント作成制限、ゲストアクセス制限などを設定する。
- **主な設定値と違い**: アプリケーションの登録（既定=可。Noにする場合はApplication Developerロールで個別許可）／Microsoft Entra管理ポータルへのアクセス制限（既定=No。Yesでも深いリンクやAPIは遮断されず、セキュリティ対策ではないとLearnに明記）／LinkedInアカウント接続／テナント作成制限／ゲストユーザーアクセス制限（同等アクセス・制限付き=既定・最も制限）等。
- **推奨される設定（想定）**: アプリ登録=Noとし必要者へApplication Developerを付与、テナント作成制限=Yesが良いと想定する（一般的ガバナンス観点）。管理ポータル制限は摩擦の追加に過ぎないため、確実に制御する場合は条件付きアクセスでWindows Azure Service Management APIを対象にするのが良いと想定する（Microsoftの案内）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions>

### 14. ユーザー > ユーザーごとの MFA

- **階層**: Entra ID > ユーザー > ユーザーごとの MFA
- **英語表記**: Entra ID > Users > Per-user MFA
- **機能内容**: レガシーのユーザー単位MFAの状態（無効／有効／強制）を表示・変更する画面。条件付きアクセスやセキュリティの既定値群を使う場合はこの画面での有効化は不要で、状態が「無効」のままでも問題ない。
- **主な設定値と違い**: ユーザー状態: 無効（既定）／有効（登録後に自動で強制へ遷移。レガシー認証は登録完了まで動作）／強制（レガシー認証はアプリパスワード必須）。サービス設定（アプリパスワード・信頼できるIP・記憶日数等）への導線もここにある。
- **推奨される設定（想定）**: 条件付きアクセスポリシーを使用する場合はユーザーごとのMFAを有効化・強制しないことが良いと想定する（Learnに「Don't enable or enforce」と明記。P1未満でCAを使えない場合の代替手段）。
- **呼び出し手順・表示条件**: Entra ID > ユーザー > すべてのユーザー 画面上部の「Per-user MFA」ボタン
- **備考**: 操作にはAuthentication Policy Administrator以上。Graph(beta)のperUserMfaStateでも管理可能
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-userstates>

### 15. ユーザー > パスワード リセット

- **階層**: Entra ID > ユーザー > パスワード リセット
- **英語表記**: Entra ID > Users > Password reset
- **機能内容**: セルフサービスパスワードリセット（SSPR）設定への経路。実体はEntra ID直下の「パスワード リセット」と同一のレガシーSSPRポリシー画面群（プロパティ／認証方法／登録／通知等）に到達する。
- **主な設定値と違い**: Entra ID > パスワード リセット の各行を参照
- **推奨される設定（想定）**: Entra ID > パスワード リセット の各行を参照
- **呼び出し手順・表示条件**: Entra ID > ユーザー 配下のメニュー項目
- **備考**: Users配下経路の2026年版メニュー表記は未確認（依頼元情報ではLearn 2026-01版に経路記載あり）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr>

### 16. グループ > すべてのグループ

- **階層**: Entra ID > グループ > すべてのグループ
- **英語表記**: Entra ID > Groups > All groups
- **機能内容**: セキュリティグループ・Microsoft 365グループの一覧・作成・編集・削除を行う画面。メンバー／所有者の管理、グループの入れ子（セキュリティグループ）、ロール割り当て可能グループの作成もここから行う。
- **主な設定値と違い**: 新規グループ作成（グループの種類／名前／メールアドレス=M365のみ／メンバーシップの種類=割り当て済み・動的）、「Microsoft Entraロールをグループに割り当てできる」トグル（P1以上・Privileged Role Administrator必要・作成時のみ設定可）。
- **推奨される設定（想定）**: グループ管理はGroups AdministratorまたはUser Administratorの最小特権での運用が良いと想定する（Microsoft推奨）。ロール割り当て用グループは要件がある場合のみ作成するのが良いと想定する。
- **備考**: 動的メンバーシップのルール編集にはGroups Administrator等のロールが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups>

### 17. グループ > 削除済みのグループ

- **階層**: Entra ID > グループ > 削除済みのグループ
- **英語表記**: Entra ID > Groups > Deleted groups
- **機能内容**: 削除されたMicrosoft 365グループを一覧表示し、30日以内であれば復元できる画面。期間経過後は完全に削除される。
- **主な設定値と違い**: 設定項目なし（復元／完全削除の操作のみ）
- **推奨される設定（想定）**: 該当なし
- **備考**: セキュリティグループは即時完全削除で復元対象外とされるが、本調査ではその記載箇所を未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups>

### 18. グループ > グループ設定

- **階層**: Entra ID > グループ > グループ設定
- **英語表記**: Entra ID > Groups > Group settings
- **機能内容**: グループに関するテナント共通設定の画面群。セルフサービスグループ管理の可否、Microsoft 365グループの有効期限ポリシー、グループ命名ポリシー（プレフィックス／サフィックス、禁止語）などを構成する。
- **主な設定値と違い**: セルフサービスグループ管理（所有者によるアクセス要求管理の許可）／有効期限（対象M365グループ、期間、所有者への更新通知）／命名ポリシー（属性ベースの接頭辞・接尾辞、カスタム禁止語）。セキュリティグループ・M365グループの作成可否は「ユーザー設定」側。
- **推奨される設定（想定）**: 命名ポリシーと有効期限の設定によりグループの乱立・放置を防ぐのが良いと想定する（一般的ガバナンス観点）。
- **備考**: 2026年版の表記・画面構成（全般／有効期限／命名ポリシーの分割方法）は未確認。有効期限・命名ポリシーはP1以上
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups>

### 19. デバイス > 概要

- **階層**: Entra ID > デバイス > 概要
- **英語表記**: Entra ID > Devices > Overview
- **機能内容**: デバイスID管理のダッシュボード。総デバイス数・古いデバイス・非準拠デバイス・非管理デバイスの集計と、Intune・条件付きアクセス・BitLockerキー等へのリンクを表示する。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし
- **備考**: 件数はリアルタイム更新ではなく数時間ごとの反映とLearnに記載
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities>

### 20. デバイス > すべてのデバイス

- **階層**: Entra ID > デバイス > すべてのデバイス
- **英語表記**: Entra ID > Devices > All devices
- **機能内容**: Entra参加／ハイブリッド参加／Entra登録デバイス、Autopilotデバイス、Universal Printプリンター等の一覧・検索画面。デバイスの有効化・無効化・削除、Intune管理画面への遷移、CSVエクスポートができる。
- **主な設定値と違い**: 有効/無効の切替（無効化でPRT・更新トークンを失効させ認証を遮断）、削除（BitLockerキー等の付随情報も消え復元不可）、フィルター（参加の種類／準拠状態／OS／MDM／管理単位等）、列のカスタマイズとダウンロード。
- **推奨される設定（想定）**: 紛失・退役デバイスは削除前にIntune側でワイプ/廃止を済ませるのが良いと想定する（Learnの手順上の注意）。有効/無効はIntune AdministratorまたはCloud Device Administrator、削除はCloud Device Administrator等が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities>

### 21. デバイス > デバイスの設定

- **階層**: Entra ID > デバイス > デバイスの設定
- **英語表記**: Entra ID > Devices > Device settings
- **機能内容**: デバイスの参加・登録に関するテナント設定画面。誰がデバイスをEntra参加できるか、参加・登録時のMFA要求、ユーザーあたり最大デバイス数、ローカル管理者の扱い、LAPS、BitLockerキーのセルフサービス回復制限などを構成する。
- **主な設定値と違い**: 「ユーザーはデバイスをMicrosoft Entra IDに参加させることができる」（既定=すべて）／デバイス登録の可否／参加・登録時にMFAを要求（既定=いいえ）／最大デバイス数（既定=50、最大100または無制限）／Entra参加デバイスの追加のローカル管理者／参加実行ユーザーをローカル管理者に追加するか／Entra LAPSの有効化（プレビュー）／非管理者のBitLockerキー回復制限／Enterprise State Roaming。
- **推奨される設定（想定）**: MFA要求はこのトグルではなく条件付きアクセスの「デバイスの登録または参加」ユーザーアクションでの強制が良いと想定する（Microsoft推奨。CAを使う場合このトグルはNoにする必要があるとLearnに記載）。
- **備考**: 読み書きはCloud Device Administrator。BitLocker回復制限の変更はPrivileged Role Administrator以上
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities>

### 22. デバイス > BitLocker キー

- **階層**: Entra ID > デバイス > BitLocker キー
- **英語表記**: Entra ID > Devices > BitLocker keys
- **機能内容**: Entra IDにキーを保管しているWindowsデバイスのBitLocker回復キーを検索・表示・コピーする画面。キー表示はKeyManagementカテゴリの監査ログに記録される。
- **主な設定値と違い**: 設定項目なし（表示・コピー操作のみ）。ユーザー自身の回復可否は「デバイスの設定」の制限トグルで制御。
- **推奨される設定（想定）**: 閲覧可能ロール（Cloud Device Administrator／Helpdesk Administrator／Intune Administrator／Security Administrator／Security Reader）を必要最小限にするのが良いと想定する（一般的ガバナンス観点）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities>

### 23. Agent identities > All agent identities

- **階層**: Entra ID > Agent identities > All agent identities
- **機能内容**: テナント内のAIエージェントID（エージェントIDオブジェクトおよびサービスプリンシパル型エージェント）を一覧・検索・フィルターする画面。各エージェントの状態（アクティブ/無効）の切替、所有者・スポンサー、付与済みアクセス許可・Entraロール、監査ログ・サインインログを確認できる。
- **主な設定値と違い**: エージェントIDの有効化/無効化、列のカスタマイズ（名前／作成日／状態／オブジェクトID／Blueprint App ID／所有者とスポンサー等）、フィルター。
- **推奨される設定（想定）**: 閲覧は既定ユーザー権限で可能なため、管理操作（Agent ID Administrator／Cloud Application Administrator）の付与を最小限にし、不要なエージェントは無効化する運用が良いと想定する（最小特権の一般的観点）。
- **備考**: Learn 2026-05版の経路表記は「Entra ID > Agents > Agent identities」であり、依頼元JSONの「Agent identities > All agent identities」との表記差異あり（実UIは未確認）。Agent registry／Agent collectionsブレードの2026-05-01廃止は依頼元情報でLearn上は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/agent-lists>

### 24. エンタープライズ アプリケーション > すべてのアプリケーション

- **階層**: Entra ID > エンタープライズ アプリケーション > すべてのアプリケーション
- **英語表記**: Entra ID > Enterprise apps > All applications
- **機能内容**: テナント内のエンタープライズアプリケーション（サービスプリンシパル）の一覧・検索画面。各アプリを開くとSSO構成、ユーザー割り当て、プロビジョニング、所有者、アクセス許可等を管理できる。
- **主な設定値と違い**: フィルター: アプリケーションの種類（エンタープライズ／Microsoft／マネージドID／Agent ID(プレビュー)／すべて）、アプリケーションの状態・表示・作成日・割り当て必須・App Proxy・所有者・識別子URI等。閲覧自体の設定項目はなし。
- **推奨される設定（想定）**: 定期的な棚卸し（未使用アプリ・過剰な許可の確認）が良いと想定する（一般的ガバナンス観点）。管理はCloud Application Administrator以上。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/view-applications-portal>

### 25. エンタープライズ アプリケーション > アプリケーション プロキシ

- **階層**: Entra ID > エンタープライズ アプリケーション > アプリケーション プロキシ
- **英語表記**: Entra ID > Enterprise apps > Application proxy
- **機能内容**: オンプレミスWebアプリを外部公開しSSO・条件付きアクセス・MFAを適用するアプリケーションプロキシの構成画面。プライベートネットワークコネクタ（アウトバウンド接続のみ）とコネクタグループの管理、アプリの公開を行う。
- **主な設定値と違い**: コネクタのダウンロード・登録、コネクタグループ、アプリ公開（外部URL／内部URL、事前認証=Entra ID推奨またはパススルー、SSO方式=KCD/ヘッダー/パスワード/SAML等）。
- **推奨される設定（想定）**: 事前認証はEntra ID（パススルーではなく）とし、条件付きアクセスと組み合わせるのが良いと想定する（Learnのセキュリティ上の利点として記載。VPN/リバースプロキシ代替の位置付け）。
- **備考**: 利用にはEntra ID P1以上が必要とされるが、本調査で取得した範囲ではライセンス記載を未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy>

### 26. エンタープライズ アプリケーション > 同意とアクセス許可

- **階層**: Entra ID > エンタープライズ アプリケーション > 同意とアクセス許可
- **英語表記**: Entra ID > Enterprise apps > Consent and permissions
- **機能内容**: ユーザーがアプリへ同意（コンセント）できる範囲を制御する画面。ユーザー同意設定、グループ所有者の同意設定、アクセス許可の分類（低・中・高影響）、管理者の同意設定を構成する。
- **主な設定値と違い**: ユーザー同意: 許可しない／検証済み発行元のアプリに選択したアクセス許可のみ許可（低影響に分類した許可のみ）／すべてのアプリに同意を許可（既定）。グループ所有者の同意可否。管理者の同意要求ワークフローの設定タブもここ。
- **推奨される設定（想定）**: 「検証済み発行元のアプリに選択したアクセス許可のみ許可」への制限が良いと想定する（不正アプリによる同意フィッシング対策としてMicrosoft推奨。あわせて低影響アクセス許可の分類設定が必要）。
- **備考**: 変更にはGlobal Administrator（管理センター操作時）が必要とLearnに記載。既存の同意は設定変更後も残るため別途見直しが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent>

### 27. エンタープライズ アプリケーション > 管理者の同意要求

- **階層**: Entra ID > エンタープライズ アプリケーション > 管理者の同意要求
- **英語表記**: Entra ID > Enterprise apps > Admin consent requests
- **機能内容**: ユーザーが同意できないアプリについて管理者承認を要求できるワークフローの受付画面。レビュー担当者は保留中の要求を確認し、承認・拒否・ブロックを行う。
- **主な設定値と違い**: ワークフロー有効/無効（既定=無効）、レビュー担当者（ユーザー/グループ/ロール。指定しても権限昇格はしない）、要求時メール通知、期限リマインダー、要求の有効期限（日数）。Graphアプリケーション許可の承認はGlobal Administratorのみ可能。
- **推奨される設定（想定）**: ユーザー同意を制限する場合はワークフローを有効化し、情報システム部門のレビュー担当者と通知を設定するのが良いと想定する（制限の受け皿としてMicrosoftが案内）。
- **備考**: 設定変更はGlobal Administratorが必要。有効化の反映に最大1時間
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow>

### 28. アプリの登録 > すべてのアプリケーション

- **階層**: Entra ID > アプリの登録 > すべてのアプリケーション
- **英語表記**: Entra ID > App registrations > All applications
- **機能内容**: テナント内の全アプリ登録（アプリケーションオブジェクト）の一覧タブ。新規登録では名前・サポートされるアカウントの種類・リダイレクトURIを指定し、登録後に証明書とシークレット・APIのアクセス許可等を構成する。
- **主な設定値と違い**: 新規登録: サポートされるアカウントの種類（この組織のみ＝推奨／マルチテナント／マルチテナント+個人アカウント／個人のみ）。新規登録アプリは既定でユーザーのマイアプリに非表示。
- **推奨される設定（想定）**: アカウントの種類は「単一テナントのみ」を既定とするのが良いと想定する（Learnで大半のアプリに推奨と記載）。シークレットより証明書・マネージドIDの利用が良いと想定する（一般的推奨）。
- **呼び出し手順・表示条件**: アプリの登録ページ内のタブ
- **備考**: 登録はApplication Developer以上
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app>

### 29. アプリの登録 > 所有しているアプリケーション

- **階層**: Entra ID > アプリの登録 > 所有しているアプリケーション
- **英語表記**: Entra ID > App registrations > Owned applications
- **機能内容**: サインイン中のユーザーが所有者になっているアプリ登録のみを表示するタブ。既定表示はこちらで、全件は「すべてのアプリケーション」タブに切り替えて確認する。
- **主な設定値と違い**: 設定項目なし（表示のみ）
- **推奨される設定（想定）**: 該当なし
- **呼び出し手順・表示条件**: アプリの登録ページ内のタブ
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal>

### 30. アプリの登録 > 削除されたアプリケーション

- **階層**: Entra ID > アプリの登録 > 削除されたアプリケーション
- **英語表記**: Entra ID > App registrations > Deleted applications
- **機能内容**: 削除されたアプリ登録を表示し、一定期間内であれば復元できるタブ。所有していたアプリの復元はアプリ所有者の既定権限にも含まれる。
- **主な設定値と違い**: 設定項目なし（復元／完全削除の操作のみ）
- **推奨される設定（想定）**: 該当なし
- **呼び出し手順・表示条件**: アプリの登録ページ内のタブ
- **備考**: 復元可能期間（30日とされる）は本調査では未確認

### 31. ロールと管理者 > ロールと管理者

- **階層**: Entra ID > ロールと管理者 > ロールと管理者
- **英語表記**: Entra ID > Roles & admins > Roles & admins
- **機能内容**: Microsoft Entra組み込みロール・カスタムロールの一覧と、各ロールへのユーザー／ロール割り当て可能グループ／エージェントIDの割り当てを行う画面。テナントスコープのほか、アプリ登録や管理単位スコープの割り当てもできる。
- **主な設定値と違い**: ロールへの割り当て追加/削除。P2+PIM環境では資格のある(eligible)/アクティブ、開始・終了日時付きの割り当てが可能。
- **推奨される設定（想定）**: 最小特権ロールの利用、Global Administratorの限定（緊急時用途）、P2があればPIMによる時限付与が良いと想定する（Microsoft推奨）。割り当て操作はPrivileged Role Administrator以上。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal>

### 32. ロールと管理者 > 管理単位

- **階層**: Entra ID > ロールと管理者 > 管理単位
- **英語表記**: Entra ID > Roles & admins > Admin units
- **機能内容**: 組織を部門・拠点等の単位に分割し、その範囲内だけを管理できる管理者を置くための管理単位（AU）の作成・削除・メンバー管理画面。ロールをAUスコープで割り当てると、権限はAUメンバーの管理に限定される。
- **主な設定値と違い**: AUの作成（名前・説明）、制限付き管理AU（テナントレベル管理者からの保護。作成時トグル）、メンバー（ユーザー/グループ/デバイス）の追加、AUスコープのロール割り当て。
- **推奨される設定（想定）**: 拠点・子会社単位の権限委任が必要な場合に活用し、AU管理者にはP1ライセンスが必要な点に留意するのが良いと想定する（Learn記載の前提）。
- **備考**: 作成・削除はPrivileged Role Administrator。AU管理者ごとにP1が必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-manage>

### 33. ロールと管理者 > 委任された管理者パートナー

- **階層**: Entra ID > ロールと管理者 > 委任された管理者パートナー
- **英語表記**: Entra ID > Roles & admins > Delegated admin partners
- **機能内容**: CSP等のパートナーに付与した委任管理（GDAP: 粒度の細かい委任された管理者特権）関係を確認・削除する画面。GDAPではパートナーが顧客承認済みのEntraロールのみを、期限付きで行使できる。
- **主な設定値と違い**: 設定項目なし（パートナー関係の確認・削除操作が中心）
- **推奨される設定（想定）**: 不要になったパートナー関係の削除と、承認ロールの最小化・定期的な見直しが良いと想定する（GDAPの最小特権原則。旧DAPからの移行はMicrosoft主導で実施済み）。
- **備考**: Entra側ページ単体のLearn記事は確認できず、画面詳細は未確認。GDAPの仕組みはPartner Center文書で確認
- **参考URL**: <https://learn.microsoft.com/en-us/partner-center/customers/gdap-introduction>

### 34. 課金 > ライセンス

- **階層**: Entra ID > 課金 > ライセンス
- **英語表記**: Entra ID > Billing > Licenses
- **機能内容**: 製品（サブスクリプション）ごとのライセンス数・割り当て状況を確認し、ユーザーおよびグループへの割り当て・解除（グループベースライセンス）を行う画面。購入・解約などのサブスクリプション管理はMicrosoft 365管理センター側で行う。
- **主な設定値と違い**: ライセンスの割り当て/解除（一度に最大20のユーザー/グループ）、サービスプラン単位のオン/オフ、エラーと問題（不足・競合・使用場所未設定等）の確認と再処理。
- **推奨される設定（想定）**: 一定規模以上ではグループベースライセンスの利用が良いと想定する（Microsoftの案内。入れ子グループ非対応、使用場所の設定を作成フローに含める推奨あり）。操作はLicense Administrator以上。
- **備考**: Entra管理センター側の画面表記はLearnがM365管理センター文書へ統合されており、Entra側の表記詳細は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses>

### 35. 外部 ID > テナント間アクセス設定

- **階層**: Entra ID > 外部 ID > テナント間アクセス設定
- **英語表記**: Entra ID > External Identities > Cross-tenant access settings
- **機能内容**: 他のMicrosoft Entra組織とのB2Bコラボレーション／B2B直接接続の受信・送信アクセスと信頼設定を制御する画面。既定設定（全外部組織向け）と組織別設定、Microsoftクラウド間設定、テナント間同期の許可を構成する。
- **主な設定値と違い**: 既定値: B2Bコラボ=受信・送信とも許可、B2B直接接続=すべてブロック、MFA・準拠デバイス等の要求は信頼しない、テナント間同期=なし。組織別設定は既定より優先。信頼設定（MFA/準拠デバイス/ハイブリッド参加デバイスの要求を信頼）、招待の自動引き換え、引き換え順序（フォールバックIdPのMSA無効化等）、テナント制限(V2)。
- **推奨される設定（想定）**: 状況依存。頻繁に協業する組織にはMFA要求の信頼を設定し再MFAを削減するのが一般的と想定する。受信/送信のブロック変更は業務影響が大きいため、事前にサインインログ等で影響分析することがLearnで強く推奨されている。
- **備考**: 構成はSecurity Administrator以上。信頼設定や特定ユーザー/アプリへの適用にはP1が必要。設定変更は保護されたアクション（CAで追加保護可能）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview>

### 36. 外部 ID > すべての ID プロバイダー

- **階層**: Entra ID > 外部 ID > すべての ID プロバイダー
- **英語表記**: Entra ID > External Identities > All identity providers
- **機能内容**: B2Bゲストのサインインに使えるIDプロバイダーを構成する画面。Microsoft Entraアカウント・Microsoftアカウントは既定で利用可能で、メールワンタイムパスコード、Google・Facebookフェデレーション、SAML/WS-Fed直接フェデレーションを追加できる。
- **主な設定値と違い**: メールワンタイムパスコードの有効化、Googleフェデレーション（クライアントID/シークレット）、Facebook（セルフサービスサインアップ用）、SAML/WS-Fed IdPフェデレーションの追加。
- **推奨される設定（想定）**: 可能な限りIdPフェデデレーションを構成し、ゲストにシームレスなサインインを提供するのが良いと想定する（Learnの最適化推奨）。構成はExternal Identity Provider Administrator以上。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/external-id/identity-providers>

### 37. 外部 ID > 外部コラボレーションの設定

- **階層**: Entra ID > 外部 ID > 外部コラボレーションの設定
- **英語表記**: Entra ID > External Identities > External collaboration settings
- **機能内容**: ゲストユーザーのディレクトリアクセス範囲、ゲスト招待できるロール、セルフサービスサインアップ、外部ユーザーの退出設定、招待可能ドメインの許可/拒否リストを構成する画面。
- **主な設定値と違い**: ゲストユーザーアクセス: メンバーと同等／制限付き（既定）／自身のオブジェクトのみ（最も制限）。ゲスト招待: 誰でも可（既定・ゲスト含む）／メンバーと特定ロール／特定ロールのみ（User Administrator・Guest Inviter）／誰も不可。ユーザーフロー経由のセルフサービスサインアップ（Yes/No）。外部ユーザーの退出許可。コラボレーション制限（ドメイン許可リスト／拒否リスト）。
- **推奨される設定（想定）**: 招待権限を特定ロールに限定し、必要に応じてドメイン制限を併用するのが良いと想定する（一般的ガバナンス観点。厳格化の度合いは協業形態に依存）。ゲストアクセスは既定の「制限付き」以上の制限が良いと想定する。
- **備考**: 変更にはGlobal AdministratorまたはExternal Identity Provider Administrator等が必要。退出設定はプロパティのプライバシー情報登録が前提
- **参考URL**: <https://learn.microsoft.com/en-us/entra/external-id/external-collaboration-settings-configure>

### 38. 条件付きアクセス > 概要

- **階層**: Entra ID > 条件付きアクセス > 概要
- **英語表記**: Entra ID > Conditional Access > Overview
- **機能内容**: 条件付きアクセスのサマリーページ。有効／レポート専用ポリシー数、ユーザー・エージェントのアクティビティ、アプリ・デバイス、セキュリティアラートと推奨を表示し、Coverageタブで直近7日のポリシー適用範囲（保護されていないアプリ）を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: Coverageタブでポリシー未適用アプリを定期確認するのが良いと想定する（適用漏れ検出の観点）。
- **備考**: 閲覧はSecurity Reader以上。条件付きアクセスはP1以上（リスクベースはP2）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview>

### 39. 条件付きアクセス > ポリシー

- **階層**: Entra ID > 条件付きアクセス > ポリシー
- **英語表記**: Entra ID > Conditional Access > Policies
- **機能内容**: 条件付きアクセスポリシーの一覧・作成・編集画面。割り当て（ユーザー/エージェント、対象リソース、ネットワーク、条件）と、アクセス制御（ブロック／MFA・認証強度・準拠デバイス・利用規約等の許可制御、セッション制御）を組み合わせてゼロトラストのアクセス制御を構成する。
- **主な設定値と違い**: ポリシー状態: オン／オフ／レポート専用。テンプレートからの作成可。許可制御（MFA、認証強度、準拠デバイス、ハイブリッド参加、承認済みアプリ、アプリ保護ポリシー、パスワード変更、利用規約）、セッション制御（サインイン頻度等）。
- **推奨される設定（想定）**: 管理者へのMFA必須・レガシー認証ブロック・全ユーザーMFAなどの共通ポリシーをまずレポート専用で試験し、緊急アクセス用アカウントを除外した上で有効化するのが良いと想定する（Microsoft推奨）。ライセンス失効時はポリシーが自動無効化されない点に留意。
- **備考**: 作成・編集はConditional Access Administrator以上。P1以上必須
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview>

### 40. 条件付きアクセス > 分析情報とレポート

- **階層**: Entra ID > 条件付きアクセス > 分析情報とレポート
- **英語表記**: Entra ID > Conditional Access > Insights and reporting
- **機能内容**: 条件付きアクセスポリシーの適用状況・影響をワークブックで可視化するレポート画面。レポート専用モードのポリシーが本番適用された場合の影響評価にも使う。
- **主な設定値と違い**: 設定項目なし（表示・分析のみ）。利用にはログのLog Analyticsワークスペースへの送信（診断設定）が前提。
- **推奨される設定（想定）**: 新規ポリシー有効化前にレポート専用モードと本画面で影響確認するのが良いと想定する（Microsoftの展開手順）。
- **備考**: 個別のLearnページは本調査では未取得のため画面詳細は未確認。Log Analytics連携が前提である点はWhat Ifドキュメント等で言及を確認

### 41. 条件付きアクセス > ネームド ロケーション

- **階層**: Entra ID > 条件付きアクセス > ネームド ロケーション
- **英語表記**: Entra ID > Conditional Access > Named locations
- **機能内容**: 条件付きアクセスのネットワーク条件で使う場所（ネームドロケーション）を定義する画面。IPv4/IPv6範囲（信頼済みマーク可）や国・地域（IPまたはGPS判定、未知の国を含めるオプション）を登録する。
- **主な設定値と違い**: IP範囲ロケーション（最大195箇所・1箇所あたり2000範囲・/8より大きいCIDRのみ）、「信頼できる場所として設定」、国/地域ロケーション（IP判定またはAuthenticatorのGPS判定、未知の国を含める）。旧MFA信頼済みIPも一覧に表示される。
- **推奨される設定（想定）**: 本社等の固定グローバルIPを信頼済みロケーションとして登録するのが良いと想定する（ID保護のリスク精度向上にも寄与するとLearnに記載）。国ブロックは誤遮断リスクがあるため十分なテストの上で使用するのが良いと想定する。
- **備考**: 作成・更新はConditional Access Administrator以上。削除は30日以内なら復元可能
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-assignment-network>

### 42. 条件付きアクセス > 認証強度

- **階層**: Entra ID > 条件付きアクセス > 認証強度
- **英語表記**: Entra ID > Conditional Access > Authentication strengths
- **機能内容**: 条件付きアクセスの「認証強度を要求」制御で使う認証方法の組み合わせ（強度）を管理する画面。組み込み3種（多要素認証／パスワードレスMFA／フィッシング耐性MFA）に加えカスタム強度を作成できる。
- **主な設定値と違い**: 組み込み強度は変更不可。カスタム強度で許可する方法の組み合わせを選択。フィッシング耐性MFA＝Windows Hello for Business・FIDO2セキュリティキー(パスキー)・証明書ベース認証(多要素)。
- **推奨される設定（想定）**: 管理者や機微リソースにはフィッシング耐性MFA強度の要求が良いと想定する（Microsoftのゼロトラスト推奨方向）。「MFAを要求」制御との併用は不可な点に留意。
- **備考**: 認証方法配下にも同名メニューがあり同一機能。P1以上
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths>

### 43. 条件付きアクセス > 認証コンテキスト

- **階層**: Entra ID > 条件付きアクセス > 認証コンテキスト
- **英語表記**: Entra ID > Conditional Access > Authentication context
- **機能内容**: SharePointサイトの秘密度ラベルやアプリ内の機微な操作に条件付きアクセスポリシーを紐付けるための認証コンテキストを定義・公開する画面。定義したコンテキストをポリシーの対象リソースとして選択して使う。
- **主な設定値と違い**: コンテキストの表示名・説明・アプリへの公開（発行）可否。
- **推奨される設定（想定）**: 機微データ・特権操作に段階的な追加保護（例: フィッシング耐性MFA）を適用する用途での利用が良いと想定する（状況依存）。
- **備考**: 個別のLearnページは本調査では未取得のため、上限数等の詳細は未確認

### 44. 条件付きアクセス > 利用規約

- **階層**: Entra ID > 条件付きアクセス > 利用規約
- **英語表記**: Entra ID > Conditional Access > Terms of use
- **機能内容**: リソースアクセス前にユーザーへ利用規約（PDF）への同意を求める仕組みの管理画面。条件付きアクセスの許可制御として適用し、同意・拒否の状況をユーザー単位で追跡できる。多言語PDFに対応する。
- **主な設定値と違い**: 新しい規約: 名前／PDF（言語別に複数可、モバイル向けは24ポイント推奨）／表示名／ユーザーに規約の展開を要求（オン/オフ）／デバイスごとに同意を要求／同意の有効期限（開始日と頻度）／再同意までの日数／CAテンプレート（カスタム or 後で作成）。テナント上限40件。
- **推奨される設定（想定）**: 全社適用時はサービスアカウントをCAポリシーから除外するのが良いと想定する（Learnに明記）。バージョン更新時の再同意要求は必要性に応じて選択（状況依存）。
- **備考**: P1以上。作成・変更はConditional Access Administrator、閲覧はSecurity Reader以上。デバイスごとの同意はIntune Enrollmentアプリ非対応・B2B非対応
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/terms-of-use>

### 45. 条件付きアクセス > VPN 接続

- **階層**: Entra ID > 条件付きアクセス > VPN 接続
- **英語表記**: Entra ID > Conditional Access > VPN connectivity
- **機能内容**: Windowsの条件付きアクセス連動VPN（Always On VPN）向けに、VPN接続用のルート証明書を作成・管理する画面。作成した証明書によりVPNクライアントへの証明書発行が可能になる。
- **主な設定値と違い**: VPN証明書（ルート証明書）の新規作成・失効。
- **推奨される設定（想定）**: 該当なし（Always On VPNの証明書ベース認証を構成する場合のみ使用。状況依存）。
- **備考**: 個別のLearnページは本調査では未取得のため詳細未確認

### 46. 条件付きアクセス > What If

- **階層**: Entra ID > 条件付きアクセス > What If
- **英語表記**: Entra ID > Conditional Access > What If
- **機能内容**: 指定したユーザー・エージェントID・サービスプリンシパルのサインインシナリオを模擬し、どの条件付きアクセスポリシーが適用/非適用になるかを評価するツール。What If評価APIに基づき、実際の認証ロジックに沿った結果を返す。
- **主な設定値と違い**: 評価条件の入力: ID（必須）、対象リソース／ユーザーアクション／認証コンテキスト（必須）、デバイスプラットフォーム・クライアントアプリ（必須）、その他条件（既定=なし）。有効またはレポート専用のポリシーのみ評価対象。
- **推奨される設定（想定）**: ポリシー変更前の影響確認・トラブルシューティングに利用するのが良いと想定する（Microsoftの案内）。サービス依存関係（例: Teams→Exchange Online）は評価されない点に留意。
- **呼び出し手順・表示条件**: Entra ID > 条件付きアクセス > ポリシー 画面上部のツール
- **備考**: アプリ指定はApp ID指定が必要（Office 365等のアプリグループは一致しない）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool>

### 47. 認証方法 > ポリシー

- **階層**: Entra ID > 認証方法 > ポリシー
- **英語表記**: Entra ID > Authentication methods > Policies
- **機能内容**: サインインとSSPRで利用できる認証方法（パスキー(FIDO2)・Microsoft Authenticator・SMS・音声通話・Temporary Access Pass・OATHトークン・証明書ベース認証等）を、方法ごとに有効化し対象ユーザー/グループと詳細パラメーターを設定する画面。認証方法管理の推奨(現行)方式。
- **主な設定値と違い**: 各方法の有効/無効と対象（全ユーザーまたはグループ）、方法別の構成（例: Authenticatorの場所・アプリ名表示、音声通話の会社電話許可）。「移行の管理」で移行前/移行中/移行完了を切替。多数グループ指定でポリシー20KB超過時は保存不可の既知事象あり。
- **推奨される設定（想定）**: レガシーMFA/SSPRポリシーからの移行完了が良いと想定する（2025年9月30日以降レガシー側での認証方法管理は不可とMicrosoftが告知。移行ガイドの利用を推奨）。パスキー等のフィッシング耐性方法の有効化が良いと想定する。
- **備考**: 管理はAuthentication Policy Administrator以上。セキュリティの質問は現状レガシーSSPRポリシーのみで管理
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods-manage>

### 48. 認証方法 > パスワード保護

- **階層**: Entra ID > 認証方法 > パスワード保護
- **英語表記**: Entra ID > Authentication methods > Password protection
- **機能内容**: 弱いパスワードを禁止するEntraパスワード保護の設定画面。Microsoftが管理するグローバル禁止パスワードリストは全テナントに自動適用され、組織固有語のカスタム禁止リストとスマートロックアウト、オンプレミスAD DSへの適用を構成する。
- **主な設定値と違い**: カスタム禁止パスワードリスト（有効/無効、最大1000語。社名・製品名等の基本語を登録）、スマートロックアウトのしきい値・期間、Windows Server Active Directoryでのパスワード保護（有効/無効、モード=監査/強制）。グローバルリストは無効化不可。
- **推奨される設定（想定）**: カスタムリストには変形パターンではなく基本語のみ登録するのが良いと想定する（ファジーマッチで変形は自動検出されるとLearnに記載）。オンプレ展開時はまず監査モードで影響を確認してから強制に切り替えるのが良いと想定する（Microsoftの一般的手順）。
- **備考**: カスタムリストはP1以上（クラウド専用ユーザーのグローバルリストはFree）。スマートロックアウトの既定値（しきい値・期間）は本調査では未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad>

### 49. 認証方法 > 登録キャンペーン

- **階層**: Entra ID > 認証方法 > 登録キャンペーン
- **英語表記**: Entra ID > Authentication methods > Registration campaign
- **機能内容**: サインイン時（MFA完了後）にパスキーまたはMicrosoft Authenticatorのセットアップを促す（ナッジする）キャンペーンの設定画面。対象ユーザー/グループ、スヌーズ（後で通知）の日数と回数制限を設定できる。
- **主な設定値と違い**: 状態: Microsoft managed（既定。Microsoft推奨設定で自動運用され、対象方法のパスキー化等が順次展開）／有効／無効。対象認証方法（Authenticatorまたはパスキー、同時は不可）、スヌーズ日数（0〜14日、既定1日）、スヌーズ回数制限（有効=3回で登録必須／無効=無期限延期可）、対象・除外ユーザー/グループ。
- **推奨される設定（想定）**: 有効のままより強い認証方法（パスキー/Authenticator）への登録を促進するのが良いと想定する（Microsoft managedの既定動作を活かす方向。SMS・音声からの移行手段としてLearnが位置付け）。
- **備考**: 設定はAuthentication Policy Administrator以上。ライセンス要件なし（MFA利用が前提）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-registration-campaign>

### 50. 認証方法 > 認証強度

- **階層**: Entra ID > 認証方法 > 認証強度
- **英語表記**: Entra ID > Authentication methods > Authentication strengths
- **機能内容**: 条件付きアクセス配下の「認証強度」と同一機能の管理画面。組み込み強度（多要素認証／パスワードレスMFA／フィッシング耐性MFA）の内容確認とカスタム強度の作成・管理を行う。
- **主な設定値と違い**: カスタム強度の作成（許可する認証方法の組み合わせ選択）。組み込み強度は変更不可。
- **推奨される設定（想定）**: 条件付きアクセス > 認証強度 の行と同じ（管理者・機微リソースにフィッシング耐性MFAが良いと想定する）。
- **備考**: 条件付きアクセス配下と重複掲載される同一機能
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths>

### 51. 認証方法 > 設定

- **階層**: Entra ID > 認証方法 > 設定
- **英語表記**: Entra ID > Authentication methods > Settings
- **機能内容**: 認証方法に関するテナント共通設定の画面。不審なアクティビティの報告（Report suspicious activity。ユーザーが身に覚えのないMFA要求を報告する機能）の有効化と対象を構成する。報告したユーザーはID Protectionで高リスクに設定される。
- **主な設定値と違い**: Report suspicious activity: Microsoft managed（現状は無効相当）／有効／無効、対象（全ユーザーまたはグループ）、レポートコード（カスタム音声ガイダンス利用時のみ。既定0）。
- **推奨される設定（想定）**: 有効化が良いと想定する（旧「不正アラート」の後継機能で、Microsoft managedのままでは無効のため明示的な有効化が必要とLearnに記載）。P2があればリスクベースCAポリシー、P1以下でも検出イベントから手動・自動対応が可能。
- **備考**: 本画面のその他の設定項目（システム資格情報プリファレンス等）の有無は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings>

### 52. 認証方法 > アクティビティ

- **階層**: Entra ID > 認証方法 > アクティビティ
- **英語表記**: Entra ID > Authentication methods > Activity
- **機能内容**: 認証方法の登録状況を可視化するレポート画面。ユーザーごとの登録済み方法・MFA対応可否・パスワードレス対応可否（登録の詳細）と、登録・リセットの成功/失敗イベントを確認できる。
- **主な設定値と違い**: 設定項目なし（表示・エクスポートのみ）
- **推奨される設定（想定）**: 登録キャンペーンや認証方法移行の前後で登録率を確認する用途での定期閲覧が良いと想定する（Learnがキャンペーン前の確認先として案内）。
- **備考**: 個別のLearnページ（howto-authentication-methods-activity）は本調査では未取得のため、必要ロール・ライセンスの詳細は未確認

### 53. パスワード リセット > プロパティ

- **階層**: Entra ID > パスワード リセット > プロパティ
- **英語表記**: Entra ID > Password reset > Properties
- **機能内容**: セルフサービスパスワードリセット（SSPR）の有効化範囲を設定する画面。なし／選択済み（1つのMicrosoft Entraグループ。入れ子対応）／すべて から選択する。
- **主な設定値と違い**: セルフサービスパスワードリセットが有効: なし（既定）／選択済み／すべて。管理センターから指定できるグループは1つのみ。
- **推奨される設定（想定）**: まず「選択済み」でテストグループに展開し、周知後に「すべて」へ拡大するのが良いと想定する（Learnのチュートリアル手順）。パスワードリセットにはP1以上が必要。
- **備考**: 設定はAuthentication Policy Administrator以上
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr>

### 54. パスワード リセット > 認証方法

- **階層**: Entra ID > パスワード リセット > 認証方法
- **英語表記**: Entra ID > Password reset > Authentication methods
- **機能内容**: SSPRでの本人確認に必要な方法数と利用可能な方法（モバイルアプリ通知／モバイルアプリコード／メール／携帯電話／会社電話／セキュリティの質問）を設定するレガシーポリシー画面。
- **主な設定値と違い**: リセットに必要な方法の数: 1または2。利用可能な方法の選択。携帯電話（Mobile phone）はSMSと音声通話の両方を許可する点に注意。
- **推奨される設定（想定）**: 必要な方法数は2が良いと想定する（Learnチュートリアルでも2を設定しセキュリティ向上と説明）。認証方法自体の管理は2025年9月30日以降レガシーポリシーでは不可のため、認証方法ポリシーへの移行が良いと想定する（Microsoft告知。方法数の設定は移行後もこの画面に残存）。
- **備考**: セキュリティの質問は現状この画面（レガシーSSPRポリシー）でのみ有効化可能
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods-manage>

### 55. パスワード リセット > 登録

- **階層**: Entra ID > パスワード リセット > 登録
- **英語表記**: Entra ID > Password reset > Registration
- **機能内容**: SSPR用の連絡情報登録をユーザーに要求する設定画面。サインイン時の登録要求と、登録情報の再確認間隔を設定する。
- **主な設定値と違い**: サインイン時にユーザーに登録を要求する: はい/いいえ。認証情報の再確認までの日数（既定180日。0で無効）。
- **推奨される設定（想定）**: 登録要求=はい、再確認180日の維持が良いと想定する（Learnチュートリアルの設定例。古い連絡先ではリセットできなくなるため定期再確認が重要と記載）。
- **備考**: 登録の割り込みは対話型セッションごとに1回のみ表示
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr>

### 56. パスワード リセット > 通知

- **階層**: Entra ID > パスワード リセット > 通知
- **英語表記**: Entra ID > Password reset > Notifications
- **機能内容**: SSPR実行時のメール通知を設定する画面。ユーザー本人への通知と、管理者アカウントのパスワードリセット時の全管理者への通知を制御する。
- **主な設定値と違い**: パスワードのリセット時にユーザーに通知する: はい/いいえ。他の管理者が自分のパスワードをリセットしたときにすべての管理者に通知する: はい/いいえ。
- **推奨される設定（想定）**: 両方「はい」が良いと想定する（Learnチュートリアルの設定例。特権アカウントのリセット検知の観点）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr>

### 57. パスワード リセット > カスタマイズ

- **階層**: Entra ID > パスワード リセット > カスタマイズ
- **英語表記**: Entra ID > Password reset > Customization
- **機能内容**: SSPR画面の「管理者に問い合わせる」リンクをカスタマイズする画面。ヘルプデスクのメールアドレスまたはURLを設定できる。
- **主な設定値と違い**: ヘルプデスクリンクのカスタマイズ: はい/いいえ。カスタムヘルプデスクの電子メールまたはURL。
- **推奨される設定（想定）**: 情報システム部門のヘルプデスク宛先の設定が良いと想定する（ユーザーが確実にサポートを得られるようにLearnが推奨）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr>

### 58. パスワード リセット > オンプレミスとの統合

- **階層**: Entra ID > パスワード リセット > オンプレミスとの統合
- **英語表記**: Entra ID > Password reset > On-premises integration
- **機能内容**: パスワードライトバック（クラウドでのパスワード変更をオンプレミスADへ書き戻す機能）に関する設定画面。Entra Connect SyncまたはCloud Syncでライトバックを構成した場合に意味を持つ。
- **主な設定値と違い**: オンプレミスADへのパスワード書き戻しの有効/無効、ロック解除のみの許可等。
- **推奨される設定（想定）**: ハイブリッド環境でSSPRを使う場合はライトバックの構成が前提となるため有効が良いと想定する（同期ユーザーのリセットに必須。状況依存）。
- **備考**: 本画面の項目名・詳細は構成手順ページを本調査で未取得のため未確認。ライトバックにはP1以上
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr>

### 59. パスワード リセット > 管理者ポリシー

- **階層**: Entra ID > パスワード リセット > 管理者ポリシー
- **英語表記**: Entra ID > Password reset > Administrator policy
- **機能内容**: 管理者ロール保持者向けのSSPRポリシー画面。管理者は既定でSSPRが有効であり、リセットには常に2つの認証方法が必要という一般ユーザーと異なるポリシーが適用される。
- **主な設定値と違い**: 管理者向けSSPRの有効/無効。
- **推奨される設定（想定）**: 既定（有効・2方法必須）の維持が良いと想定する（管理者アカウント保護のためのMicrosoftの既定動作）。
- **備考**: 画面上の正確な設定項目名は本調査では未確認（管理者リセットポリシーの差異はLearnのconcept-sspr-policyに記載）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr>

### 60. 多要素認証 > アカウント ロックアウト

- **階層**: Entra ID > 多要素認証 > アカウント ロックアウト
- **英語表記**: Entra ID > Multifactor authentication > Account lockout
- **機能内容**: レガシーMFAで連続して認証失敗した場合のアカウントロックアウト（拒否回数のしきい値、カウンターのリセット時間、ブロック期間）を設定していた画面。
- **主な設定値と違い**: MFA拒否回数のしきい値／拒否カウンターのリセットまでの分数／ブロック期間（分）。
- **推奨される設定（想定）**: 該当なし（現行での位置付けが不明のため。MFA不正試行対策としてはReport suspicious activityとリスクポリシーの利用が良いと想定する）。
- **呼び出し手順・表示条件**: レガシーMFA設定ページ群（ユーザーごとのMFA > サービス設定 経由等）
- **備考**: 2026年時点のLearn（howto-mfa-mfasettings）の現行機能一覧に本項目の記載がなく、存続・配置は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings>

### 61. 多要素認証 > ユーザーのブロック/ブロック解除

- **階層**: Entra ID > 多要素認証 > ユーザーのブロック/ブロック解除
- **英語表記**: Entra ID > Multifactor authentication > Block/unblock users
- **機能内容**: レガシーMFAで特定ユーザーのMFA要求をブロック/解除していた旧機能の画面。現在は廃止され、後継のReport suspicious activity（認証方法 > 設定）とID Protectionのリスク対応に置き換えられた。
- **主な設定値と違い**: 廃止済み（設定不可）
- **推奨される設定（想定）**: 後継のReport suspicious activityの有効化とリスクベースの対応が良いと想定する（Microsoftの置換案内）。
- **備考**: 2025年3月1日にレガシー機能として削除済みとLearnに記載
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings>

### 62. 多要素認証 > 不正アラート

- **階層**: Entra ID > 多要素認証 > 不正アラート
- **英語表記**: Entra ID > Multifactor authentication > Fraud alert
- **機能内容**: ユーザーが不正なMFA要求を報告できるようにする旧「不正アラート」機能の画面。現在は廃止され、Report suspicious activity（認証方法 > 設定）に置き換えられた。
- **主な設定値と違い**: 廃止済み（設定不可）
- **推奨される設定（想定）**: Report suspicious activityの有効化が良いと想定する（Microsoftの置換案内。報告ユーザーは高リスク扱いとなりリスクポリシーで自動対応可能）。
- **備考**: 2025年3月1日にレガシー機能として削除済みとLearnに記載
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings>

### 63. 多要素認証 > 通知

- **階層**: Entra ID > 多要素認証 > 通知
- **英語表記**: Entra ID > Multifactor authentication > Notifications
- **機能内容**: 不正アラート報告時に管理者へメール通知していた旧機能の画面。現在は廃止され、Report suspicious activityとID Protectionの通知（リスク検出アラート）に置き換えられた。
- **主な設定値と違い**: 廃止済み（設定不可）
- **推奨される設定（想定）**: ID保護の「リスク検出ユーザーのアラート」等での通知構成が良いと想定する（後継の通知経路）。
- **備考**: 2025年3月1日にレガシー機能として削除済みとLearnに記載
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings>

### 64. 多要素認証 > OATH トークン

- **階層**: Entra ID > 多要素認証 > OATH トークン
- **英語表記**: Entra ID > Multifactor authentication > OATH tokens
- **機能内容**: サードパーティ製OATH TOTPハードウェアトークン（SHA-1、30/60秒更新）をユーザーに割り当てる管理画面。UPN・シリアル番号・シークレットキー等を含むCSVをアップロードし、表示OTPの入力でトークンをアクティブ化する。
- **主な設定値と違い**: CSVアップロード（upn, serial number, secret key, time interval, manufacturer, model。ヘッダー行必須）、トークンのアクティブ化、エラーCSVのダウンロード。1ユーザーあたりトークン+認証アプリ合計5個まで。
- **推奨される設定（想定）**: 1トークンは1ユーザーのみに割り当てるのが良いと想定する（複数ユーザー割り当てはセキュリティリスクとして将来廃止とLearnに記載）。
- **備考**: ハードウェアOATHトークンはパブリックプレビュー扱いの記載あり。アップロード操作の記載ロールはGlobal Administrator
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings>

### 65. 多要素認証 > 電話のとおり呼び出しの設定

- **階層**: Entra ID > 多要素認証 > 電話のとおり呼び出しの設定
- **英語表記**: Entra ID > Multifactor authentication > Phone call settings
- **機能内容**: MFA音声通話の発信者番号（MFA caller ID。米国番号のみ）とカスタム音声ガイダンス（挨拶・案内メッセージ）を設定する画面。既定ではMicrosoftの標準番号・標準音声が使用される。
- **主な設定値と違い**: MFA発信者番号IDの設定（米国番号のみ）、カスタム音声（.wav/.mp3、1MB以下、20秒未満、種類・言語別に追加）。
- **推奨される設定（想定）**: カスタム音声は2026年2月28日に廃止予定（以後は標準音声に置換）とLearnに記載があるため、新規のカスタム音声依存は避けるのが良いと想定する。
- **備考**: 日本語UIでの正確な表記は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-mfasettings>

### 66. ID セキュア スコア

- **階層**: Entra ID > ID セキュア スコア
- **英語表記**: Entra ID > Identity Secure Score
- **機能内容**: テナントのID構成をMicrosoft推奨と比較した達成度をパーセンテージで示すダッシュボード。24時間ごとに再計算され、改善アクション（管理者MFA必須・レガシー認証ブロック・最小特権ロール利用等）と推移を確認できる。Microsoftセキュアスコアの「ID」カテゴリと同一内容。
- **主な設定値と違い**: 各改善アクションのステータス設定（対応予定／リスク受容／計画済み／サードパーティで解決／代替緩和策で解決。リスク受容は採点対象外になる）。
- **推奨される設定（想定）**: スコアの絶対値より重要度の高い推奨事項への対応を優先するのが良いと想定する（Learnに明記）。閲覧はGlobal Reader以上。
- **備考**: 無償・有償どちらでも利用可。一部推奨事項の実施には有償ライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-identity-secure-score>

### 67. カスタム セキュリティ属性

- **階層**: Entra ID > カスタム セキュリティ属性
- **英語表記**: Entra ID > Custom security attributes
- **機能内容**: ユーザーとエンタープライズアプリケーション（サービスプリンシパル）に付与できる組織独自のキーと値のペア（カスタムセキュリティ属性）を定義する画面。属性セット単位で管理を委任でき、Azure ABAC（属性ベースアクセス制御）の条件にも利用できる。
- **主な設定値と違い**: 属性セットの追加（名前・説明・最大属性数）、属性定義（データ型=Boolean/Integer/String、単一/複数値、自由形式/事前定義値、アクティブ/非アクティブ）。上限: 属性定義500/テナント、属性セット500、値50個/オブジェクト。
- **推奨される設定（想定）**: 機密性のある属性値の格納にはGraph拡張ではなくカスタムセキュリティ属性を使うのが良いと想定する（読み書きが専用ロールで制限されるためとLearnに記載）。属性セット単位での権限委任が良いと想定する。
- **備考**: Global Administratorでも既定では読み書き権限がなく、Attribute Definition Administrator／Attribute Assignment Administrator等の割り当てが必要。ライセンスは無償
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/custom-security-attributes-overview>

### 68. Custom Branding

- **階層**: Entra ID > Custom Branding
- **機能内容**: サインイン画面の企業ブランド設定画面（旧: 会社のブランド化）。背景画像・背景色・ファビコン・バナーロゴ・ヘッダー/フッター・サインインページ文言・ユーザー名ヒント・レイアウトテンプレートを既定エクスペリエンスとして構成し、ブラウザー言語別の上書きも作成できる。
- **主な設定値と違い**: 基本（ファビコン32x32px/5KB、背景1920x1080px/300KB、背景色）、レイアウト（全画面/部分画面、ヘッダー・フッター表示）、フッター（プライバシー/利用条件リンク）、サインインフォーム（バナーロゴ、四角ロゴ明/暗、ユーザー名ヒント、ページ文言1024文字・簡易書式対応、SSPRリンク表示）、言語別ブランド追加。カスタムCSSは2026-01-05以降の新規テナントで利用不可・段階的廃止予定。
- **推奨される設定（想定）**: 自組織ロゴ・文言の設定によりユーザーが正規サインイン画面を識別しやすくするのが良いと想定する（一般的なフィッシング対策観点）。外部URLはクリック不可となる点に留意。
- **備考**: 日本語UI表記は未確認。P1/P2、M365 Business Standard、SharePoint (Plan 1)のいずれかが必要。最小ロールはOrganizational Branding Administrator
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding>

### 69. Entra Connect > Connect Sync

- **階層**: Entra ID > Entra Connect > Connect Sync
- **英語表記**: Entra ID > Entra Connect > Connect sync
- **機能内容**: オンプレミスADとEntra IDを同期するMicrosoft Entra Connect Sync（オンプレ常駐アプリ）の状態確認画面。パスワードハッシュ同期・パススルー認証・フェデレーション統合・オブジェクト同期の機能を持ち、構成自体はオンプレ側のウィザードで行う。
- **主な設定値と違い**: ポータル側は同期状態・機能の確認が中心（設定はオンプレのConnectウィザード側）。
- **推奨される設定（想定）**: 新規・移行検討時はCloud Syncを優先的に検討するのが良いと想定する（MicrosoftがCloud Syncを将来方向と位置付け、V1は2022年に廃止済み）。
- **備考**: インストーラー(msi)入手導線がこの画面にある旨は依頼元情報で、本調査では未確認。Connect Sync自体は無償
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect>

### 70. Entra Connect > クラウド同期

- **階層**: Entra ID > Entra Connect > クラウド同期
- **英語表記**: Entra ID > Entra Connect > Cloud sync
- **機能内容**: 軽量な省ノウハウ型のハイブリッド同期サービスMicrosoft Entra Cloud Syncの構成画面。オンプレにはプロビジョニングエージェントのみを配置し、構成・スケジュール・監視はすべてクラウド側で行う。切断されたマルチフォレストや複数エージェントによる自動フェールオーバーに対応する。
- **主な設定値と違い**: 同期構成の作成（対象OU/グループのスコープ、属性マッピング、約2分間隔の同期）、エージェントの追加（自動更新）、ADへのグループ書き戻し等の高度シナリオ。
- **推奨される設定（想定）**: 新規のハイブリッド構成ではCloud Syncを第一候補として検討するのが良いと想定する（MicrosoftがConnect Syncの後継・戦略方向と明記。機能差は比較表で要確認）。
- **備考**: 利用は無償。21Vianet(中国)クラウドではオンプレSSPR連携未対応
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync>

### 71. Entra Connect > Microsoft Entra Connect Health

- **階層**: Entra ID > Entra Connect > Microsoft Entra Connect Health
- **機能内容**: オンプレミスID基盤（AD FS／Connect Sync／AD DS）の正常性を監視するConnect Healthのポータル画面。各サーバーにエージェントを導入し、アラート・パフォーマンス・使用状況分析（AD FSのサインイン失敗レポート、エクストラネットロックアウト傾向等）を一元表示する。
- **主な設定値と違い**: エージェントのダウンロード・登録、アラートのメール通知設定。
- **推奨される設定（想定）**: AD FS等のオンプレ認証基盤が残る間は導入して障害・攻撃兆候を監視するのが良いと想定する（Learnがベストプラクティスとして記載）。
- **備考**: P1以上が必要。Connect Health for SyncはConnect Sync V2必須
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect>

### 72. 監視と正常性 > サインイン ログ

- **階層**: Entra ID > 監視と正常性 > サインイン ログ
- **英語表記**: Entra ID > Monitoring & health > Sign-in logs
- **機能内容**: テナントへの全サインインを記録するアクティビティログの閲覧画面。対話型ユーザー／非対話型ユーザー／サービスプリンシパル／マネージドIDの4種類のログと、エージェント関連のアクティビティログを確認できる。エントリはシステム生成で変更・削除不可。
- **主な設定値と違い**: 設定項目なし（フィルター・列調整・エクスポートのみ）。長期保全は診断設定で外部送信。
- **推奨される設定（想定）**: 失敗パターン・条件付きアクセス適用結果の定期確認と、保持期間を超える保全が必要な場合の診断設定によるLog Analytics等への送信が良いと想定する（Microsoftの案内）。
- **備考**: 閲覧はReports Reader以上。既定の保持期間（ライセンス別、P1/P2=30日等）は本調査では当該ページ未取得のため未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins>

### 73. 監視と正常性 > 監査ログ

- **階層**: Entra ID > 監視と正常性 > 監査ログ
- **英語表記**: Entra ID > Monitoring & health > Audit logs
- **機能内容**: ユーザー・グループ・アプリ・ライセンス等、テナントに加えられたすべての変更を記録する監査ログの閲覧画面。Directoryタブに加え、カスタムセキュリティ属性専用のCustom Securityタブがある。変更前後の値も確認できる。
- **主な設定値と違い**: 設定項目なし（フィルター: サービス／カテゴリ／アクティビティ／日付範囲等、エクスポートのみ）
- **推奨される設定（想定）**: 重要な構成変更（CrossTenantAccessSettings、ロール割り当て等）の定期レビューと、長期保全が必要な場合の診断設定による外部送信が良いと想定する（一般的な監査観点）。
- **備考**: Custom SecurityタブはAttribute Log Administrator/Readerロールが必要。既定保持期間の詳細は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs>

### 74. 監視と正常性 > プロビジョニング ログ

- **階層**: Entra ID > 監視と正常性 > プロビジョニング ログ
- **英語表記**: Entra ID > Monitoring & health > Provisioning logs
- **機能内容**: プロビジョニングサービスによるアクティビティ（Workdayからのユーザー取り込み、ServiceNowへのグループ作成等）を記録するログの閲覧画面。各イベントのステップ、トラブルシューティング推奨、変更されたプロパティ、概要を確認できる。
- **主な設定値と違い**: 設定項目なし（フィルター・詳細表示のみ）。ステータスは成功/失敗/スキップ/警告、アクションはCreate/Update/Delete/Disable等。
- **推奨される設定（想定）**: アプリ・HRプロビジョニング利用時は失敗・スキップの定期確認が良いと想定する（Learnのトラブルシューティング用途）。分析にはLog Analytics連携とProvisioning Analysis/Insightsワークブックが利用可能。
- **備考**: P1以上とされるが、当該ページ取得範囲ではライセンス記載を未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-provisioning-logs>

### 75. 監視と正常性 > 正常性

- **階層**: Entra ID > 監視と正常性 > 正常性
- **英語表記**: Entra ID > Monitoring & health > Health
- **機能内容**: テナントの正常性を可視化するMicrosoft Entra Healthの画面。シナリオ監視（MFA必須サインイン、準拠/マネージドデバイス要求サインイン、SAML認証、CAブロックポリシー等のシグナルを15分間隔で集計）と、月次のSLA達成率（コア認証可用性）を表示する。
- **主な設定値と違い**: アラートのメール通知先設定（異常検知サービスがテナント固有のパターンから逸脱を検知すると通知）。
- **推奨される設定（想定）**: 主要シナリオのシグナルとアラート通知を構成し、認証障害の早期検知に使うのが良いと想定する（Microsoftの案内）。
- **備考**: シナリオ監視とアラートはプレビュー段階とLearnに記載。閲覧はReports Reader以上。ライセンス要件（P1以上とされる）は本調査では未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-microsoft-entra-health>

### 76. 監視と正常性 > 診断設定

- **階層**: Entra ID > 監視と正常性 > 診断設定
- **英語表記**: Entra ID > Monitoring & health > Diagnostic settings
- **機能内容**: Entra IDのアクティビティログをLog Analyticsワークスペース・ストレージアカウント・イベントハブ（およびAzure Native ISVサービス）へ送信する診断設定の管理画面。複数の設定を作成し宛先を使い分けられる。カスタムセキュリティ属性ログ用の設定は別タブ。
- **主な設定値と違い**: 送信するログカテゴリの選択（AuditLogs、SignInLogs、NonInteractiveUserSignInLogs、ServicePrincipalSignInLogs、ManagedIdentitySignInLogs、ProvisioningLogs、RiskyUsers等）、宛先（事前作成が必要）。
- **推奨される設定（想定）**: 既定保持期間を超える監査要件がある場合、Log Analyticsまたはストレージへの送信構成が良いと想定する（Microsoftの案内）。カスタムセキュリティ属性ログは通常の監査ログと分離して保管する推奨がLearnに記載。
- **備考**: 構成はSecurity Administrator以上（属性ログはAttribute Log Administrator）。Azureサブスクリプションが必要。反映まで最大3日
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-configure-diagnostic-settings>

### 77. 監視と正常性 > Log Analytics

- **階層**: Entra ID > 監視と正常性 > Log Analytics
- **英語表記**: Entra ID > Monitoring & health > Log Analytics
- **機能内容**: 診断設定でLog Analyticsワークスペースへ送信したEntraログをKQLクエリで検索・分析する画面。サインイン失敗の傾向分析やアラートルール作成の基盤となる。
- **主な設定値と違い**: 設定項目なし（クエリ実行・保存が中心）。前提: ワークスペース作成と診断設定によるログ送信、ワークスペースへのアクセス権。
- **推奨される設定（想定）**: SIEM連携やカスタムレポートが必要な場合の分析基盤として構成するのが良いと想定する（Microsoftの案内。状況依存）。
- **備考**: Azure Monitor連携構成後に利用可能。本画面単体のLearnページは未取得のため表示詳細は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-configure-diagnostic-settings>

### 78. 監視と正常性 > ブック

- **階層**: Entra ID > 監視と正常性 > ブック
- **英語表記**: Entra ID > Monitoring & health > Workbooks
- **機能内容**: Entra ID向けAzure Monitorワークブックの利用・作成画面。サインイン分析や条件付きアクセスの分析情報等の公開テンプレートを使うか、空のワークブックからKQLベースの可視化レポートを作成できる。
- **主な設定値と違い**: テンプレートからの作成・編集・保存（保存先のサブスクリプション/リソースグループ/場所の指定）、独自テンプレート化。
- **推奨される設定（想定）**: まず公開テンプレート（条件付きアクセスの分析情報等）の活用が良いと想定する（Learnがテンプレート利用を出発点として案内）。
- **備考**: 前提: P1以上、Log Analyticsワークスペースとアクセス権、Azure Monitor側ロール（Monitoring Reader等）とEntra側ロール（Reports Reader以上）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-use-workbooks>

### 79. 監視と正常性 > 使用状況と分析情報

- **階層**: Entra ID > 監視と正常性 > 使用状況と分析情報
- **英語表記**: Entra ID > Monitoring & health > Usage & insights
- **機能内容**: アプリケーション単位のサインイン・利用状況レポート群の画面。Microsoft Entraアプリケーションアクティビティ（プレビュー）、AD FSアプリケーションアクティビティ、認証方法のアクティビティ、サービスプリンシパルサインイン、アプリケーション資格情報アクティビティ等を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・エクスポートのみ）
- **推奨される設定（想定）**: 利用の少ないアプリやAD FS依存アプリの把握・整理に定期活用するのが良いと想定する（移行計画等の一般的用途）。
- **備考**: 一部レポートはプレビュー。ライセンス要件（P1以上とされる）は本調査では未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins>

### 80. テナント ガバナンス > 概要

- **階層**: Entra ID > テナント ガバナンス > 概要
- **英語表記**: Entra ID > Tenant governance > Overview
- **機能内容**: 2026年3月にプレビュー公開されたマルチテナント統治の新セクション。関連テナントの発見、テナント統治関係(governing/governed)の確立、アドオンテナント作成、構成のベースライン監視をEntra管理センターから行う。2026年8月にGA化の発表がある。
- **主な設定値と違い**: テナント統治関係の要求/承認、GDAP経由のアクセス制御、アドオンテナントの作成許可などを構成する。関係を確立すると統治側テナント管理者に被統治テナントへの管理権限が付与されるため影響が大きい。
- **推奨される設定（想定）**: 単一テナント運用であれば当面は関与不要だが、検証用テナント等を持つ場合は統治関係の設計を検討するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「Tenant governance」。調査済みリストに存在しない新設ノード。表示にはプレビュー機能のロールアウト状況が影響する可能性がある。
- **備考**: 日本語表記未確認。2026年3月プレビュー→GA発表あり(正確なGA時期は未確認)。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/overview>

### 81. テナント ガバナンス > 関連テナント

- **階層**: Entra ID > テナント ガバナンス > 関連テナント
- **英語表記**: Entra ID > Tenant governance > Related tenants
- **機能内容**: B2Bアクティビティ・マルチテナントアプリ・課金情報の共有などのシグナルから、自テナントに関連する他テナントを発見する機能(プレビュー)。発見したテナントに対し統治関係の要求や潜在リスクの検疫(quarantine)判断に利用する。
- **主な設定値と違い**: 関連テナント検出の有効化(アクティブ化)が必要。検出結果に対して統治関係の要求/検疫などのアクションを選択できる。
- **推奨される設定（想定）**: 野良テナント(シャドーテナント)の把握手段として、まず検出のみ有効化して棚卸しに使うのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「Tenant governance」>「Related tenants」で機能をアクティブ化。
- **備考**: 日本語表記未確認。プレビュー。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/overview>

### 82. テナント ガバナンス > 構成管理

- **階層**: Entra ID > テナント ガバナンス > 構成管理
- **英語表記**: Entra ID > Tenant governance > Configuration management
- **機能内容**: Defender/Entra/Exchange Online/Intune/Purview/Teamsの各サービス設定について「あるべき状態(ベースライン)」をモニターとして定義し、実際の設定とのドリフト(乖離)を継続監視するプレビュー機能。監視結果とドリフト詳細のレポートを参照できる。APIは先行してGA済み。
- **主な設定値と違い**: モニターの作成/更新、監視対象リソース種別毎のMicrosoft Graphアプリ許可またはEntraロールの付与(Configuration management permissions)を構成する。許可を付与した範囲のみ監視される。
- **推奨される設定（想定）**: セキュリティ設定の勝手な変更検知に有用なため、条件付きアクセス等の重要設定からベースライン化を試すのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「Tenant governance」>「Configuration management」(権限設定は「Configuration management permissions」)。
- **備考**: 日本語表記未確認。ポータル体験はプレビュー(2026年3月開始)。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/tenant-governance/configuration-management>

### 83. 課金 > ライセンス使用状況

- **階層**: Entra ID > 課金 > ライセンス使用状況
- **英語表記**: Entra ID > Billing > License usage
- **機能内容**: 2026年5月GAの新ページ。Entra ID P1/P2/Suite等の保有ライセンス数と、条件付きアクセス利用ユーザー数(P1指標)・リスクベース条件付きアクセス利用ユーザー数(P2指標)などの機能使用状況をマッピング表示する。過去6か月の利用傾向やライセンス超過(Usage Spike)も確認できる。
- **主な設定値と違い**: 設定項目はなくレポート参照のみ。「Entra ID」タブ(P1指標)と「ID Protection」タブ(P2指標)、Active users/Guest usersの切替がある。データ反映に最大3日かかる。
- **推奨される設定（想定）**: ライセンス棚卸しと超過利用リスクの把握のため、定期的(月次程度)に確認するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「課金」>「ライセンス」を開き「License usage」を選択。直リンク: https://entra.microsoft.com/#view/Microsoft_AAD_IAM/LicensesMenuBlade/~/LicenseUtilization 。最小ロールはレポート閲覧者(Reports Reader)。
- **備考**: 日本語表記未確認。有償Entraライセンス保有テナント・パブリッククラウドのみ。調査済みリストの「課金>ライセンス」の配下ページとして漏れ。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/concept-license-usage-insights>

### 84. 設定 > ドメイン名 (カスタム ドメイン名)

- **階層**: Entra ID > 設定 > ドメイン名 (カスタム ドメイン名)
- **英語表記**: Entra ID > Settings > Domain names
- **機能内容**: テナントにカスタムドメイン(会社の独自ドメイン)を追加・検証・管理する基幹ページ。UPNサフィックスやフェデレーション設定の前提となる。調査済みリストに存在しない重要項目。
- **主な設定値と違い**: ドメインの追加(TXT/MXレコードによる所有検証)、プライマリドメインの変更、マネージド/フェデレーテッドの状態確認、未使用ドメインの削除ができる。検証済みドメインの削除は利用中オブジェクトがあると不可。
- **推奨される設定（想定）**: ドメイン追加・削除はメールやサインインに広範な影響があるため、DNS管理者と連携し計画的に行うのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」配下の「設定(Settings)」ノード>「ドメイン名」。見当たらない場合は管理センター上部の検索で「ドメイン名(Domain names)」を検索。Azureポータルでは「Microsoft Entra ID > カスタム ドメイン名」。
- **備考**: 左ペイン上の表示位置(設定ノード配下か否か)は改版で変わる可能性があり画面での確認を推奨。日本語UI名は「カスタム ドメイン名」表記の版あり。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/users/domains-manage>

### 85. 設定 > モビリティ (MDM および MAM)

- **階層**: Entra ID > 設定 > モビリティ (MDM および MAM)
- **英語表記**: Entra ID > Settings > Mobility (MDM and MAM)
- **機能内容**: Microsoft IntuneなどのMDM/MAMプロバイダーとEntra IDの連携(自動登録)を構成するページ。Entra参加/登録時のIntune自動エンロールのスコープをここで制御する。調査済みリストに存在しない。
- **主な設定値と違い**: プロバイダー(Microsoft Intune、Intune Enrollment等)毎にMDMユーザースコープ/MAMユーザースコープを「なし/一部(グループ指定)/すべて」から選択する。「なし」では自動登録されず、「一部」は指定グループのみ、「すべて」は全ユーザーが対象になる。
- **推奨される設定（想定）**: 非MS製MDMを併用する環境では意図しない自動登録を避けるため、スコープ設定を現行のデバイス管理方針と突き合わせて確認するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」配下の「設定(Settings)」ノード>「モビリティ (MDM および MAM)」。見当たらない場合は上部検索で「Mobility」を検索。Azureポータルでは「Microsoft Entra ID > モビリティ (MDM と MAM)」。
- **備考**: 日本語表記の助詞(および/と)は版により揺れがあり画面での確認を推奨。
- **参考URL**: <https://learn.microsoft.com/en-us/windows/client-management/azure-active-directory-integration-with-mdm>

### 86. デバイス > Enterprise State Roaming

- **階層**: Entra ID > デバイス > Enterprise State Roaming
- **英語表記**: Entra ID > Devices > Enterprise State Roaming
- **機能内容**: Windowsの設定・アプリデータをユーザー単位でクラウド同期させる機能の有効化ページ。デバイスブレードの配下にあるが調査済みリストから漏れている。Entra ID P1以上が必要。
- **主な設定値と違い**: 「ユーザーが設定とアプリデータをデバイス間で同期できる」を「なし/一部(グループ指定)/すべて」から選択する。「一部」では指定グループのみ同期が有効になる。
- **推奨される設定（想定）**: 情報漏えい懸念がある業務端末では対象範囲を限定するか無効のままとし、有効化する場合は対象グループを絞るのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「デバイス」を開き、デバイスブレード内左メニューの「Enterprise State Roaming」を選択。
- **備考**: 英語名のままのUI表記。Windows 11ではWindowsバックアップ機能への移行が進んでいる点に留意。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/devices/enterprise-state-roaming-enable>

### 87. デバイス > ローカル管理者パスワードの回復

- **階層**: Entra ID > デバイス > ローカル管理者パスワードの回復
- **英語表記**: Entra ID > Devices > Local administrator password recovery
- **機能内容**: Windows LAPS(ローカル管理者パスワードソリューション)でEntra IDに格納されたデバイスのローカル管理者パスワードを検索・表示・コピーするページ。BitLockerキーと並ぶ重要な回復情報だが調査済みリストから漏れている。
- **主な設定値と違い**: 本ページは参照専用。前提として「デバイス>デバイスの設定」で「ローカル管理者パスワードソリューション(LAPS)の有効化」をはいにし、Intune等でクライアント側ポリシーを構成する必要がある。パスワード閲覧にはmicrosoft.directory/deviceLocalCredentials/password/read権限(Cloud Device Administrator等)が必要。
- **推奨される設定（想定）**: 閲覧できるロールを最小限に絞り、パスワード表示操作が監査ログに残る運用を整えるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「デバイス」>デバイスブレード内左メニューの「ローカル管理者パスワードの回復(Local administrator password recovery)」。有効化トグル自体は「デバイスの設定」内。
- **備考**: 日本語表記未確認(「ローカル管理者パスワード回復」等の揺れの可能性)。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/devices/howto-manage-local-admin-passwords>

### 88. デバイス > 削除されたデバイス

- **階層**: Entra ID > デバイス > 削除されたデバイス
- **英語表記**: Entra ID > Devices > Deleted devices
- **機能内容**: 2026年5月プレビューのデバイスソフト削除機能に伴うビュー。デバイスオブジェクトを完全削除せず回復可能な状態に移し、保持期間内であればデバイスIDや関連セキュリティ成果物を保った復元ができる。Entra参加/登録/ハイブリッド参加デバイスに対応。
- **主な設定値と違い**: ソフト削除されたデバイスの一覧参照と復元/完全削除の操作。保持期間は定義された期間(ユーザーの30日と同様の枠組みと案内されているが、正確な日数は画面で要確認)。
- **推奨される設定（想定）**: 誤削除リスク低減に有効なため、プレビュー表示が確認でき次第、デバイス棚卸し手順に復元手順を追記するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「デバイス」ブレード内(ロールアウト後に「Deleted devices」ビューが追加される想定)。表示されない場合はプレビュー未展開の可能性。
- **備考**: 日本語表記未確認。プレビュー段階のため画面上の名称・位置は変わる可能性あり。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/whats-new>

### 89. 外部 ID > クロステナント同期

- **階層**: Entra ID > 外部 ID > クロステナント同期
- **英語表記**: Entra ID > External Identities > Cross-tenant synchronization
- **機能内容**: マルチテナント組織間でユーザーを自動プロビジョニングする構成ページ。ソーステナント側で構成を作成し、ターゲットテナントへB2Bユーザーとして同期する。2026年にはセキュリティグループの同期もプレビュー→GAとなった。調査済みリストの外部ID配下から漏れている。
- **主な設定値と違い**: 構成(Configuration)の新規作成、属性マッピング、スコープ(割り当てユーザー/グループ)、プロビジョニング状態の監視を設定する。受け入れ側は「テナント間アクセス設定」で同期の許可(ユーザー/グループ)を有効にする必要がある。グループ同期はEntra ID Governanceライセンスが必要。
- **推奨される設定（想定）**: グループ会社連携がある場合のみ関係する機能のため、現時点では存在の把握に留めるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「外部 ID」>「クロステナント同期(Cross-tenant synchronization)」。受け入れ設定は「外部 ID」>「テナント間アクセス設定」の「テナント間同期」タブ。
- **備考**: 構成には少なくともハイブリッドID管理者ロールが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-configure>

### 90. 外部 ID > ユーザー フロー

- **階層**: Entra ID > 外部 ID > ユーザー フロー
- **英語表記**: Entra ID > External Identities > User flows
- **機能内容**: External ID外部テナント(顧客向けCIAM)でのみ表示されるサインアップ/サインイン体験の構成ページ。ワークフォーステナントの左ペインには通常表示されないため、テナント種別によって現れる項目として記録する。
- **主な設定値と違い**: サインアップ時に収集する属性、IDプロバイダー(メール+パスワード/ワンタイムパスコード/ソーシャルID)、言語カスタマイズ等をフロー単位で設定し、アプリに関連付ける。
- **推奨される設定（想定）**: ワークフォーステナント運用では対象外のため対応不要と考える。外部テナントを新設する場合にのみ設計対象とするのが良いと想定する。
- **呼び出し手順・表示条件**: External ID外部テナントに切り替えた状態で「Entra ID」(External ID)>「外部 ID」>「ユーザー フロー」。テナント切替は右上ディレクトリ切替または「テナントの管理」から行う。
- **備考**: 外部テナント専用(テナント種別依存で表示される項目)。日本語表記は外部テナントUIで要確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/external-id/customers/overview-customers-ciam>

### 91. エンタープライズ アプリケーション > カスタム認証拡張機能

- **階層**: Entra ID > エンタープライズ アプリケーション > カスタム認証拡張機能
- **英語表記**: Entra ID > Enterprise apps > Custom authentication extensions
- **機能内容**: トークン発行開始(TokenIssuanceStart)などの認証イベントで外部REST API(Azure Functions等)を呼び出し、クレームの拡張などの独自ロジックを差し込む構成ページ。エンタープライズアプリケーションブレードの配下にあるが調査済みリストから漏れている。
- **主な設定値と違い**: 拡張機能の作成(イベント種別、エンドポイントURL、API認証用アプリ登録)、対象アプリへの割り当てを設定する。作成にはアプリケーション管理者および認証管理者以上が必要。
- **推奨される設定（想定）**: 外部APIに認証フローが依存する構成のため、利用する場合は可用性とセキュリティレビューを実施した上で導入するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「エンタープライズ アプリケーション」>ブレード内左メニューの「カスタム認証拡張機能(Custom authentication extensions)」。
- **備考**: 日本語表記未確認。External ID外部テナントでは外部ID配下に同名機能あり。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity-platform/custom-extension-overview>

### 92. エンタープライズ アプリケーション > アプリ起動ツール (コレクション)

- **階層**: Entra ID > エンタープライズ アプリケーション > アプリ起動ツール (コレクション)
- **英語表記**: Entra ID > Enterprise apps > App launchers (Collections)
- **機能内容**: マイアプリ(myapps.microsoft.com)ポータルに表示するアプリのコレクション(グループ化されたタイル集合)を作成・管理するページ。利用者への自然な導線設計に関わる機能だが調査済みリストから漏れている。
- **主な設定値と違い**: コレクションの新規作成(名前・説明・アイコン)、含めるアプリ、割り当てるユーザー/グループ、表示順を設定する。マイアプリ側の設定(プレビュー機能等)も同じ「アプリ起動ツール>設定」配下にある。
- **推奨される設定（想定）**: 全社導入時の入口整備としてコレクションで業務別にアプリを束ねる構成が良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「エンタープライズ アプリケーション」>ブレード内左メニューの「アプリ起動ツール(App launchers)」>「コレクション(Collections)」。
- **備考**: 日本語表記未確認(「アプリ起動ツール」「コレクション」の訳は要画面確認)。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/access-panel-collections>

### 93. グループ > 有効期限

- **階層**: Entra ID > グループ > 有効期限
- **英語表記**: Entra ID > Groups > Expiration
- **機能内容**: Microsoft 365グループの有効期限(自動失効と所有者による更新)を構成するページ。グループブレード内のサブメニューにあり、調査済みリストの「グループ設定」とは別ページのため漏れとして記録する。
- **主な設定値と違い**: グループの有効期間(180日/365日/カスタム)、所有者への通知メール、適用範囲(なし/一部のM365グループ/すべて)を設定する。「なし」では失効せず、「一部」は指定グループのみ、「すべて」で全M365グループが対象。期限切れグループは30日間は復元可能。
- **推奨される設定（想定）**: 放置グループの削減に有効だが誤失効の影響もあるため、まず一部グループで試行するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「グループ」>グループブレード内左メニュー「設定」セクションの「有効期限(Expiration)」。
- **備考**: 有効期限機能の利用にはEntra ID P1が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/users/groups-lifecycle>

### 94. グループ > 名前付けポリシー

- **階層**: Entra ID > グループ > 名前付けポリシー
- **英語表記**: Entra ID > Groups > Naming policy
- **機能内容**: Microsoft 365グループの名前に接頭辞/接尾辞を強制し、禁止ワードを設定するページ。グループブレード内のサブメニューで、調査済みリストの「グループ設定」とは別ページのため漏れとして記録する。
- **主な設定値と違い**: ブロックする単語の一覧(CSVアップロード)、接頭辞・接尾辞(固定文字列またはユーザー属性)を設定する。管理者ロールの一部はポリシー適用除外となる。
- **推奨される設定（想定）**: 部署名接頭辞などの命名規則を敷くと棚卸しが容易になるため、グループ乱立が課題になった段階で導入を検討するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「グループ」>グループブレード内左メニュー「設定」セクションの「名前付けポリシー(Naming policy)」。
- **備考**: 名前付けポリシーの利用にはEntra ID P1が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/users/groups-naming-policy>

### 95. 認証方法 > パスキー プロファイル

- **階層**: Entra ID > 認証方法 > パスキー プロファイル
- **英語表記**: Entra ID > Authentication methods > Passkey profiles
- **機能内容**: 2026年3月GAのパスキー(FIDO2)プロファイル管理。許可するパスキー種別(デバイスバインド/同期)、構成証明要件、AAGUID制限などをプロファイル単位で定義し、ユーザーグループ別に適用できる。テナント上限は3から10プロファイルに拡大。左ペイン項目ではなくポリシー画面内の設定のため漏れやすい。
- **主な設定値と違い**: プロファイル毎に対象グループ、許可パスキー種別、構成証明の強制、キー制限(許可/ブロックAAGUID)を設定する。既存のFIDO2設定は既定プロファイルに自動移行される。Windows Helloをパスキープロバイダーとして許可する設定(プレビュー)もプロファイルで制御する。
- **推奨される設定（想定）**: 管理者と一般ユーザーで要件を分けられるため、管理者向けに構成証明必須の厳格プロファイルを分離する設計が良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「Entra ID」>「認証方法」>「ポリシー」>「パスキー (FIDO2)」を開き、プロファイル(Passkey profiles)タブで追加・編集する。左ペインには表示されない画面内項目。
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2>

### 96. Agent identities > エージェント レジストリ

- **階層**: Entra ID > Agent identities > エージェント レジストリ
- **英語表記**: Entra ID > Agent identities > Agent registry
- **機能内容**: AIエージェントのインベントリを一覧するブレードとしてEntra管理センターに存在したが、2026年5月1日に廃止された(Agent 365への統合)。網羅性監査上は「かつて存在し現在は廃止」の項目として記録する。エージェントのインベントリは現在Microsoft 365管理センターのAll agentsビューで参照する。
- **主な設定値と違い**: 現在は設定不可(廃止済み)。旧レジストリのGraph APIも非推奨化され、Agent 365ベースの新APIへ再登録が必要になる予定と案内されている。
- **推奨される設定（想定）**: エージェント一覧の確認はMicrosoft 365管理センター側の手順に読み替えるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: 廃止前は「Entra ID」>「Agent identities」配下のブレード。現在はMicrosoft 365管理センター(admin.microsoft.com)のAll agentsビューへ移行。
- **備考**: 2026年5月1日廃止。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/agent-id/agent-registry-convergence>

### 97. Agent identities > エージェント コレクション

- **階層**: Entra ID > Agent identities > エージェント コレクション
- **英語表記**: Entra ID > Agent identities > Agent collections
- **機能内容**: エージェントをグループ化して管理するブレードとしてEntra管理センターに存在したが、エージェントレジストリと同時に2026年5月1日に廃止された。管理機能はAgent 365(Microsoft 365管理センター)に集約されている。
- **主な設定値と違い**: 現在は設定不可(廃止済み)。エージェントのアクセス制御・ガバナンス機能自体はAgent IDとAgent 365経由で引き続き利用可能。
- **推奨される設定（想定）**: 監査資料では廃止済みメニューである旨を明記し、現行手順はAgent 365側で整理するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: 廃止前は「Entra ID」>「Agent identities」配下のブレード。現在はMicrosoft 365管理センターのAgent 365で代替。
- **備考**: 2026年5月1日廃止。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/agent-id/agent-registry-convergence>

---

## ID 保護（ID Protection）

### 98. ダッシュボード

- **階層**: ID 保護 > ダッシュボード
- **英語表記**: ID Protection > Dashboard
- **機能内容**: Microsoft Entra ID Protectionのトップ画面。リスク検出・危険なユーザー/サインインのサマリー、攻撃の概況を表示し、レガシーのユーザーリスク/サインインリスクポリシー、MFA登録ポリシー、通知設定（リスク検出アラート・毎週のダイジェスト）への入口を兼ねる。
- **主な設定値と違い**: 設定項目なし（表示と各設定への導線が中心）
- **推奨される設定（想定）**: 定期的にリスク状況を確認し、検出への対応（リスクベースCAポリシーまたは手動修復）につなげるのが良いと想定する（Microsoftの案内）。
- **備考**: フル機能はP2/Entra Suite。閲覧ロールはSecurity Reader以上（操作はSecurity Operator/Administrator）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>

### 99. 危険なアクティビティ > 危険なユーザー

- **階層**: ID 保護 > 危険なアクティビティ > 危険なユーザー
- **英語表記**: ID Protection > Risky activities > Risky users
- **機能内容**: リスクありと判定されたユーザーの一覧・調査画面。ユーザーごとのリスクレベル・リスク履歴を確認し、パスワードリセット、侵害の確認、リスクの無視（安全の確認）等の対応を行う。
- **主な設定値と違い**: 設定項目なし（調査・対応操作のみ。リスク状態フィルターにRemediated追加で自動修復済みも確認可能）
- **推奨される設定（想定）**: 高リスクユーザーは即時調査し、P2があればユーザーリスクポリシー（高リスクで安全なパスワード変更要求）による自動修復が良いと想定する（Microsoft推奨）。
- **備考**: Free/P1では中・高リスクのユーザーのみの限定表示（詳細ドロワー・履歴なし）。フル表示はP2
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>

### 100. 危険なアクティビティ > 危険なワークロード ID

- **階層**: ID 保護 > 危険なアクティビティ > 危険なワークロード ID
- **英語表記**: ID Protection > Risky activities > Risky workload identities
- **機能内容**: リスクありと判定されたワークロードID（サービスプリンシパル等）の一覧・調査画面。漏えいした資格情報や異常なサインインパターン等の検出結果を確認し、無効化等の対応につなげる。
- **主な設定値と違い**: 設定項目なし（調査・対応操作のみ）
- **推奨される設定（想定）**: 検出時は資格情報のローテーションや無効化を速やかに行うのが良いと想定する（一般的なインシデント対応観点）。ワークロードID向け条件付きアクセスとの併用は状況依存。
- **備考**: 表示にはWorkload Identities Premiumライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>

### 101. 危険なアクティビティ > 危険なサインイン

- **階層**: ID 保護 > 危険なアクティビティ > 危険なサインイン
- **英語表記**: ID Protection > Risky activities > Risky sign-ins
- **機能内容**: 1つ以上のリスク検出を伴うサインインの一覧・調査画面。匿名IP、パスワードスプレー等のリアルタイム/オフライン検出に基づくサインインリスクを確認し、安全の確認／侵害の確認を行う。
- **主な設定値と違い**: 設定項目なし（調査・対応操作のみ）
- **推奨される設定（想定）**: P2があればサインインリスクポリシー（中以上でMFA要求+毎回再認証）による自動修復が良いと想定する（Microsoft推奨）。
- **備考**: Free/P1ではリスク詳細・リスクレベルなしの限定表示。フル表示はP2
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>

### 102. 危険なアクティビティ > リスク検出

- **階層**: ID 保護 > 危険なアクティビティ > リスク検出
- **英語表記**: ID Protection > Risky activities > Risk detections
- **機能内容**: 個々のリスク検出イベント（匿名IPアドレス、漏えいした資格情報、パスワードスプレー、ユーザー報告の不審なアクティビティ等）の一覧画面。Defender製品からのシグナルも統合され、検出種類・リスクレベル別に調査できる。
- **主な設定値と違い**: 設定項目なし（フィルター・調査のみ。ワークロードID検出タブは別ライセンス）
- **推奨される設定（想定）**: SIEM連携（診断設定によるエクスポート）でアーカイブ・相関分析するのが良いと想定する（Microsoftの案内）。
- **備考**: P1は詳細ドロワーなしの限定表示、Freeは非表示。フル表示はP2。一部検出は対応するDefenderライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>

### 103. 保護 > ユーザー リスク ポリシー

- **階層**: ID 保護 > 保護 > ユーザー リスク ポリシー
- **英語表記**: ID Protection > Protect > User risk policy
- **機能内容**: ユーザーリスクレベルに応じてアクセス制御を行うレガシーポリシーの設定画面。現在は条件付きアクセスでの同等ポリシー作成が推奨され、レガシーポリシーは2026年10月1日に廃止予定。
- **主な設定値と違い**: レガシー: 対象ユーザー、ユーザーリスクレベルしきい値、制御（パスワード変更要求/ブロック）、ポリシーの適用（有効/無効）。
- **推奨される設定（想定）**: 条件付きアクセスで「ユーザーリスク=高 → リスク修復を要求（認証強度+サインイン頻度毎回が自動適用）」のポリシーをレポート専用で検証後に有効化し、レガシーポリシーは無効化・移行するのが良いと想定する（Microsoft推奨。緊急アクセス用アカウントは除外）。
- **呼び出し手順・表示条件**: ID 保護 > ダッシュボード から各ポリシーを選択（レガシー）。推奨の作成先は Entra ID > 条件付きアクセス
- **備考**: レガシーリスクポリシーは2026-10-01廃止とLearnに明記。P2/Entra Suiteが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies>

### 104. 保護 > サインイン リスク ポリシー

- **階層**: ID 保護 > 保護 > サインイン リスク ポリシー
- **英語表記**: ID Protection > Protect > Sign-in risk policy
- **機能内容**: サインインリスクレベルに応じてMFA要求等を行うレガシーポリシーの設定画面。ユーザーリスクポリシーと同様、条件付きアクセスでの作成が推奨され、レガシーポリシーは2026年10月1日に廃止予定。
- **主な設定値と違い**: レガシー: 対象ユーザー、サインインリスクレベルしきい値、制御（MFA要求/ブロック）、ポリシーの適用。
- **推奨される設定（想定）**: 条件付きアクセスで「サインインリスク=中以上 → MFA強度要求+サインイン頻度毎回」のポリシー構成が良いと想定する（Microsoft推奨。ユーザーリスクとサインインリスクは別ポリシーに分けることがLearnに明記）。事前にMFA登録を完了させておく必要がある。
- **呼び出し手順・表示条件**: ID 保護 > ダッシュボード から各ポリシーを選択（レガシー）。推奨の作成先は Entra ID > 条件付きアクセス
- **備考**: レガシーリスクポリシーは2026-10-01廃止とLearnに明記。P2/Entra Suiteが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies>

### 105. 保護 > 多要素認証登録ポリシー

- **階層**: ID 保護 > 保護 > 多要素認証登録ポリシー
- **英語表記**: ID Protection > Protect > Multifactor authentication registration policy
- **機能内容**: 対象ユーザーに次回対話型サインイン時からMFA（Microsoft Authenticator等）の登録を要求するID Protectionのポリシー設定画面。ユーザーは14日以内に登録を完了する必要があり、期間中はスキップ可能だが期限後は登録必須となる。
- **主な設定値と違い**: 割り当て（すべてのユーザー／個別選択、除外）、ポリシーの適用（有効/無効）。
- **推奨される設定（想定）**: 全ユーザーへの適用（緊急アクセス用アカウントは除外）が良いと想定する（MFAで侵害リスクが99%以上低減するとのMicrosoftの調査を根拠に登録の事前完了を推奨）。外部ゲストはMFA信頼設定と競合し得るため除外検討がLearnに記載。
- **呼び出し手順・表示条件**: ID 保護 > ダッシュボード > 多要素認証登録ポリシー
- **備考**: 設定はSecurity Administrator以上。P2/Entra Suiteが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-mfa-policy>

### 106. 通知 > リスク検出ユーザーのアラート

- **階層**: ID 保護 > 通知 > リスク検出ユーザーのアラート
- **英語表記**: ID Protection > Notify > Users at risk detected alerts
- **機能内容**: 指定したユーザーリスクレベルに達した際に管理者へ「Users at risk detected」メールを送信する通知設定画面。既定でGlobal Administrator・Security Administrator・Security Readerが受信者に含まれる。
- **主な設定値と違い**: アラートを生成するユーザーリスクレベル（既定=高）、受信者（既定ロール+カスタムメール追加。リンク先レポートの閲覧権限が必要）。
- **推奨される設定（想定）**: 既定の「高」を起点に運用し、情報システム部門の監視担当宛先を追加するのが良いと想定する（即時調査がベストプラクティスとLearnに記載。しきい値を下げると通知が増えるため状況依存）。
- **呼び出し手順・表示条件**: ID 保護 > ダッシュボード > リスク検出ユーザーのアラート
- **備考**: P2が必要。PIMで昇格するロールは昇格中のみ受信。グループ割り当てロールへの送信は非対応
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-notifications>

### 107. 通知 > 毎週のダイジェスト

- **階層**: ID 保護 > 通知 > 毎週のダイジェスト
- **英語表記**: ID Protection > Notify > Weekly digest
- **機能内容**: 新規の危険なユーザー・危険なサインイン（リアルタイム検出）の週次サマリーメールの設定画面。関連レポートへのリンクを含むダイジェストが送信される。
- **主な設定値と違い**: ダイジェストのオン/オフ、受信者の選択。
- **推奨される設定（想定）**: オンにして情報システム部門の担当者が週次でリスク傾向を確認する運用が良いと想定する（見落とし防止の一般的観点）。
- **呼び出し手順・表示条件**: ID 保護 > ダッシュボード > 毎週のダイジェスト
- **備考**: P2が必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-notifications>

---

## ID ガバナンス（ID Governance）

### 108. ダッシュボード

- **階層**: ID ガバナンス > ダッシュボード
- **英語表記**: ID Governance > Dashboard
- **機能内容**: テナント内のIGA（Identity Governance and Administration）機能の利用状況を俯瞰するダッシュボード。従業員・ゲスト・特権ID・アプリのカード、ガバナンス機能の構成状況（未構成機能のConfigure Now導線）、チュートリアルを表示する。
- **主な設定値と違い**: 設定項目なし（表示と各機能への導線のみ）
- **推奨される設定（想定）**: ガバナンス導入のギャップ確認（例: エンタイトルメント管理はあるがアクセスレビュー未設定）に活用するのが良いと想定する（Learnの案内）。
- **備考**: 完全な表示には最低でもGlobal Readerロールが推奨とLearnに記載（サインインユーザーの委任アクセス許可で動作）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/governance-dashboard>

### 109. エンタイトルメント管理 > アクセス パッケージ

- **階層**: ID ガバナンス > エンタイトルメント管理 > アクセス パッケージ
- **英語表記**: ID Governance > Entitlement management > Access packages
- **機能内容**: グループ・Teams・アプリ・SharePointサイト等のリソースを束ねた「アクセスパッケージ」の作成・管理画面。要求→承認→期限付き割り当て→レビュー→期限切れという一連のアクセスライフサイクルをポリシーで自動化する。
- **主な設定値と違い**: パッケージ作成（リソースロールの選択、ポリシー=要求可能なユーザー[社内/接続済み組織/全外部]、承認ステージ、割り当て期間・期限、定期アクセスレビュー、自動割り当てポリシー）。
- **推奨される設定（想定）**: 期限付き割り当てと定期レビューを必ず設定し、無期限のアクセス残存を防ぐのが良いと想定する（エンタイトルメント管理の設計思想としてLearnに記載）。カタログによる部門委任の活用が良いと想定する。
- **備考**: Microsoft Entra ID GovernanceまたはEntra Suiteライセンスが必要（一部機能はP2で動作）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview>

### 110. エンタイトルメント管理 > カタログ

- **階層**: ID ガバナンス > エンタイトルメント管理 > カタログ
- **英語表記**: ID Governance > Entitlement management > Catalogs
- **機能内容**: アクセスパッケージとリソースを格納するコンテナー「カタログ」の管理画面。カタログ単位で所有者・アクセスパッケージマネージャーを指定でき、管理者以外への委任の単位となる。
- **主な設定値と違い**: カタログの作成（名前・説明・外部ユーザーからの要求可否）、リソースの追加、ロール（所有者/共同所有者/アクセスパッケージマネージャー/カタログ作成者）の割り当て。
- **推奨される設定（想定）**: 部門・プロジェクト単位でカタログを分割し、リソース所有者へ管理を委任するのが良いと想定する（Learnの委任モデルの推奨）。
- **備考**: Governance/Entra Suiteライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview>

### 111. エンタイトルメント管理 > 接続済み組織

- **階層**: ID ガバナンス > エンタイトルメント管理 > 接続済み組織
- **英語表記**: ID Governance > Entitlement management > Connected organizations
- **機能内容**: アクセスパッケージを要求できる外部組織（Microsoft Entraディレクトリまたはドメイン）を登録する画面。承認された外部ユーザーは自動的にB2Bゲストとして招待され、割り当てがなくなればアカウントの自動削除も可能。
- **主な設定値と違い**: 接続済み組織の追加（テナント/ドメイン指定）、状態（構成済み/提案済み）、スポンサー（内部/外部）の指定。
- **推奨される設定（想定）**: 外部コラボレーション相手を接続済み組織として明示し、ポリシーで要求可能な範囲を絞るのが良いと想定する（誰でも要求可能な設定より統制しやすいという一般的観点）。
- **備考**: Governance/Entra Suiteライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview>

### 112. エンタイトルメント管理 > レポート

- **階層**: ID ガバナンス > エンタイトルメント管理 > レポート
- **英語表記**: ID Governance > Entitlement management > Reports
- **機能内容**: エンタイトルメント管理のレポート画面。ユーザーごとのアクセスパッケージ割り当て状況やリソース割り当てを一覧で確認できる。
- **主な設定値と違い**: 設定項目なし（表示・エクスポートのみ）
- **推奨される設定（想定）**: 監査・棚卸しの証跡として定期的に確認するのが良いと想定する（一般的な監査観点）。
- **備考**: レポートの種類・内容の詳細は個別ページを本調査で未取得のため未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview>

### 113. アクセス レビュー

- **階層**: ID ガバナンス > アクセス レビュー
- **英語表記**: ID Governance > Access reviews
- **機能内容**: グループメンバーシップ・アプリへの割り当て・ロール割り当てを定期的に見直すアクセスレビューの作成・管理画面。レビュー担当者（指定者/グループ所有者/本人/マネージャー）が承認・拒否し、結果の自動適用も可能。Entraロール/AzureロールのレビューはPIM側、アクセスパッケージはエンタイトルメント管理側で作成する。
- **主な設定値と違い**: レビュー作成: 対象（グループ/アプリ/非アクティブユーザー等）、レビュー担当者、繰り返し（週次/月次/四半期/年次）、期間、結果の自動適用、未応答時の既定動作、意思決定の推奨事項（スマート推奨）。
- **推奨される設定（想定）**: 特権ロール・ゲストを含むグループ・業務上重要なアプリには定期レビューの設定が良いと想定する（過剰なアクセス権は侵害・監査指摘の原因とLearnに記載）。
- **備考**: Governance/Entra Suiteライセンスが必要（一部はP2で動作。非アクティブユーザーレビューや推奨機能はGovernanceライセンス）
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview>

### 114. Privileged Identity Management > マイ ロール

- **階層**: ID ガバナンス > Privileged Identity Management > マイ ロール
- **英語表記**: ID Governance > Privileged Identity Management > My roles
- **機能内容**: サインイン中ユーザー自身が資格（eligible）を持つロールの一覧と、ロールのアクティブ化（Just-in-Time昇格）を行う画面。アクティブ化時は許可された最大時間内で期間と理由を指定する。
- **主な設定値と違い**: 設定項目なし（アクティブ化操作のみ。要件はロール設定に従いMFA/理由/承認が求められる）
- **推奨される設定（想定）**: 該当なし（利用者向け画面）。
- **備考**: P2またはGovernance/Entra Suiteライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 115. Privileged Identity Management > 自分の要求

- **階層**: ID ガバナンス > Privileged Identity Management > 自分の要求
- **英語表記**: ID Governance > Privileged Identity Management > My requests
- **機能内容**: 自分が行ったロールのアクティブ化・延長・更新要求の状態（承認待ち/承認済み/拒否）を確認する画面。
- **主な設定値と違い**: 設定項目なし（表示・要求の取り消しのみ）
- **推奨される設定（想定）**: 該当なし（利用者向け画面）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 116. Privileged Identity Management > 要求の承認

- **階層**: ID ガバナンス > Privileged Identity Management > 要求の承認
- **英語表記**: ID Governance > Privileged Identity Management > Approve requests
- **機能内容**: 承認者として自分に割り当てられたロールアクティブ化要求を承認・拒否する画面。承認・拒否時には理由を記録でき、メール通知とも連動する。
- **主な設定値と違い**: 設定項目なし（承認/拒否の操作のみ。一括処理可）
- **推奨される設定（想定）**: 承認は業務内容を判断できる担当（情報システム部門等）に委任し、理由の記録を徹底するのが良いと想定する（監査証跡の一般的観点）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 117. Privileged Identity Management > アクセス レビュー

- **階層**: ID ガバナンス > Privileged Identity Management > アクセス レビュー
- **英語表記**: ID Governance > Privileged Identity Management > Review access
- **機能内容**: PIMで管理するEntraロール・Azureリソースロールの割り当てに対するアクセスレビューを作成・実施する画面。ロール保有者が引き続き必要かを定期的に確認する。
- **主な設定値と違い**: レビューの作成（対象ロール、レビュー担当者、頻度、結果の自動適用等）。
- **推奨される設定（想定）**: Global Administrator等の高特権ロールには定期レビューの設定が良いと想定する（特権最小化のMicrosoft推奨）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 118. Privileged Identity Management > Microsoft Entra ロール

- **階層**: ID ガバナンス > Privileged Identity Management > Microsoft Entra ロール
- **英語表記**: ID Governance > Privileged Identity Management > Microsoft Entra roles
- **機能内容**: Entraディレクトリロールに対するPIM管理画面。資格のある（eligible）/アクティブな割り当ての作成（開始・終了日時付き）、ロールごとの設定（アクティブ化の最大時間・MFAや認証コンテキスト要求・理由必須・承認者・通知）を構成する。
- **主な設定値と違い**: 割り当て（eligible/アクティブ、恒久/時限）、ロール設定（アクティブ化最大時間、アクティブ化時のMFA/条件付きアクセス認証コンテキスト、理由・チケット番号の要求、承認の要否と承認者、通知先）。最後のアクティブなGlobal Administrator/Privileged Role Administrator割り当ての削除は防止される。
- **推奨される設定（想定）**: 常時アクティブな特権割り当てを減らしeligible化、アクティブ化時のMFA+承認+理由の要求が良いと想定する（Just-in-Timeと最小特権のMicrosoft推奨）。管理はPrivileged Role Administrator以上。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 119. Privileged Identity Management > グループ

- **階層**: ID ガバナンス > Privileged Identity Management > グループ
- **英語表記**: ID Governance > Privileged Identity Management > Groups
- **機能内容**: PIM for Groupsの管理画面。グループのメンバー/所有者資格を時限付き・承認付きで付与し、グループ経由のロール・アプリアクセスをJust-in-Time化する。
- **主な設定値と違い**: グループの検出・オンボード、メンバー/所有者のeligible・アクティブ割り当て、アクティブ化設定（最大時間・MFA・承認等）。
- **推奨される設定（想定）**: ロール割り当て可能グループや機微リソースにアクセスできるグループはPIM for Groupsでの時限管理が良いと想定する（常時メンバーシップ削減の観点）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 120. Privileged Identity Management > Azure リソース

- **階層**: ID ガバナンス > Privileged Identity Management > Azure リソース
- **英語表記**: ID Governance > Privileged Identity Management > Azure resources
- **機能内容**: Azureサブスクリプション・リソースグループ等のAzure RBACロールに対するPIM管理画面。Owner・User Access Administrator等の割り当てをeligible化し、時限・承認付きで運用する。
- **主な設定値と違い**: 対象サブスクリプション等の検出・オンボード、ロール割り当て（eligible/アクティブ、時限）、ロール設定（アクティブ化要件・承認・通知）。
- **推奨される設定（想定）**: サブスクリプションのOwner等の常時付与を避けeligible化が良いと想定する（Microsoft推奨）。管理はサブスクリプション管理者・リソースOwner・User Access Administrator側の権限が必要（Privileged Role Administratorでは既定不可）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 121. Privileged Identity Management > 自分の監査履歴

- **階層**: ID ガバナンス > Privileged Identity Management > 自分の監査履歴
- **英語表記**: ID Governance > Privileged Identity Management > My audit history
- **機能内容**: 自分自身のPIM関連アクティビティ（アクティブ化・割り当て変更等）の監査履歴を確認する画面。内部・外部監査用に履歴をダウンロードできる。
- **主な設定値と違い**: 設定項目なし（表示・ダウンロードのみ）
- **推奨される設定（想定）**: 該当なし（利用者向け画面）。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure>

### 122. ライフサイクル ワークフロー

- **階層**: ID ガバナンス > ライフサイクル ワークフロー
- **英語表記**: ID Governance > Lifecycle workflows
- **機能内容**: 入社（Joiner）・異動（Mover）・退職（Leaver）に伴う処理を自動化するワークフローの管理画面。実行条件（スコープ+トリガー。例: employeeHireDateの7日前）とタスク（TAP発行・メール送信・グループ追加/削除・アカウント無効化・アクセスパッケージ割当等）で構成し、Logic Appsによる拡張も可能。
- **主な設定値と違い**: ワークフローの作成（テンプレート利用可）、実行条件（属性ベースのスコープとトリガー）、タスクの構成、オンデマンド実行、実行履歴・監査。上限: ワークフロー100個、カスタムタスク拡張100個。
- **推奨される設定（想定）**: 退職者のアカウント無効化・アクセス削除の自動化を優先的に構成するのが良いと想定する（アクセス残存防止という導入目的としてLearnに記載）。
- **備考**: Microsoft Entra ID GovernanceまたはEntra Suiteライセンスが必要
- **参考URL**: <https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows>

---

## 検証済み ID（Verified ID）

### 123. セットアップ

- **階層**: 検証済み ID > セットアップ
- **英語表記**: Verified ID > Setup
- **機能内容**: Microsoft Entra Verified ID（検証可能な資格情報）のテナント初期設定画面。クイックセットアップでは「開始する」ボタン1つで署名キー（リージョン共有キー）・分散ID（DID）の登録・ドメイン所有権の検証が自動構成され、既定のVerified Workplace Credentialも作成される。
- **主な設定値と違い**: クイックセットアップ（カスタムドメイン登録済みが前提。複数ドメイン時は使用ドメインを選択）。要件に合わない場合（Azure Key Vault利用・独自キー等）は詳細セットアップを使用。
- **推奨される設定（想定）**: 要件が合えばクイックセットアップの利用が良いと想定する（Microsoftの簡易手順。ただし共有キーのため発行資格情報の有効期間は最大6か月、テナントあたり2RPSの制限あり）。
- **備考**: Authentication Policy Administratorが必要。EDUテナントはクイックセットアップ非対応。日本語UI表記は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/verified-id/verifiable-credentials-configure-tenant-quick>

### 124. 資格情報

- **階層**: 検証済み ID > 資格情報
- **英語表記**: Verified ID > Credentials
- **機能内容**: 発行する検証可能な資格情報（既定のVerified Workplace Credential＝VerifiedEmployeeやカスタム資格情報）の一覧・作成・編集画面。表示デザイン（ロゴ・背景色）やルール定義を管理し、MyAccount経由での自己発行の対象グループ制御もここから行える。
- **主な設定値と違い**: 資格情報の作成・編集（表示定義・ルール定義）、VerifiedEmployeeのMyAccount発行の有効化と対象グループの限定。
- **推奨される設定（想定）**: MyAccountでの自己発行を許可する場合は対象グループを限定するのが良いと想定する（Learnに選択的許可の手順記載。状況依存）。
- **備考**: 画面の詳細構成は一部未確認。日本語UI表記は未確認
- **参考URL**: <https://learn.microsoft.com/en-us/entra/verified-id/verifiable-credentials-configure-tenant-quick>

### 125. 組織の設定

- **階層**: 検証済み ID > 組織の設定
- **英語表記**: Verified ID > Organization settings
- **機能内容**: Verified IDの組織レベル設定の画面。分散ID（DID）・ドメインの検証状態やキー構成など、テナントとしての発行者情報を管理する。
- **主な設定値と違い**: ドメインの検証、DID関連の構成確認等。
- **推奨される設定（想定）**: 該当なし（セットアップ方式に依存。状況依存）。
- **備考**: 個別のLearnページを本調査で未取得のため詳細未確認。日本語表記未確認

---

## グローバル セキュア アクセス（Global Secure Access）

### 126. ダッシュボード

- **階層**: グローバル セキュア アクセス > ダッシュボード
- **英語表記**: Global Secure Access > Dashboard
- **機能内容**: Microsoft Entra Private Access / Internet Accessが取得したネットワークトラフィックを可視化するダッシュボード。直近24時間のユーザー・デバイス・宛先数のスナップショット、アラートと通知、使用状況プロファイリング(プレビュー)、上位宛先、テナント間アクセス、Webカテゴリフィルタリング、デバイス状態、上位クラウドアプリ(生成AIタブあり)、場所別ネットワークアクティビティ(プレビュー)等のウィジェットで構成される。データが無い場合は「No data available」と表示され、テナントのオンボードとトラフィック構成が必要。
- **主な設定値と違い**: 設定項目なし(表示・操作のみ)。各ウィジェットでトラフィック種別(Internet/Private/Microsoft)、期間(24時間/1週間/1か月)、Blocked/Allowed等のフィルタ切替が可能。
- **推奨される設定（想定）**: 該当なし(閲覧画面)。導入後はアクティブ/非アクティブデバイス数やブロック状況の定点観測に情報システム部門が活用するのが良いと想定する(Microsoftが構成改善への利用を案内)。
- **備考**: 表示にはGlobal Secure Access AdministratorロールとMicrosoft Entra ID P1ライセンスが必要(Learn 2026-04版)。Usage profiling / Network activity by locationウィジェットはプレビュー。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/concept-traffic-dashboard>

### 127. アプリケーション > エンタープライズ アプリケーション

- **階層**: グローバル セキュア アクセス > アプリケーション > エンタープライズ アプリケーション
- **英語表記**: Global Secure Access > Applications > Enterprise applications
- **機能内容**: Private Accessのアプリ単位アクセス(Per-app Access)を構成するGlobal Secure Access用エンタープライズアプリケーションの一覧・作成画面。アプリ作成時にコネクタグループを選択し、宛先(FQDN/IPアドレス/IP範囲)+ポート+プロトコルで定義するアプリケーションセグメントを追加する。作成したアプリにユーザー/グループを割り当て、アプリ単位で条件付きアクセスポリシーを適用できる。
- **主な設定値と違い**: 新規アプリケーション(名前、コネクタグループ)、アプリケーションセグメント(宛先タイプ=IPアドレス/FQDN[ワイルドカード可]/IP範囲CIDR/IP範囲IP-to-IP、ポート・ポート範囲、1アプリ最大500セグメント)、ユーザーとグループ割当、条件付きアクセス、Global Secure Accessクライアント経由アクセスの有効化チェック(既定オン。オフにするとセグメントがトンネルされない)。セグメントの重複は不可だが、Quick Accessとの重複はエンタープライズアプリ側が優先される。
- **推奨される設定（想定）**: Quick Accessによる一括公開から、アプリ単位のセグメント化+条件付きアクセス適用(Per-app Access)へ段階的に移行するのが良いと想定する(MicrosoftがZero Trust移行手順として案内)。ネストされたグループは非対応のため直接割当とする。
- **備考**: Global Secure Access Administrator+Application Administratorロールが必要。Microsoft Entra Private AccessまたはEntra Suiteライセンス。コネクタ最低バージョン1.5.3417.0。トラフィックルーティング方式(sessionPersistence)の変更はGraph APIのみ。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-per-app-access>

### 128. アプリケーション > クイック アクセス

- **階層**: グローバル セキュア アクセス > アプリケーション > クイック アクセス
- **英語表記**: Global Secure Access > Applications > Quick Access
- **機能内容**: Private AccessでVPN置き換えの起点となるQuick Accessアプリの構成画面。社内リソースのFQDN/IPアドレスをQuick Accessアプリケーションセグメント(最大500)として一括定義し、コネクタグループを指定する。初回構成時に専用のエンタープライズアプリが自動作成され、ユーザー/グループ割当と条件付きアクセスの適用が可能。Private DNSタブからDNSサフィックスの追加もここで行う。
- **主な設定値と違い**: 名前(「Quick Access」推奨)、コネクタグループ、アプリケーションセグメント(宛先タイプ=IP/FQDN[ワイルドカードは*.contoso.com形式]/CIDR/IP範囲、ポート)、Private DNSタブ(有効化チェック+DNSサフィックス追加)、ユーザー/グループ割当(Edit application settings経由)、条件付きアクセスのリンク。
- **推奨される設定（想定）**: Zero Trust移行の過渡期の手段として利用し、VPN置き換え後はPer-app Accessによるアプリセグメント化へ移行するのが良いと想定する(Learnに移行状態としての利用が明記)。
- **備考**: Global Secure Access Administrator+Application Administratorロールが必要。Private Access/Entra Suiteライセンス。利用にはPrivate accessトラフィック転送プロファイルの有効化が別途必要。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-quick-access>

### 129. アプリケーション > Private DNS

- **階層**: グローバル セキュア アクセス > アプリケーション > Private DNS
- **英語表記**: Global Secure Access > Applications > Private DNS
- **機能内容**: 社内DNSサーバーによる内部リソースの名前解決(Private DNS)を提供する機能。組織のDNSサフィックスを登録すると、一致するFQDNのDNSクエリがGSAエッジのDNSプロキシからコネクタ経由で社内DNSに転送されて解決され、クライアントには合成IPが返されてトラフィックがGSAへ誘導される。単一ラベルドメイン(SLD)の解決や、Kerberos SSO(ドメインコントローラーへの認証)にも利用される。
- **主な設定値と違い**: Private DNSの有効化(チェックボックス。有効=一致サフィックスのクエリをGSA経由で社内DNS解決/無効=クライアントローカルの解決のまま)、DNSサフィックスの追加。
- **推奨される設定（想定）**: Kerberos認証を必要とするアプリはSLDでなくFQDNで定義するのが良いと想定する(GSAの合成サフィックスがKerberosフローを妨げ得るとのLearn注記)。
- **呼び出し手順・表示条件**: Learn上の構成手順は「グローバル セキュア アクセス > アプリケーション > クイック アクセス > Private DNSタブ」で行う。左ペイン直下の独立メニュー「Private DNS」としての配置は未確認。
- **備考**: 独立メニューとしての配置・プレビュー段階かは未確認(Learnの構成手順はQuick Access内のタブとして記載)。Android用クライアントではPrivate DNS非対応。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/concept-private-name-resolution>

### 130. Connect > トラフィック転送

- **階層**: グローバル セキュア アクセス > Connect > トラフィック転送
- **英語表記**: Global Secure Access > Connect > Traffic forwarding
- **機能内容**: どの種類のネットワークトラフィックをGSAサービスへトンネルするかを決めるトラフィック転送プロファイルの管理画面。Microsoftトラフィック/Private access/Internet accessの3プロファイルを有効化し、ユーザー/グループ割当やリモートネットワーク割当を構成する。トラフィックはMicrosoft→Private→Internetの順に評価され、いずれにも一致しないものは転送されない。
- **主な設定値と違い**: 各プロファイルの有効/無効トグル(既定は無効)、Microsoftプロファイルはワークロード単位(Exchange Online等)のForward/Bypass選択、プロファイル毎のユーザー・グループ割当、リモートネットワーク割当(Microsoft/Internetプロファイルのみ。Private AccessはGSAクライアント必須)、適用する条件付きアクセスポリシー。
- **推奨される設定（想定）**: 利用するサービスに対応するプロファイルのみ有効化し、Internet Access利用時はMicrosoftトラフィックプロファイルを併用するのが良いと想定する(InternetプロファイルはMicrosoftプロファイル対象宛先を含まないとの公式注記)。
- **備考**: MicrosoftプロファイルはEntra ID P1/P2が前提。PrivateプロファイルはPrivate Access/Entra Suite、InternetプロファイルはInternet Access/Entra Suiteライセンスが必要。Microsoft Entraトラフィック(認証系)はシステム管理プロファイルでポータルには表示されない。グループ名「Connect」の日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/concept-traffic-forwarding>

### 131. Connect > コネクタ

- **階層**: グローバル セキュア アクセス > Connect > コネクタ
- **英語表記**: Global Secure Access > Connect > Connectors
- **機能内容**: Private Accessで社内リソースへのアウトバウンド接続を仲介するプライベートネットワークコネクタと、コネクタグループの管理画面。コネクタサービスのダウンロード、登録済みコネクタの状態確認(アクティブ/非アクティブ)、コネクタグループの作成・割当を行う。コネクタ本体はWindows Serverにインストールする。
- **主な設定値と違い**: Download connector service(利用規約に同意してダウンロード・サーバーへインストール・登録)、New connector group(グループ名+所属コネクタの選択)。サーバー側要件としてWindows Server 2016以降、.NET 4.7.2以降、TLS 1.2有効化、アウトバウンド80/443と指定URL群の許可が必要。
- **推奨される設定（想定）**: 高可用性のためコネクタグループ毎に複数コネクタを配置するのが良いと想定する(Microsoft推奨)。コネクタとクラウドサービス間のアウトバウンドTLS通信のインライン検査・終端は避けるべきとされる(公式Important)。サーバーメンテナンス時はメンテナンス用コネクタグループへ一時退避する手順が案内されている。
- **備考**: Application AdministratorロールとEntra ID P1/P2が必要。Private Access用コネクタ最低バージョン1.5.3417.0。Azure/AWS/GCPマーケットプレースからのコネクタ配置とマルチジオコネクタはプレビュー。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-connectors>

### 132. Connect > リモート ネットワーク

- **階層**: グローバル セキュア アクセス > Connect > リモート ネットワーク
- **英語表記**: Global Secure Access > Connect > Remote networks
- **機能内容**: 支店・拠点などのリモートネットワークをCPE(顧客構内機器)からIPsecトンネル+BGPでGSAへ接続する構成の管理画面。リモートネットワークの作成・更新・削除を行い、Basics(名前・リージョン)、Links(デバイスリンク)、Traffic profiles(トラフィックプロファイル割当)の3セクションを編集できる。
- **主な設定値と違い**: リモートネットワーク作成(名前、リージョン)、デバイスリンクの追加/削除(IPsec/IKE、BGP等の接続詳細。作成後の編集は不可で削除・再作成)、トラフィックプロファイルの有効/無効(割当可能なのはMicrosoftトラフィックとInternet Accessプロファイルのみ。Private AccessプロファイルはGSAクライアントが必要なため割当不可)。
- **推奨される設定（想定）**: 状況依存(拠点構成・冗長性要件による)。デバイスリンクは作成後に編集できないため、変更が必要な場合は削除・再作成となる点を考慮して設計するのが良いと想定する。
- **備考**: Global Secure Access Administratorロールとライセンスが必要。Graph API(beta)でも管理可能。グループ名「Connect」の日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-manage-remote-networks>

### 133. Connect > クライアントのダウンロード

- **階層**: グローバル セキュア アクセス > Connect > クライアントのダウンロード
- **英語表記**: Global Secure Access > Connect > Client download
- **機能内容**: ユーザーデバイスのトラフィックをGSAへ転送するGlobal Secure Accessクライアントのダウンロード画面。Windows/macOS/Android/iOS向けの最新版クライアントを取得できる。転送対象はポータルで構成したトラフィック転送プロファイルに従う。
- **主な設定値と違い**: 設定項目なし(表示・ダウンロード操作のみ)。クライアント側の動作制御(無効化ボタンの非表示、非特権ユーザーの無効化制限等)はデバイス側のレジストリキー(HideDisableButton、RestrictNonPrivilegedUsers等)で行う。
- **推奨される設定（想定）**: Intune等による自動配布と段階的な最新版展開、および非特権ユーザーによるクライアント無効化の制限(RestrictNonPrivilegedUsers=1やDisableボタン非表示)を情報システム部門の確認と指示の上で構成するのが良いと想定する(Learnのセキュリティ推奨事項)。
- **備考**: デバイスはMicrosoft Entra参加/ハイブリッド参加/登録(登録はプレビュー、Private Accessのみ)が必要。Windowsは64bit Windows 10(LTSC 2021以降)/11、Arm64は専用インストーラー。Azure Virtual Desktopマルチセッションは非対応。DNS over HTTPSとQUICの無効化が推奨される。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-install-windows-client>

### 134. Secure > セキュリティ プロファイル

- **階層**: グローバル セキュア アクセス > Secure > セキュリティ プロファイル
- **英語表記**: Global Secure Access > Secure > Security profiles
- **機能内容**: Webコンテンツフィルタリング・TLSインスペクション・コンテンツポリシー等のフィルタリングポリシーをグループ化するセキュリティプロファイルの管理画面。プロファイルを条件付きアクセスのセッション制御にリンクすることで、ユーザー/コンテキストに応じたポリシー配信を実現する。Baseline profileタブでは、条件付きアクセス不要で全トラフィック(リモートネットワーク含む)に適用される既定プロファイルを編集できる。
- **主な設定値と違い**: Create profile(名前、説明、ポリシーのリンク+優先度+状態)、Baseline profile(優先度65000で最後に評価され全Internet Accessトラフィックへ常時適用)。1プロファイルに複数ポリシー、1プロファイルを複数の条件付きアクセスポリシーにリンク可能。
- **推奨される設定（想定）**: 全社共通の最低限のフィルタリングはBaseline profileに、ユーザー/グループ別の制御は個別プロファイル+条件付きアクセスで構成するのが良いと想定する(Learnの構成ガイダンスに沿った整理)。
- **備考**: Microsoft Entra Internet Accessライセンスが必要。新規セキュリティプロファイルの適用反映には最大60〜90分(アクセストークン再取得のため)。グループ名「Secure」の日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-web-content-filtering>

### 135. Secure > Web コンテンツ フィルタリング ポリシー

- **階層**: グローバル セキュア アクセス > Secure > Web コンテンツ フィルタリング ポリシー
- **英語表記**: Global Secure Access > Secure > Web content filtering policies
- **機能内容**: Webカテゴリ/URL/FQDNに基づいてインターネットアクセスを許可・ブロックするポリシーの作成画面(Internet AccessのSWG機能)。作成したポリシーはセキュリティプロファイルへリンクし、条件付きアクセス経由でユーザー/コンテキスト対応のフィルタリングとして配信する。AIエージェント由来かユーザー由来かを区別するソーストラフィック種別条件と、HTTPメソッド条件(いずれもプレビュー)も設定できる。
- **主な設定値と違い**: ポリシー(名前、説明、アクション=Allow/Block)、ルール(Webカテゴリ/URL[テナント上限1,000、ワイルドカード可]/FQDN[プロトコル・パス不可、カンマ区切り])、Source type条件(Agent/User、プレビュー)、HTTP method条件(GET/POST/PUT/PATCH/DELETE、プレビュー)。複数ポリシーが競合する場合はより制限的なアクション(BlockがAllowより優先)。
- **推奨される設定（想定）**: ブロックカテゴリは限定的に開始し、トラフィックログで影響を確認しながら段階的に拡大するのが良いと想定する(状況依存)。HTTPS配下のURL/HTTPメソッド制御にはTLSインスペクションが必要で、未構成の場合はSNIベースの制御のみ有効となる点に留意。
- **備考**: Internet Accessライセンス、Internetトラフィック転送プロファイル有効化、GSAクライアントが前提。Secure DNS(DoH)とブラウザー内蔵DNS、QUIC(UDP 443)の無効化が前提条件として案内されている。Source type/HTTP method条件はプレビューでリモートネットワーク非対応(Source type)。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-web-content-filtering>

### 136. Secure > TLS インスペクション ポリシー

- **階層**: グローバル セキュア アクセス > Secure > TLS インスペクション ポリシー
- **英語表記**: Global Secure Access > Secure > TLS inspection policies
- **機能内容**: サービスエッジで暗号化(TLS)トラフィックを復号・検査するためのTLSインスペクションポリシーの作成画面。復号により脅威検出・コンテンツフィルタ・きめ細かなアクセスポリシーを暗号化トラフィックにも適用できる。TLS inspection settingsタブでCA証明書を設定・有効化した上でポリシーを作成し、セキュリティプロファイル(Baselineまたは個別)にリンクして適用する。
- **主な設定値と違い**: TLS inspection settings(証明機関の証明書設定)、Create policy(Default action=Inspect/Bypass、既定はInspect)、ルール(FQDNまたはWebカテゴリ単位でInspect/Bypass)。TLS検査と互換性のない宛先を除外するシステムルールと、教育/金融/政府/健康・医療カテゴリを除外する編集可能な推奨バイパスルールが自動作成される。
- **推奨される設定（想定）**: プライバシー・同意要件の観点から、有効化前に組織としてTLS検査ポリシーを利用者へ周知し、金融・医療等の機微カテゴリは自動作成されるバイパスルールのまま除外を維持するのが良いと想定する(Learnの注意書きと既定の推奨バイパスルールに基づく)。ルート証明書は端末の信頼されたルートへIntune等で配布する。
- **備考**: プレビュー。Internet Accessライセンスが必要。QUICブロックとSecure DNS無効化が前提。ポリシー画面内の詳細配置は未確認要素あり。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-transport-layer-security>

### 137. Secure > コンテンツ ポリシー

- **階層**: グローバル セキュア アクセス > Secure > コンテンツ ポリシー
- **英語表記**: Global Secure Access > Secure > Content policies
- **機能内容**: ネットワークコンテンツフィルタリング用のコンテンツポリシー作成画面。ファイルのMIMEタイプに基づくアップロード/ダウンロードの許可・ブロック(Basicコンテンツポリシー=GA)と、Microsoft Purview連携によるファイル・テキスト内容の検査と監査/ブロック(Scan with Purview=プレビュー)により、生成AIアプリ等へのデータ流出を防ぐネットワーク層DLPを実現する。
- **主な設定値と違い**: ルール(名前、優先度、状態、アクション=Allow/Block/Scan with Purview[プレビュー]、Matching conditions=Activities+Content types、Source type条件[プレビュー]、宛先=URL/FQDN/Webカテゴリ)。Scan with Purview選択時はPurview側でInline web traffic対象のDLPポリシー構成が必須。宛先にWebカテゴリを使う場合はWebコンテンツフィルタリングポリシーの構成も必要。
- **推奨される設定（想定）**: まずGAのBasicコンテンツポリシー(MIMEタイプのブロック)で開始し、テキスト内容の検査が必要な場合に限りPurview連携(要ライセンス+従量課金設定)を追加するのが良いと想定する(BasicはPurviewライセンス不要とのLearn記載)。TLSインスペクションの構成が前提となる。
- **備考**: Basicコンテンツポリシー=GA、Scan with Purview=プレビュー。Internet Accessライセンス必須、Purview検査にはPurviewライセンス+pay-as-you-go課金設定が必要。UDP/QUIC非対応、Basicはテキスト検査不可、ZIPは展開せず検出、B2Bゲストには適用されない。日本語UI名は未確認要素あり。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-network-content-filtering>

### 138. Monitor > トラフィック ログ

- **階層**: グローバル セキュア アクセス > Monitor > トラフィック ログ
- **英語表記**: Global Secure Access > Monitor > Traffic logs
- **機能内容**: GSA経由のネットワークトラフィックのログ表示画面(プレビュー)。誰がどこから何のリソースにアクセスし、Allowed/Deniedのどちらだったかをセッション/接続/トランザクションの3階層で確認できる。上部にトラフィック種別ごとのトランザクション集計が表示され、Connectionsタブ(プレビュー)では接続単位の集約とブロック数を準リアルタイムで把握できる。
- **主な設定値と違い**: 設定項目なし(表示・操作のみ)。列の表示/非表示、フィルタ追加(Connection ID、UPN、Webカテゴリ等)、トラフィック種別ボタン(Microsoft 365/Private access)。エクスポートはEntra ID > Monitoring & health > 診断設定でNetworkAccessTrafficLogsを選択して構成する。
- **推奨される設定（想定）**: 診断設定でLog Analytics/Sentinel等へエクスポートし、長期保持・分析・アラートに用いるのが良いと想定する(一般的なガバナンス観点。エクスポート手順はLearnに記載)。
- **備考**: トラフィックログはプレビュー。閲覧はReports Reader以上、前提としてGlobal Secure Access Administrator/Global Secure Access Log Readerロールの記載あり。Session ID情報は現時点で詳細に含まれない。グループ名「Monitor」の日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-view-traffic-logs>

### 139. Monitor > 強化された Microsoft 365 ログ

- **階層**: グローバル セキュア アクセス > Monitor > 強化された Microsoft 365 ログ
- **英語表記**: Global Secure Access > Monitor > Enriched Microsoft 365 logs
- **機能内容**: Microsoft 365監査ログ(現時点ではSharePoint Onlineのみ)をGSAのネットワーク情報(デバイスID、OS、元のIPアドレス)で強化して分析するための機能。Microsoftトラフィックプロファイル経由のトラフィックが対象で、OfficeActivityテーブルとNetworkAccessTrafficテーブルを同一ワークスペースに集約しトークンIDで結合して参照する。
- **主な設定値と違い**: この画面自体の設定は有効化状態の管理が中心。有効化はSettings > Loggingで対象のMicrosoft 365ログ種別を選択して保存(有効=監査ログがGSA情報で強化される/無効=通常の監査ログのみ)。閲覧にはEntra IDの診断設定でNetworkAccessTrafficLogs等をLog Analytics/Event Hub/ストレージ/パートナーソリューションへ送る構成が必要。
- **推奨される設定（想定）**: 送信先はMicrosoft Sentinelワークスペースへの集約が良いと想定する(Learnで推奨ワークスペースとして記載)。Microsoft 365監査ログ(OfficeActivity)も同一ワークスペースへエクスポートする。
- **備考**: 有効化にはGlobal Administrator、診断設定にはSecurity Administratorが必要(Learn記載)。Microsoftトラフィックプロファイルの有効化が前提。現時点でSharePoint Onlineログのみ対応。ポータル上での閲覧画面の詳細は未確認要素あり。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-view-enriched-logs>

### 140. Monitor > リモート ネットワークの正常性ログ

- **階層**: グローバル セキュア アクセス > Monitor > リモート ネットワークの正常性ログ
- **英語表記**: Global Secure Access > Monitor > Remote network health logs
- **機能内容**: リモートネットワーク接続のIPsecトンネルとBGPの正常性イベントを表示するログ画面。Tunnel connected/disconnected、BGP connected/disconnected、および15分毎のRemote network alive(送受信バイト数・BGP広報ルート数付き)を確認できる。Graph API(beta)でも取得可能。
- **主な設定値と違い**: 設定項目なし(表示・操作のみ)。フィルタ(リモートネットワークID、送信元/宛先IP、BGPルート数等)、JSON/CSVダウンロード。エクスポートはEntra IDの診断設定でRemoteNetworkHealthLogsを選択して構成する。
- **推奨される設定（想定）**: Log Analyticsへエクスポートし、BGP/トンネル切断時のアラートルールを作成しておくのが良いと想定する(Learnに活用例として記載)。
- **備考**: 閲覧にはGlobal Secure Access AdministratorまたはSecurity Administratorロールが必要。エクスポート後、ログが宛先に現れるまで最大3日かかる場合がある。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-remote-network-health-logs>

### 141. Monitor > 監査ログ

- **階層**: グローバル セキュア アクセス > Monitor > 監査ログ
- **英語表記**: Global Secure Access > Monitor > Audit logs
- **機能内容**: GSA関連の構成変更(トラフィック転送プロファイル、リモートネットワーク管理等のカテゴリ)を対象に、Microsoft Entra監査ログをGSA関連のフィルタが事前適用された状態で表示する画面(プレビュー)。誰がいつ何を変更したかの調査・トラブルシューティングに用いる。
- **主な設定値と違い**: 設定項目なし(表示・操作のみ)。フィルタ変更・ダウンロード可。Entra ID > Monitoring & health > Audit logsからServiceフィルタでGlobal Secure Accessを選択しても同等の内容を参照できる。
- **推奨される設定（想定）**: 監査ログの既定保持は30日のため、より長期の保持が必要な場合は診断設定によるエクスポートを構成するのが良いと想定する(一般的なガバナンス観点)。
- **備考**: Learnタイトル上プレビュー表記(2026-08時点)。監査ログ自体は全エディションで利用可。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-access-audit-logs>

### 142. Settings > セッション管理

- **階層**: グローバル セキュア アクセス > Settings > セッション管理
- **英語表記**: Global Secure Access > Settings > Session management
- **機能内容**: GSAのセッション関連セキュリティを構成する画面。ユニバーサルテナント制限(UTR)タブでは、テナント制限v2(TRv2)ポリシーをGSAクライアント/リモートネットワーク経由の全トラフィックに適用し、許可されていない外部テナントへのサインインを制御する。ユニバーサル継続的アクセス評価(CAE)により、ユーザー無効化・パスワード変更・高リスク検出等の際に準リアルタイムでネットワークアクセスを再認証させる仕組みもこの領域に関連する。
- **主な設定値と違い**: Universal Tenant Restrictionsタブ:「Enable Tenant Restrictions for Microsoft Entra ID and Microsoft Graph」トグル(オン=TRv2ポリシーがGSA経由の全アプリに適用/オフ=適用なし)。前提としてTRv2ポリシー(既定+パートナー別)の構成とMicrosoftトラフィックプロファイル有効化が必要。ユニバーサルCAEは既定で有効(対応クライアントが自動的にCAEトークンを取得)で、Strict Enforcementモードは条件付きアクセス側で構成する。
- **推奨される設定（想定）**: 外部テナント経由のデータ持ち出しリスクを重視する場合、TRv2ポリシーを整備した上でUTRを有効化するのが良いと想定する(状況依存。有効化後は許可リスト先テナントの管理センターアクセスに既知の制限あり)。ユニバーサルCAEはフォールバック動作があるため無効化の必要は通常ないとされる(Learn注記)。
- **備考**: UTR有効化にはGlobal Secure Access Administrator+Security Administratorの両ロールが必要。タブ構成の全量と日本語表記は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-universal-tenant-restrictions>

### 143. Settings > Logging

- **階層**: グローバル セキュア アクセス > Settings > Logging
- **英語表記**: Global Secure Access > Settings > Logging
- **機能内容**: 強化されたMicrosoft 365ログを有効化する設定画面。取得対象とするMicrosoft 365ログの種類(現時点ではSharePoint Online関連)を選択して保存すると、Microsoftトラフィックプロファイル経由のトラフィックについて監査ログがGSAのデバイス情報等で強化される。
- **主な設定値と違い**: Microsoft 365ログ種別の有効/無効の選択と保存(有効=対象ワークロードの監査ログにデバイスID・OS・元IP等が付加/無効=強化なし)。ログの閲覧・活用には別途Entra ID診断設定によるエクスポート構成が必要。
- **推奨される設定（想定）**: 強化ログを利用する場合のみ有効化し、送信先(Log Analytics/Sentinel)の診断設定とセットで構成するのが良いと想定する(有効化単独では活用できないため)。
- **備考**: Learn記載では有効化にGlobal Administratorが必要。Learn上は「Global settings > Logging」の表記も残っており、現行UIでの正確な配置・日本語表記は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-view-enriched-logs>

### 144. Secure > クラウド ファイアウォール ポリシー

- **階層**: グローバル セキュア アクセス > Secure > クラウド ファイアウォール ポリシー
- **英語表記**: Global Secure Access > Secure > Cloud firewall policies
- **機能内容**: 2026年GAのGSAクラウドファイアウォール。リモートネットワーク経由で取得したインターネットトラフィックに対し、5タプル(送信元/宛先IP・ポート・プロトコル)ベースの許可/ブロックルールを適用する。調査済みリストのSecure配下(セキュリティプロファイル等)から漏れている。
- **主な設定値と違い**: ファイアウォールポリシーの作成(既定アクションAllow/Block)、5タプルルールの定義、セキュリティプロファイルへのリンクと優先度設定を行う。ポリシーはプロファイルにリンクして初めて適用される。
- **推奨される設定（想定）**: 拠点(リモートネットワーク)接続を使う場合のみ対象となるため、導入時にWebコンテンツフィルタリングと役割分担を整理して設計するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「グローバル セキュア アクセス」>「Secure」>「Cloud firewall policies」。適用は「Secure」>「セキュリティ プロファイル」からポリシーをリンク。
- **備考**: 日本語表記未確認。Microsoft Entra Internet Accessライセンス前提。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-cloud-firewall>

### 145. Settings > Explicit Forward Proxy

- **階層**: グローバル セキュア アクセス > Settings > Explicit Forward Proxy
- **英語表記**: Global Secure Access > Settings > Explicit Forward Proxy
- **機能内容**: 2026年プレビューの明示的フォワードプロキシ。GSAクライアントを導入できないVDI・キオスク・Linuxデスクトップ・BYOD等で、PACファイルによるブラウザー設定経由でEntra Internet Accessの保護を適用する。セッション管理ページ内のタブとして追加されており左ペイン一覧に現れない。
- **主な設定値と違い**: EFPの有効化、PACファイル配布(Intuneポリシー連携)、対象トラフィックの構成を行う。「All internet resources」トラフィック転送プロファイルの対象外である点が既存クライアント方式との違い。
- **推奨される設定（想定）**: クライアント導入不可端末が実在する場合の補完手段として位置付け、まず対象端末の洗い出しから始めるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター「グローバル セキュア アクセス」>「Settings」>「セッション管理(Session management)」>「Explicit Forward Proxy」タブ。
- **備考**: プレビュー。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-explicit-forward-proxy>

---

## 詳細情報とサポート（Learn & support）

### 146. 詳細情報とサポート

- **階層**: 詳細情報とサポート
- **英語表記**: Learn & support
- **機能内容**: Entra管理センター左ペイン下部に既定で表示されるメニュー。Microsoft Learnのドキュメントやサポートへの導線を提供する。近接する「問題の診断と解決(Diagnose & solve problems)」からは一般的な問題のトラブルシューティングと新規サポートリクエストの作成が行える。
- **主な設定値と違い**: 設定項目なし(リンク・導線のみ)。
- **推奨される設定（想定）**: 該当なし。
- **備考**: Learnのentra-admin-center記事にLearn & supportメニューのスクリーンショットあり(2026-06版)。メニュー内リンクの全量と日本語表記の細部は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/entra-admin-center>

---

## Backup and recovery

### 147. 概要

- **階層**: Backup and recovery > 概要
- **英語表記**: Backup and recovery > Overview
- **機能内容**: 2026年3月にプレビュー、6月にGAとなったテナント標準搭載のバックアップ/リカバリ機能の入口。ユーザー・グループ・アプリ・サービスプリンシパル・条件付きアクセスポリシー・ネームドロケーション・認証/認可ポリシー・Agent IDを1日1回自動バックアップし、最大7日分保持する。管理者を含む誰もバックアップの停止・削除・改変ができない設計。
- **主な設定値と違い**: 本ページ自体は要約表示のみで設定項目なし。バックアップは既定で常時有効(オフ不可)。P1/P2ライセンス保有テナントで1日1回・7日保持(発表当初は5日、現行ドキュメントは7日)。
- **推奨される設定（想定）**: 設定操作は不要だが、障害・誤削除時の復旧手段として存在を把握し、復旧手順を運用文書に組み込んでおくのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Microsoft Entra管理センター(entra.microsoft.com)の左ナビゲーション最下部付近の「Backup and recovery」を選択→「Overview」。調査済みリストに存在しない新設の独立セクション。閲覧はMicrosoft Entra Backup Readerロール以上。
- **備考**: 日本語表記未確認(新設のため英語表示の可能性あり)。ワークフォーステナントのみ対応。2026年6月GA。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/backup/overview>

### 148. バックアップ

- **階層**: Backup and recovery > バックアップ
- **英語表記**: Backup and recovery > Backups
- **機能内容**: 直近7日分の自動バックアップ(スナップショット)の一覧を参照するページ。どの時点のバックアップが利用可能かを確認し、差分レポート作成や回復ジョブの起点にする。
- **主な設定値と違い**: 設定項目はなく一覧参照のみ。バックアップの取得頻度・保持期間は変更不可。
- **推奨される設定（想定）**: 回復を行う前に必ず対象バックアップを特定し、差分レポートで変更内容を確認してから回復するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター左ナビ「Backup and recovery」>「Backups」。閲覧はMicrosoft Entra Backup Reader以上。
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/backup/overview>

### 149. 差分レポート

- **階層**: Backup and recovery > 差分レポート
- **英語表記**: Backup and recovery > Difference Reports
- **機能内容**: 選択したバックアップ時点と現在のテナント状態を比較し、変更された属性やリンク(グループメンバーシップ等)を一覧化するレポートを作成・閲覧するページ。ハイブリッド構成ではAD DS同期オブジェクトの変更検知にも利用できる。
- **主な設定値と違い**: レポート作成時に比較対象のバックアップとオブジェクト範囲を選択する。レポート作成(書き込み操作)はMicrosoft Entra Backup Administratorが必要で、Backup Readerは閲覧のみ。
- **推奨される設定（想定）**: インシデント対応時はまず差分レポートで影響範囲を把握し、回復対象を最小限に絞るのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター左ナビ「Backup and recovery」>「Difference Reports」。
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/backup/overview>

### 150. 回復履歴

- **階層**: Backup and recovery > 回復履歴
- **英語表記**: Backup and recovery > Recovery History
- **機能内容**: 実行済み・実行中の回復(リカバリ)操作の履歴を参照するページ。全対応オブジェクト・オブジェクト種別・特定オブジェクトID単位での回復ジョブの状態を確認できる。
- **主な設定値と違い**: 履歴参照のみ。回復ジョブの起動はMicrosoft Entra Backup Administrator(Global Administratorに包含)が必要。ハード削除済みオブジェクトの再作成は非対応。
- **推奨される設定（想定）**: 回復操作は影響が大きいため、実行前に差分レポートの確認と関係者への周知を行うのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター左ナビ「Backup and recovery」>「Recovery History」。
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/backup/overview>

---

## Security Copilot agents

### 151. Security Copilot agents

- **階層**: Security Copilot agents
- **機能内容**: 新しいホームエクスペリエンスの左メニューに追加されたSecurity Copilotエージェントのハブページ。条件付きアクセス最適化エージェント等のエージェントのタイル表示・起動・設定を行う。Security Copilotのセキュリティコンピューティングユニット(SCU)がプロビジョニング済みの場合に利用可能。
- **主な設定値と違い**: エージェント毎に有効化/自動実行/通知等の設定を持つ。SCU未購入テナントでは利用不可(案内表示のみの可能性)。SCUは1ユニット以上のプロビジョニングで月額課金が発生し、エージェントを止めても課金は続く。
- **推奨される設定（想定）**: SCU課金が伴うため、コスト見積りと対象エージェントの選定を行った上で有効化するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センターの新ホームページで「Go to agents」カード、または左メニューの「Security Copilot agents」を選択。調査済みリストに存在しない左ペイン項目。
- **備考**: 日本語表記未確認。Security Copilot SCU保有時のみ実用可。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/security-copilot/conditional-access-agent-optimization>

### 152. 条件付きアクセス最適化エージェント

- **階層**: Security Copilot agents > 条件付きアクセス最適化エージェント
- **英語表記**: Security Copilot agents > Conditional Access Optimization Agent
- **機能内容**: 2025年プレビュー開始・その後GAとなったAIエージェント。条件付きアクセスポリシーの適用漏れ(MFA未適用ユーザー、レガシー認証やデバイスコードフローの未ブロック等)や重複ポリシーの統合候補を24時間毎にスキャンし、レポート専用モードでポリシー案を作成する。パスキー導入キャンペーンや段階的ロールアウト、ServiceNow連携(プレビュー)にも対応。
- **主な設定値と違い**: 自動実行(24時間毎)/変更トリガー実行(プレビュー)/レポート専用モードでのポリシー作成可否/Teams通知/カスタム指示・ナレッジソースの付与などを設定できる。初回有効化はSecurity Administrator、提案への対応はConditional Access AdministratorまたはSecurity Administrator、Global Reader/Security Readerは閲覧のみ。
- **推奨される設定（想定）**: P1ライセンスとSCUが前提のため、まず閲覧ロールで提案内容の品質を評価し、適用は必ずレポート専用モードから始めるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター左メニュー「Security Copilot agents」>「Conditional Access Optimization Agent」タイルの「View details」。
- **備考**: 日本語表記未確認。Entra ID P1以上+SCU必須。Intune提案にはGlobal Reader併用が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/security-copilot/conditional-access-agent-optimization>

---

## Permissions Management

### 153. Permissions Management

- **階層**: Permissions Management
- **機能内容**: マルチクラウド(Azure/AWS/GCP)の権限を可視化するCIEM製品として、かつてEntra管理センターの最上位ナビゲーションに存在した。2025年4月に新規販売終了、2025年11月1日に廃止(自動オフボード)され、現在の左ペインには表示されない。監査上は「廃止済みトップレベル項目」として記録する。
- **主な設定値と違い**: 現在は設定不可(廃止済み)。移行先としてMicrosoft Defender CSPMプランまたはパートナー(Delinea)のソリューションが案内されている。
- **推奨される設定（想定）**: 旧資料に本メニューへの言及が残っている場合は、Defender CSPM等への読み替えを行うのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: 廃止前はEntra管理センター左ナビ最上位の「Permissions Management」。現在はアクセス不可。
- **備考**: 2025年11月1日廃止。
- **参考URL**: <https://learn.microsoft.com/en-us/previous-versions/entra/permissions-management/faqs>

---

## ポータルの設定 (歯車)（Portal settings (gear icon)）

### 154. ポータルの設定 (歯車)

- **階層**: ポータルの設定 (歯車)
- **英語表記**: Portal settings (gear icon)
- **機能内容**: 画面右上の歯車アイコンから開くポータル自体の設定。左ペインには存在しないが、ディレクトリ(テナント)の切替・既定ディレクトリの指定、言語と地域、テーマ(外観)、既定ビューの設定などを行う管理上の到達点として記録する。
- **主な設定値と違い**: 「Directories + subscriptions(ディレクトリとサブスクリプション)」でスタートアップディレクトリを指定、「Appearance」でテーマ、「Language + region」で表示言語・地域書式を切り替える。設定はユーザー毎に保存されテナント設定には影響しない。
- **推奨される設定（想定）**: 複数テナントを扱う担当者は既定ディレクトリを明示設定して誤操作を防ぐのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター右上の歯車(設定)アイコンをクリック。左ペイン外・全画面共通のヘッダーバーから到達する。
- **備考**: 日本語表記未確認(パネル名は英語表示の場合あり)。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/entra-admin-center>

---

## Microsoft Security Copilot (上部バー)（Copilot in Microsoft Entra (top bar)）

### 155. Microsoft Security Copilot (上部バー)

- **階層**: Microsoft Security Copilot (上部バー)
- **英語表記**: Copilot in Microsoft Entra (top bar)
- **機能内容**: Entra管理センターの上部バーのCopilotボタンから起動する埋め込み型のSecurity Copilotチャット。サインイン調査(なぜMFAを求められたか等)、リスクユーザーの要約、条件付きアクセスポリシーの適用状況の質問応答などを画面を離れずに行える。左ペインに現れないため漏れとして記録する。
- **主な設定値と違い**: 機能自体のオン/オフはSecurity Copilot側のプロビジョニング(SCU購入とアクセス割り当て)に依存する。SCU未購入テナントではボタンが機能しないか表示されない。応答範囲は操作者のEntraロール権限に従う。
- **推奨される設定（想定）**: SCU課金が前提のため、利用する場合は対象管理者を限定してアクセスを割り当てるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Entra管理センター上部バーのCopilotアイコンを選択(Security Copilot SCUプロビジョニング済みテナントのみ)。
- **備考**: 日本語表記未確認。ライセンス(SCU)依存で表示が変わる項目。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/security-copilot/security-copilot-in-entra>
