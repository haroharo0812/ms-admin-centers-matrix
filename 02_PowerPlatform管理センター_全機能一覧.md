# Power Platform 管理センター 全機能一覧（128項目）

- **ポータルURL**: https://admin.powerplatform.microsoft.com
- **情報基準日**: 2026年8月時点の公開情報（Microsoft Learn・Message Center告知等）
- **収載数**: 128項目（うち「未確認」を含む項目 99件）
- **利用上の前提**: 00_README.md の「利用上の前提」を参照（公開情報ベースの机上調査・実機未確認）

## 目次（階層1）

- Home … 2項目
- アクション（Actions） … 5項目
- 管理（Manage） … 60項目
- セキュリティ（Security） … 14項目
- Copilot … 8項目
- 監視（Monitor） … 6項目
- 展開（Deployment） … 5項目
- ライセンス（Licensing） … 17項目
- サポート（Support） … 3項目
- 設定 (歯車アイコン)（Settings (gear icon)） … 5項目
- 管理センターのリンク（Admin center links） … 3項目

---

## Home

### 1. Advisor (card)

- **階層**: Home > Advisor (card)
- **機能内容**: ホームページに自動でピン留めされるカードで、アクション(Actions)ページの上位推奨事項を表示する。テナントは週次でスキャンされ、各推奨の[View details]で詳細、[View recommendations]でアクションページ全体へ遷移できる。
- **主な設定値と違い**: 設定項目なし（表示・遷移のみ）。ホームのカスタマイズとしてカードの削除・[+ Add cards]による再追加が可能。
- **推奨される設定（想定）**: 該当なし（閲覧用カード）。推奨事項の見落とし防止の観点では、削除した場合も[+ Add cards]で再追加しておくのが良いと想定する。
- **備考**: ホームをカスタマイズ済みの場合はカードが表示されないことがあり、[+ Add cards]から追加する。日本語UI名はLearn日本語版で未確認。Teamsに週次サマリーカードを受け取るにはTeamsのPower Appsアプリのインストールが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-advisor>

### 2. + Add cards / ホームのカスタマイズ

- **階層**: Home > + Add cards / ホームのカスタマイズ
- **英語表記**: Home > + Add cards / Home customization
- **機能内容**: ホームページはカードの追加・削除・ドラッグによる並べ替えでカスタマイズできる。Advisorカードを削除した場合やカスタマイズ済みの場合は[+ Add cards]から再追加する。テーマ・言語・タイムゾーンの変更もホームの設定から行える。
- **主な設定値と違い**: [+ Add cards]で表示カードを選択、ドラッグで配置変更。カード毎に削除可能。
- **推奨される設定（想定）**: Advisorカードとサービス正常性系のカードを常設しておくのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[Home]>ページ右上付近の[+ Add cards](カード未追加/削除時に表示)。
- **備考**: 日本語表記未確認。リストにはAdvisorカードのみ収載でカードカスタマイズ機構が未収載だった。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/power-platform-advisor>

---

## アクション（Actions）

### 3. Recommendations > Security

- **階層**: アクション > Recommendations > Security
- **英語表記**: Actions > Recommendations > Security
- **機能内容**: アクションページの推奨カテゴリの一つで、テナントのセキュリティ改善に関するシステム生成の推奨事項を表示する。推奨の詳細パネルには重要性・対応方法・手順・影響リソースが示され、インライン実行やPower Automate/PowerShell(Power Platform for Admin V2コネクタ)による自動実行、Teams共有ができる。
- **主な設定値と違い**: 設定項目なし（推奨の実行・却下・共有等の操作のみ）。セキュリティ推奨は却下(Dismiss)が可能で、却下時は理由を選択する。却下済みはDismissed recommendationsタブから再アクティブ化できる。
- **推奨される設定（想定）**: アクティブな推奨を定期確認し、別手段で対応済み・非該当のものは理由を付けて却下する運用が良いと想定する（Learn記載の運用方法）。
- **備考**: 推奨の全詳細・実行はマネージド環境のみ（非マネージド環境はロックアイコン/バナー表示）。マネージド環境化後、詳細表示まで最大72時間。日本語UI名未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-advisor>

### 4. Recommendations > Operational efficiency

- **階層**: アクション > Recommendations > Operational efficiency
- **英語表記**: Actions > Recommendations > Operational efficiency
- **機能内容**: 運用効率の改善（未使用リソースの整理等）に関する推奨カテゴリ。推奨ごとに影響リソースの一覧とトレンドが表示され、インライン実行や自動実行、Teams共有に対応する。
- **主な設定値と違い**: 設定項目なし（操作のみ）。非セキュリティ系の推奨は最長2か月のスヌーズが可能で、Snoozed recommendationsタブから解除できる。スヌーズ中は推奨の更新が停止する。
- **推奨される設定（想定）**: 未使用アプリ等の削除を伴う推奨は、Admin V2コネクタのフローで所有者へ事前通知してから実行する運用が良いと想定する（Learn記載の例）。
- **備考**: 実行はマネージド環境のみ。日本語UI名未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-advisor>

### 5. Recommendations > Licensing and capacity

- **階層**: アクション > Recommendations > Licensing and capacity
- **英語表記**: Actions > Recommendations > Licensing and capacity
- **機能内容**: ライセンスと容量に関する推奨カテゴリ。推奨の詳細パネルから対象リソースを確認し、インライン実行・自動実行・共有・スヌーズ（非セキュリティ推奨、最長2か月）ができる。
- **主な設定値と違い**: 設定項目なし（操作のみ）。
- **推奨される設定（想定）**: 該当なし（推奨内容に応じ個別判断）。Get Recommendation Resourcesアクションでの定期エクスポートによる棚卸しが良いと想定する（Learn記載のエクスポート手順）。
- **備考**: 実行はマネージド環境のみ。日本語UI名未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-advisor>

### 6. Recommendations > Performance

- **階層**: アクション > Recommendations > Performance
- **英語表記**: Actions > Recommendations > Performance
- **機能内容**: アプリ等のパフォーマンス改善に関する推奨カテゴリ。推奨の詳細パネルから対象リソースを確認し、インライン実行・自動実行・共有・スヌーズ（最長2か月）ができる。
- **主な設定値と違い**: 設定項目なし（操作のみ）。
- **推奨される設定（想定）**: 該当なし（推奨内容に応じ個別判断）。
- **備考**: 実行はマネージド環境のみ。日本語UI名未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-advisor>

### 7. Action history

- **階層**: アクション > Action history
- **英語表記**: Actions > Action history
- **機能内容**: アクションページから手動で実行したアクションと、Power Platform for Admin V2コネクタの自動アクションで実行された履歴を表示するページ。Power Platform管理者は自分および他の管理者（テナント/環境管理者）の履歴を閲覧でき、環境管理者は自分の履歴のみ閲覧できる。
- **主な設定値と違い**: 設定項目なし（表示のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧用）。
- **備考**: 日本語UI名未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-advisor>

---

## 管理（Manage）

### 8. 環境 > 設定 > 製品

- **階層**: 管理 > 環境 > 設定 > 製品
- **英語表記**: Manage > Environments > Settings > Product
- **機能内容**: 環境単位の製品関連設定カテゴリ。配下のFeatures(機能)ではCopilot関連、Dataverse検索、TDSエンドポイント、Power Appsコンポーネントフレームワーク、非管理カスタマイズのブロック等、アプリの見え方・動作に関わる多数のトグルを管理する。他にBehavior/Languages/Privacy + Security等のサブ項目がある。
- **主な設定値と違い**: 主要（Features）: Copilotプレビュー機能(既定オン)/Dataverse検索(既定オフ)/TDSエンドポイント(既定オン)・ユーザーレベルアクセス制御(既定オフ)/コード コンポーネント公開許可(既定オフ)/Block unmanaged customizations(既定オフ)等。他にモダングリッド、ホストRPA、Fabricリンク等多数。
- **推奨される設定（想定）**: 既定値を基本とし、開発・サンドボックス環境ではFabricリンク等のデータ露出につながる機能の無効化を検討するのが良いと想定する（Learnに管理者向けの縮退例の記載あり）。運用環境ではBlock unmanaged customizationsの有効化がALM健全化に有効と想定する（Microsoft説明）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→コマンドバーの[設定]→[製品]を展開して各サブ項目を選択
- **備考**: 「製品」「機能」はLearn日本語版で確認済み。他サブ項目（Behavior/Languages/Privacy + Security等）の日本語名は未確認。設定の変更にはSystem Administratorセキュリティロール相当が必要。一部設定はリージョンのリリース状況により未提供の場合あり。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/settings-features>

### 9. 環境 > Settings > Business

- **階層**: 管理 > 環境 > Settings > Business
- **英語表記**: Manage > Environments > Settings > Business
- **機能内容**: 業務基盤データの設定カテゴリ。休業日(Business closures)、カレンダー、通貨(Currencies)、会計年度(Fiscal year)等、モデル駆動型アプリ/Dynamics 365アプリで使用する組織の業務設定を管理する。
- **主な設定値と違い**: 主要: 通貨の追加（製品カタログ価格や取引に使用）、会計年度の期間・表示形式、休業日の登録等。
- **推奨される設定（想定）**: 該当なし（業務要件に応じて設定する項目のため状況依存）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[ビジネス]（Business）を展開
- **備考**: カテゴリ・サブ項目の日本語名は未確認。Dataverse環境（Dynamics 365アプリなし）ではCurrenciesページが空白になる場合があるとLearnに記載あり。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/set-up-business-management-options>

### 10. 環境 > Settings > Users + permissions

- **階層**: 管理 > 環境 > Settings > Users + permissions
- **英語表記**: Manage > Environments > Settings > Users + permissions
- **機能内容**: 環境のユーザーとアクセス権の管理カテゴリ。ユーザー、チーム、セキュリティロール、列セキュリティプロファイル(Column security profiles)、階層セキュリティ、部署(Business units)、職位(Positions)、アプリケーションユーザーを管理する。
- **主な設定値と違い**: 設定値というよりロール割当・メンバーシップ管理等の操作が中心（ユーザー作成、セキュリティロール割当、アプリケーションユーザー管理、列レベルセキュリティ、階層セキュリティ等）。
- **推奨される設定（想定）**: 最小特権の原則でセキュリティロールを割り当て、System Administratorロールの保有者数を抑えるのが良いと想定する（セキュリティページでは管理者が多い環境（20人超等）に推奨事項が表示される）。運用は情報システム部門の確認と指示の上で行う想定。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[Users + permissions]を展開
- **備考**: 日本語表記未確認。これらのセキュリティ設定はPower Platform管理センターで管理される（Learn: Manage Microsoft Dataverse settingsに一覧記載）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/admin-settings>

### 11. 環境 > Settings > Data management

- **階層**: 管理 > 環境 > Settings > Data management
- **英語表記**: Manage > Environments > Settings > Data management
- **機能内容**: 環境のデータ管理カテゴリ。重複検出ルールと重複検出ジョブ、一括削除(Bulk deletion)、データインポート、サンプルデータ等を管理する。監査ログ削除ジョブの状態確認も[Data management]>[Bulk deletion]で行う。
- **主な設定値と違い**: 主要: 重複検出の有効/無効と検出ルールの作成・公開、一括削除ジョブの作成（定期実行可）、インポートテンプレートのダウンロード、サンプルデータの追加/削除等。
- **推奨される設定（想定）**: ストレージ容量の最適化の観点で、不要データの一括削除ジョブの定期実行を検討するのが良いと想定する（Learnのストレージ解放ガイダンス）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[Data management]を展開
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/delete-bulk-records>

### 12. 環境 > Settings > Audit and logs

- **階層**: 管理 > 環境 > Settings > Audit and logs
- **英語表記**: Manage > Environments > Settings > Audit and logs
- **機能内容**: Dataverse監査の設定カテゴリ。監査設定(Audit settings)で監査の開始/停止、アクセスのログ、読み取りログ(Purviewへ送信)、ログの保持期間を設定する。監査ログ管理（削除）とシステムジョブの確認も配下にある。
- **主な設定値と違い**: Start Auditing(監査の開始/停止)/Log access(サインイン等のアクセス記録)/Read logs(Microsoft Purviewへ送信)。保持期間は既定Forever(無期限)、カスタムは最大24,855日。ログ削除は「テーブル別」「アクセスログ全削除」「指定日以前の全ログ」の3方式。
- **推奨される設定（想定）**: 監査の有効化が良いと想定する（セキュリティページでは監査オフの環境に推奨事項が表示される）。保持期間は組織のデータ保持ポリシーに合わせて設定し、無期限のままにする場合はログ容量消費に注意するのが良いと想定する。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[Audit and logs]を展開→[Audit settings]
- **備考**: 日本語表記未確認。監査設定の変更にはSystem Administrator/System Customizer相当が必要。Read logs(アクティビティログ)の表示にはOfficeライセンス要件あり。アクセス/アクティビティログのPurview送信は運用(production)環境のみ。保持期間はCMK(顧客管理キー)暗号化環境では利用不可。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/manage-dataverse-auditing>

### 13. 環境 > Settings > Email

- **階層**: 管理 > 環境 > Settings > Email
- **英語表記**: Manage > Environments > Settings > Email
- **機能内容**: 電子メール処理の設定カテゴリ。Email settings(電子メール設定)、Server profiles(サーバープロファイル)、Mailboxes(メールボックス)から成り、Exchangeとのサーバー側同期や承認済みユーザー/キューの制御、添付サイズ等を管理する。
- **主な設定値と違い**: 主要: 承認済みユーザーのみ処理(既定オン)/承認済みキューのみ処理(既定オン)、添付ファイル最大サイズ(既定5,120KB・最大131,072KB)、同期方法(サーバープロファイル、受信/送信メール、予定/連絡先/タスクの同期手段)、通知(エラー/警告/情報)、未解決の受信者への送信可否(既定オフ)等。
- **推奨される設定（想定）**: 「承認済みユーザー/キューのみ処理」は既定のオン維持が良いと想定する（既定値であり、管理者が承認したメールアドレスのみ処理するセキュリティ上の仕組みのため）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[電子メール]を展開
- **備考**: 日本語名未確認（カテゴリ「電子メール」の表記は入力情報に基づく）。設定変更にはSystem Administrator/System Customizer相当が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/settings-email>

### 14. 環境 > Settings > Encryption

- **階層**: 管理 > 環境 > Settings > Encryption
- **英語表記**: Manage > Environments > Settings > Encryption
- **機能内容**: Data encryption(データ暗号化)ページ。顧客エンゲージメントアプリが機微情報の既定列（ユーザー名・メールパスワード等）に用いるSQL Serverセルレベル(列レベル)暗号化のキーを管理する。すべての新規/アップグレード組織で既定有効であり、無効化はできない。
- **主な設定値と違い**: 暗号化キーの表示(Show Encryption Key)と変更(Change Encryption Key)のみ。オン/オフの切替は不可。
- **推奨される設定（想定）**: 暗号化キーをコピーし、暗号化されたドライブ上の安全な場所に保管するのが良いと想定する（Learnで強く推奨。既定のパスフレーズはUnicodeのためUnicode対応形式で保存）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[Encryption]→[Data encryption]
- **備考**: 日本語表記未確認。操作にはSystem Administratorが必要。環境データベース全体の保存時暗号化(TDE)や顧客管理キー(CMK)は別機能（セキュリティ>データ保護とプライバシー側）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/data-encryption>

### 15. 環境 > Settings > Templates

- **階層**: 管理 > 環境 > Settings > Templates
- **英語表記**: Manage > Environments > Settings > Templates
- **機能内容**: テンプレートの管理カテゴリ。ドキュメントテンプレート(Word/Excel)のアップロード・管理、差し込み印刷テンプレート、データインポート用テンプレートのダウンロード等を行う。
- **主な設定値と違い**: 設定値というよりテンプレートのアップロード・管理操作が中心（[設定]>[テンプレート]>[ドキュメント テンプレート]等）。
- **推奨される設定（想定）**: 該当なし（業務要件に応じた運用項目）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[Templates]を展開
- **備考**: 日本語表記未確認。新UIでの構成の全量は未確認（Learn各記事でSettings > Templates配下のDocument templates/Mail merge templates/データインポートテンプレートの導線を確認）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/analyze-your-data-with-excel-templates>

### 16. 環境 > Settings > Integration

- **階層**: 管理 > 環境 > Settings > Integration
- **英語表記**: Manage > Environments > Settings > Integration
- **機能内容**: 外部サービスとの統合関連の設定カテゴリとされるが、新UIでの構成・配下項目はMicrosoft Learnで確認できなかった。
- **主な設定値と違い**: 未確認。
- **推奨される設定（想定）**: 該当なし（内容未確認のため）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[Integration]を展開
- **備考**: 未確認（本調査ではLearn上で該当カテゴリの構成を確認できず）。日本語表記未確認。

### 17. 環境 > Settings > Resources

- **階層**: 管理 > 環境 > Settings > Resources
- **英語表記**: Manage > Environments > Settings > Resources
- **機能内容**: All legacy settings(旧Webクライアントのシステム設定に相当する全レガシー設定。全般/書式/電子メール/Outlook/監査等のタブ)への入口と、Dynamics 365 App for Outlookの管理を提供するカテゴリ。組織全体の管理設定はレガシーから管理センター/環境設定アプリへ移行が進められている。
- **主な設定値と違い**: レガシーのシステム設定各タブに多数の設定あり（新UI未移行分の受け皿）。Advanced Settingsリダイレクトの動作は環境のFeatures設定「Environment settings behavior」(既定オン)で制御。
- **推奨される設定（想定）**: 新UIまたはPower Platform環境設定アプリで管理可能な設定はそちらで管理するのが良いと想定する（Microsoftがレガシーからの移行を進めているため）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境を選択→[設定]→[Resources]を展開→[All legacy settings]等
- **備考**: 日本語表記未確認。操作にはSystem Administrator/System Customizer相当が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/admin-settings>

### 18. 環境 > 環境の詳細 > リソース > Power Pages サイト

- **階層**: 管理 > 環境 > 環境の詳細 > リソース > Power Pages サイト
- **英語表記**: Manage > Environments > Environment details > Resources > Power Pages sites
- **機能内容**: 選択した環境にインストールされたPower Pagesサイトの一覧・管理画面。サイトの種類(Production/Trial(残n日)/アドオン)と状態(Configured/Suspended/Not configured)を確認でき、[Manage]からサイト詳細の構成へ進む。
- **主な設定値と違い**: 設定項目なし（一覧表示とManage等の操作。サイト個別の構成はサイト詳細ページ側で実施）。
- **推奨される設定（想定）**: 該当なし（一覧・管理画面）。トライアルサイトは期限切れで停止(Suspended)後7日で削除されるため、継続利用するサイトは期限前に運用サイトへ変換するのが良いと想定する（Learn記載の仕様）。
- **呼び出し手順・表示条件**: [管理]→[環境]→環境名を選択して環境の詳細ページを開く→右側[リソース]→[Power Pages sites]
- **備考**: 閲覧はサイトのある環境のSystem Administrator、テナント全体はサービス管理者(Power Platform管理者/Dynamics 365管理者)。
- **参考URL**: <https://learn.microsoft.com/en-us/power-pages/admin/power-platform-admin-center>

### 19. 環境グループ

- **階層**: 管理 > 環境グループ
- **英語表記**: Manage > Environment groups
- **機能内容**: マネージド環境を論理グループ（フォルダーのような単位）にまとめ、ルールで統一的なガバナンス設定を一括適用するページ。ルールを公開するとグループ内環境の該当設定はロック(読み取り専用)され、環境ローカルの管理者は変更できなくなる。既定環境ルーティングの配置先グループとしても指定できる。
- **主な設定値と違い**: グループの作成/削除、環境の追加/削除、ルールの構成と公開。ルールには共有制限(sharing limits)、メーカー歓迎コンテンツ、ソリューションチェッカー、利用状況インサイト、バックアップ保持、生成AI設定等が含まれる。未構成のルールは環境レベルで管理される。環境ごとの例外は不可、グループの入れ子・重複所属も不可。
- **推奨される設定（想定）**: 環境ルーティングで作成される個人開発者環境は専用グループ（例: Personal Productivity）に自動配置し、共有制限等のルールを適用するのが良いと想定する（Learn記載のベストプラクティス）。
- **備考**: マネージド環境のみ追加可能（Dataverseなし環境は選択不可。非マネージドのDataverse環境は追加時に自動アップグレード可）。テナント管理者(Power Platform管理者)が操作。ルール公開時の上書き挙動（既存の環境レベル設定がグループ値に置換）に注意。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/environment-groups>

### 20. テナント設定 > アドオン容量の割り当て

- **階層**: 管理 > テナント設定 > アドオン容量の割り当て
- **英語表記**: Manage > Tenant settings > Add-on capacity assignments
- **機能内容**: アドオン容量を環境に割り当てられるユーザーの範囲を制御するテナント設定。
- **主な設定値と違い**: 割り当て可能な管理者の範囲を制御（選択肢の詳細はLearnのcapacity-add-onページ参照）。
- **推奨される設定（想定）**: 容量管理の一元化の観点から、割り当ては情報システム部門のテナント管理者に限定するのが良いと想定する（一般的なガバナンス観点）。
- **備考**: テナント設定へのアクセスはGlobal Administrator/Power Platform Administrator/Dynamics 365 Administratorのみ。選択肢の詳細値は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 21. テナント設定 > その他のCopilotのフィードバック

- **階層**: 管理 > テナント設定 > その他のCopilotのフィードバック
- **英語表記**: Manage > Tenant settings > Additional Copilot feedback
- **機能内容**: Power PlatformのCopilot・生成AI機能利用時に、ユーザーが追加のフィードバックデータをMicrosoftへ共有できるようにするテナント設定。
- **主な設定値と違い**: オン/オフ。オンにするとフィードバックに追加データを添付して共有できる。
- **推奨される設定（想定）**: 機密データの外部共有を避けたい場合はオフが良いと想定する（データ保護の一般的観点。状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 22. テナント設定 > AI Builder クレジット

- **階層**: 管理 > テナント設定 > AI Builder クレジット
- **英語表記**: Manage > Tenant settings > AI Builder credits
- **機能内容**: AI Builderクレジットが割り当てられていない環境が、テナントの未割当クレジットを使用してAI Builderアクションを実行できるようにするテナント設定。
- **主な設定値と違い**: オン/オフ。オフにするとクレジットを明示的に割り当てた環境のみAI Builderを実行できる。
- **推奨される設定（想定）**: クレジット消費を環境単位で厳密に管理したい場合はオフ+明示割当が良いと想定する（状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 23. テナント設定 > 分析

- **階層**: 管理 > テナント設定 > 分析
- **英語表記**: Manage > Tenant settings > Analytics
- **機能内容**: テナントレベル分析を有効化するテナント設定。セキュリティページのスコアカード・推奨事項や各種テナントレベルレポートのデータ前提条件となる。
- **主な設定値と違い**: オン/オフ。オンでテナント全体の分析データが収集・表示される。
- **推奨される設定（想定）**: セキュリティスコアの表示にはテナント全体の分析が必須のため、オンにするのが良いと想定する（Learn: 有効化後ページ反映まで最大24時間）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 24. テナント設定 > Power Appsの自動要求ポリシー

- **階層**: 管理 > テナント設定 > Power Appsの自動要求ポリシー
- **英語表記**: Manage > Tenant settings > Auto-claim policies for Power Apps
- **機能内容**: Power Appsライセンスの自動要求(オートクレーム)ポリシーを適用する場所を制御するテナント設定。
- **主な設定値と違い**: ポリシーの適用対象の制御（選択肢の詳細は未確認）。
- **推奨される設定（想定）**: 該当なし（ライセンス管理方針に依存する状況依存項目）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 25. テナント設定 > Power Automateの自動要求ポリシー

- **階層**: 管理 > テナント設定 > Power Automateの自動要求ポリシー
- **英語表記**: Manage > Tenant settings > Auto-claim policies for Power Automate
- **機能内容**: Power Automateライセンスの自動要求(オートクレーム)ポリシーを適用する場所を制御するテナント設定。
- **主な設定値と違い**: ポリシーの適用対象の制御（選択肢の詳細は未確認）。
- **推奨される設定（想定）**: 該当なし（ライセンス管理方針に依存する状況依存項目）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 26. テナント設定 > 基本的なCopilotフィードバック

- **階層**: 管理 > テナント設定 > 基本的なCopilotフィードバック
- **英語表記**: Manage > Tenant settings > Basic Copilot feedback
- **機能内容**: Power AppsでCopilotを利用する際に、ユーザーがMicrosoftへフィードバックを送信できるようにするテナント設定。
- **主な設定値と違い**: オン/オフ。
- **推奨される設定（想定）**: 該当なし（フィードバック方針に依存。状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 27. テナント設定 > キャンバス アプリの分析情報

- **階層**: 管理 > テナント設定 > キャンバス アプリの分析情報
- **英語表記**: Manage > Tenant settings > Canvas app insights
- **機能内容**: キャンバスアプリのユーザーがアプリのインサイト(Application Insights連携)を収集できるようにするテナント設定。
- **主な設定値と違い**: オン/オフ。
- **推奨される設定（想定）**: アプリの品質改善のためオン運用が一般的と考えられるが、テレメトリ方針に依存するため状況依存と想定する。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 28. テナント設定 > カタログ割り当て

- **階層**: 管理 > テナント設定 > カタログ割り当て
- **英語表記**: Manage > Tenant settings > Catalog Assignments
- **機能内容**: Power Platformカタログの割り当てを作成・管理できるユーザーを制御するテナント設定。
- **主な設定値と違い**: 作成・管理可能なユーザー範囲の制御（選択肢の詳細は未確認）。
- **推奨される設定（想定）**: 該当なし（詳細未確認のため）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 29. テナント設定 > Bingを介してPower AutomateのCopilot支援

- **階層**: 管理 > テナント設定 > Bingを介してPower AutomateのCopilot支援
- **英語表記**: Manage > Tenant settings > Copilot help assistance in Power Automate via Bing
- **機能内容**: Power AutomateのCopilot拡張ヘルプ機能が、Bing検索を通じて製品ドキュメントに基づく回答を強化することを許可するテナント設定。
- **主な設定値と違い**: オン/オフ。オンでBing検索による回答強化が有効。
- **推奨される設定（想定）**: 外部検索(Bing)への送信を避けたい場合はオフが良いと想定する（データ保護の一般的観点。状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 30. テナント設定 > Power Apps の Copilot (プレビュー)

- **階層**: 管理 > テナント設定 > Power Apps の Copilot (プレビュー)
- **英語表記**: Manage > Tenant settings > Copilot in Power Apps (preview)
- **機能内容**: アプリを作成するユーザー向けのCopilotプレビュー機能を有効化するテナント設定。
- **主な設定値と違い**: オン/オフ。
- **推奨される設定（想定）**: プレビュー機能のため、運用環境での本格利用前に評価環境で検証するのが良いと想定する（プレビューの補足利用条件が適用されるため）。
- **備考**: プレビュー設定。一般提供済みのCopilot機能は既定でオンであり、無効化にはサポートへの連絡が必要（環境のFeatures設定のLearn記載）。既定値未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 31. テナント設定 > Copilot Studio 作成者

- **階層**: 管理 > テナント設定 > Copilot Studio 作成者
- **英語表記**: Manage > Tenant settings > Copilot Studio authors
- **機能内容**: Copilot Studioを使用できるユーザーをセキュリティグループで限定できるようにするテナント設定。
- **主な設定値と違い**: セキュリティグループの選択（未指定時の挙動はLearn上で未確認）。
- **推奨される設定（想定）**: 段階展開・統制の観点で、作成者を承認済みのセキュリティグループに限定するのが良いと想定する（状況依存）。
- **備考**: 詳細(未指定時の既定挙動)は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 32. テナント設定 > カスタマー ロックボックス

- **階層**: 管理 > テナント設定 > カスタマー ロックボックス
- **英語表記**: Manage > Tenant settings > Customer Lockbox
- **機能内容**: マネージド環境向けにカスタマーロックボックスポリシーを有効化するテナント設定。有効化すると、Microsoftエンジニアが顧客データへアクセスする必要が生じた際に、Power Platform管理者による承認/拒否が必須になる。
- **主な設定値と違い**: 有効/無効。有効化はテナント単位だが、適用はマネージド環境のみ。要求は4日以内に承認しないと期限切れ、承認後のアクセスは8時間で自動失効。全環境への反映に最大24時間。
- **推奨される設定（想定）**: 規制・コンプライアンス要件がある場合は有効化が良いと想定する（Microsoftのデータアクセス統制強化策）。承認遅延がサポート対応の遅延につながる点、利用ユーザーにM365 E5等のライセンス要件がある点に留意。
- **備考**: マネージド環境のみ適用(*)。Power Platform管理者が有効化。対象外サービス・除外事項あり（Azure OpenAI由来機能等）。テナント間移行時は一時無効化が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/about-lockbox>

### 33. テナント設定 > Dynamics 365 Copilot と Power Platform Copilot AI 機能のデータ共有

- **階層**: 管理 > テナント設定 > Dynamics 365 Copilot と Power Platform Copilot AI 機能のデータ共有
- **英語表記**: Manage > Tenant settings > Data sharing for Dynamics 365 Copilot and Power Platform Copilot AI Features
- **機能内容**: Dynamics 365 Copilot/Power Platform Copilot AI機能の入力・出力・テレメトリをMicrosoftが収集し、人によるレビューを含めてモデル・機能の構築/改善/検証に使用することを許可するテナント設定。
- **主な設定値と違い**: オン/オフ。既定は無効(オフ)。
- **推奨される設定（想定）**: 既定どおり無効のまま維持するのが良いと想定する（既定値であり、業務データの外部利用を避けるデータ保護の観点）。
- **備考**: 既定は無効（Learn明記）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 34. テナント設定 > データ ポリシーのデスクトップ フロー アクション

- **階層**: 管理 > テナント設定 > データ ポリシーのデスクトップ フロー アクション
- **英語表記**: Manage > Tenant settings > Desktop flow actions in data policies
- **機能内容**: 有効にすると、データポリシー(DLP)の作成・編集時にデスクトップフローのアクショングループが表示され、統制対象にできるテナント設定。
- **主な設定値と違い**: オン/オフ。オンでDLP編集画面にデスクトップフローアクションが表示される。
- **推奨される設定（想定）**: Power Automate for desktop(RPA)を統制対象とする場合はオンが良いと想定する（ガバナンス範囲拡大の観点）。
- **備考**: 既定値はLearn上で未確認。関連機能はプレビュー段階の記載あり(Power Automate側ドキュメント)。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 35. テナント設定 > 開発環境の割り当て

- **階層**: 管理 > テナント設定 > 開発環境の割り当て
- **英語表記**: Manage > Tenant settings > Developer environment assignments
- **機能内容**: 開発者環境を作成・管理できるユーザーを制御するテナント設定。
- **主な設定値と違い**: 作成可能なユーザー範囲の制御（全員/特定管理者等。選択肢の詳細はcontrol-environment-creation参照）。
- **推奨される設定（想定）**: 環境の乱立を防ぐ場合は範囲の限定が良いと想定する。一方で環境ルーティングと組み合わせて開発者環境の自動作成を許す設計もあり、方針に依存する（状況依存）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 36. テナント設定 > 環境ルーティング

- **階層**: 管理 > テナント設定 > 環境ルーティング
- **英語表記**: Manage > Tenant settings > Environment routing
- **機能内容**: 新規または既存のメーカー(作成者)を、共有の既定環境ではなく本人専用の開発者環境へ自動的に誘導するテナント設定。作成される環境はマネージド環境として、指定した環境グループのルールが適用済みの状態で提供できる。
- **主な設定値と違い**: オン/オフ、およびルーティング先の環境グループ指定（環境グループページの[Environment Routing]から設定）。
- **推奨される設定（想定）**: 既定環境の無秩序な利用を防ぐ観点で、オン+専用環境グループへの配置が良いと想定する（Learnのベストプラクティス記載）。
- **備考**: マネージド環境のみ適用(*)。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 37. テナント設定 > コンピューターでホストされているブラウザーの使用

- **階層**: 管理 > テナント設定 > コンピューターでホストされているブラウザーの使用
- **英語表記**: Manage > Tenant settings > Hosted browser in computer use
- **機能内容**: Copilot Studioのcomputer use機能で、Windows 365によるMicrosoftホスト型仮想マシンを使ってWebタスクの自動化やWindows組み込みアプリへのアクセスを行うことを許可するテナント設定。
- **主な設定値と違い**: オン/オフ。
- **推奨される設定（想定）**: 利用計画がない間はオフとし、PoC等で必要になった時点で有効化するのが良いと想定する（新機能の統制の一般的観点。状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 38. テナント設定 > Power Automate フロー実行の再送信

- **階層**: 管理 > テナント設定 > Power Automate フロー実行の再送信
- **英語表記**: Manage > Tenant settings > Power Automate flow run resubmission
- **機能内容**: 他のユーザーが開始した過去のフロー実行を、別のユーザーが再送信(resubmit)できるようにするテナント設定。
- **主な設定値と違い**: オン/オフ。
- **推奨される設定（想定）**: 該当なし（運用方針に依存。状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 39. テナント設定 > 製品フィードバック

- **階層**: 管理 > テナント設定 > 製品フィードバック
- **英語表記**: Manage > Tenant settings > Product Feedback
- **機能内容**: Power PlatformおよびDynamics 365製品内で表示されるフィードバックプロンプトを管理するテナント設定。
- **主な設定値と違い**: フィードバックプロンプトの管理（オン/オフ等。詳細は未確認）。
- **推奨される設定（想定）**: 該当なし（フィードバック方針に依存。状況依存）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 40. テナント設定 > 運用環境の割り当て

- **階層**: 管理 > テナント設定 > 運用環境の割り当て
- **英語表記**: Manage > Tenant settings > Production environment assignments
- **機能内容**: 運用(production)環境とサンドボックス環境を作成・管理できるユーザーを制御するテナント設定。
- **主な設定値と違い**: 作成可能なユーザー範囲の制御（選択肢の詳細はcontrol-environment-creation参照）。
- **推奨される設定（想定）**: 環境の乱立と容量消費を防ぐ観点から、作成権限は情報システム部門の特定管理者に限定するのが良いと想定する（一般的なガバナンス観点）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 41. テナント設定 > AI 機能を使用して Copilot を公開する

- **階層**: 管理 > テナント設定 > AI 機能を使用して Copilot を公開する
- **英語表記**: Manage > Tenant settings > Publish Copilots with AI features
- **機能内容**: AI機能が有効な状態のCopilot(エージェント)をCopilot Studioから公開することを作成者に許可するテナント設定。
- **主な設定値と違い**: オン/オフ。オフにするとAI機能有効時の公開が制限される。
- **推奨される設定（想定）**: 生成AI回答の展開を統制したい導入初期はオフや限定運用とし、ガイドライン整備後に許可するのが良いと想定する（状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 42. テナント設定 > 販売調査エージェント (プレビュー)

- **階層**: 管理 > テナント設定 > 販売調査エージェント (プレビュー)
- **英語表記**: Manage > Tenant settings > Sales Research Agent (Preview)
- **機能内容**: Sales Research Agent(販売調査エージェント)にアクセスできるユーザーを選択するテナント設定。
- **主な設定値と違い**: アクセス可能なユーザーの選択。
- **推奨される設定（想定）**: プレビュー段階のため、必要な検証ユーザーに限定して許可するのが良いと想定する（プレビュー機能の一般的な取り扱い）。
- **備考**: プレビュー設定。選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 43. テナント設定 > Bing 検索ソリューションに対応させる

- **階層**: 管理 > テナント設定 > Bing 検索ソリューションに対応させる
- **英語表記**: Manage > Tenant settings > Support Bing search solutions
- **機能内容**: 有効にすると、セルフヘルプソリューションの提供にBing検索が使用されるテナント設定。
- **主な設定値と違い**: オン/オフ。
- **推奨される設定（想定）**: 該当なし（サポート運用方針に依存。状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 44. テナント設定 > サポート リクエストの表示方法

- **階層**: 管理 > テナント設定 > サポート リクエストの表示方法
- **英語表記**: Manage > Tenant settings > Support requests visibility
- **機能内容**: 管理センターの[サポート]ページへのアクセス権を既に持つユーザーが、テナント内の他のユーザーが作成したサポート要求も閲覧できるようにするテナント設定。
- **主な設定値と違い**: オン/オフ。オンで他ユーザー作成のサポート要求が閲覧可能。
- **推奨される設定（想定）**: サポート対応を情報システム部門で共有・引継ぎしやすくする観点ではオンが良いと想定する（状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 45. テナント設定 > テナント キャパシティの概要ビュー

- **階層**: 管理 > テナント設定 > テナント キャパシティの概要ビュー
- **英語表記**: Manage > Tenant settings > Tenant capacity summary view
- **機能内容**: テナント容量サマリーページを閲覧できるユーザーを制御するテナント設定。
- **主な設定値と違い**: 「テナント管理者のみ」または「テナント管理者と環境管理者の両方」の選択。
- **推奨される設定（想定）**: 環境管理者にも容量状況を可視化して自律的な容量管理を促す場合は両方に拡張するのが良いと想定する（状況依存）。
- **備考**: 既定値はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 46. テナント設定 > テナントのライセンス概要ビュー

- **階層**: 管理 > テナント設定 > テナントのライセンス概要ビュー
- **英語表記**: Manage > Tenant settings > Tenant licensing summary view
- **機能内容**: テナントのライセンスサマリーを閲覧できるユーザーを制御するテナント設定。
- **主な設定値と違い**: 閲覧可能なユーザー範囲の制御。
- **推奨される設定（想定）**: 該当なし（可視化方針に依存。状況依存）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 47. テナント設定 > 試用環境の割り当て

- **階層**: 管理 > テナント設定 > 試用環境の割り当て
- **英語表記**: Manage > Tenant settings > Trial environment assignments
- **機能内容**: 試用(trial)環境を作成・管理できるユーザーを制御するテナント設定。
- **主な設定値と違い**: 作成可能なユーザー範囲の制御（選択肢の詳細はcontrol-environment-creation参照）。
- **推奨される設定（想定）**: 無秩序な試用環境の作成を防ぐ観点から、必要に応じて特定管理者に限定するのが良いと想定する（一般的なガバナンス観点）。
- **備考**: 選択肢・既定値の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 48. テナント設定 > 週ごとのダイジェスト

- **階層**: 管理 > テナント設定 > 週ごとのダイジェスト
- **英語表記**: Manage > Tenant settings > Weekly digest
- **機能内容**: マネージド環境の週次ダイジェストメールについて、追加の受信者を管理するテナント設定。
- **主な設定値と違い**: 追加受信者の指定（メールアドレスの追加）。
- **推奨される設定（想定）**: 環境所有者や情報システム部門の運用担当を受信者に追加し、利用状況を定期把握するのが良いと想定する（マネージド環境の利用インサイト活用の観点）。
- **備考**: マネージド環境のみ適用(*)。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 49. Usage (preview)

- **階層**: 管理 > Usage (preview)
- **英語表記**: Manage > Usage (preview)
- **機能内容**: Power Apps・Power Automate・Copilot Studioエージェントのエンゲージメントと採用状況を一元的に確認するプレビューページ。過去28日間の利用集計（アプリ=アクティブユーザー、フロー=実行数、エージェント=セッション数）、日次の推移、価値の高い上位リソースを表示する。
- **主な設定値と違い**: 設定項目なし（表示・並べ替えのみ。アプリはユーザー数、フローは実行数、エージェントはセッション数でソート可能）。
- **推奨される設定（想定）**: 該当なし（閲覧用ページ）。
- **備考**: プレビュー機能（地域ロールアウト中で未提供の場合あり）。閲覧にはPower Platform administratorロールが必要。2025/12/25〜2026/1/3のPower Automate/Copilot Studioデータに不正確さの既知問題あり。日本語UI名未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/usage>

### 50. Dynamics 365 apps

- **階層**: 管理 > Dynamics 365 apps
- **英語表記**: Manage > Dynamics 365 apps
- **機能内容**: テナントレベルでライセンス済みDynamics 365アプリ（Sales/Customer Service等およびMarketplace購入アプリ）の一覧を表示し、インストール・構成・管理を行うページ。状態はEnabled(インストール可能)/Configured(構成済み)/Not configured(未構成)で表示される。環境レベルでは環境の[リソース]>[Dynamics 365 apps]から更新(Update)等も行える。
- **主な設定値と違い**: 設定項目なし（一覧表示とInstall app/Manage/Detailsなどの操作。マルチジオの場合はリージョン選択あり）。
- **推奨される設定（想定）**: 該当なし（管理操作画面）。インストールには「データベース作成時にDynamics 365アプリを有効化」した環境と有効なDynamics 365ライセンスが必要な点に留意。
- **備考**: 日本語UI名未確認（クラシックでは[リソース]>[Dynamics 365 アプリ]）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/manage-apps>

### 51. Data (preview)

- **階層**: 管理 > Data (preview)
- **英語表記**: Manage > Data (preview)
- **機能内容**: オンプレミスデータゲートウェイ（標準モード/個人モード）のクラスターを表示・管理するページ。クラスター名・連絡先・ユーザー・状態・メンバー数を確認でき、メンバーの有効化/無効化・削除、ユーザー管理（Admin/Can use/Can use + share）、リージョン別表示、検索が行える。
- **主な設定値と違い**: 主要: Tenant administrationトグル（オン=社内の全ゲートウェイを表示・管理、オフ=自分が管理者のゲートウェイのみ。Global admin/Power BIサービス管理者のみ表示）。Manage gateway installersの「Restrict users…installing gateways」（既定オフ=誰でもゲートウェイをインストール可能。オンで指定ユーザーのみ）。クラスター設定（クラスター名、クラウドデータソース更新許可、カスタムコネクタ許可、負荷分散等）。
- **推奨される設定（想定）**: ガバナンス観点では、Manage gateway installersでゲートウェイのインストールを許可ユーザーに制限するのが良いと想定する（既定は無制限のため）。
- **備考**: アクセスできるのはMicrosoft Entra Global administrator、Power BIサービス管理者、ゲートウェイ管理者（ロールにより可能な操作が異なる）。320x256以下の画面では非対応。日本語UI名未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/onpremises-data-gateway-management>

### 52. Power Pages sites

- **階層**: 管理 > Power Pages sites
- **英語表記**: Manage > Power Pages sites
- **機能内容**: テナント全体のPower Pagesサイト一覧を表示・管理する機能。サイトの種類(Production/Trial(残n日)/アドオン)と状態(Configured/Suspended/Not configured)を確認し、[Manage]でサイト詳細の構成へ進める。一覧のCSVエクスポートも可能。
- **主な設定値と違い**: 設定項目なし（一覧表示・Manage・Export to csv等の操作）。
- **推奨される設定（想定）**: 該当なし（一覧・管理画面）。
- **呼び出し手順・表示条件**: クラシックUIでは[リソース]>[Power Pages サイト]。新管理センターではPower Pages側Learnに[Security]→Power Pagesと記載があり、[管理]ペイン配下の配置はLearn記述が不整合のため要実機確認。
- **備考**: 未確認: テナント全体一覧の新UIでの配置はLearn記述が不整合（本文の重要記載: 新管理センターでは[Security]から選択）。環境単位の一覧は[管理]>[環境]>環境詳細>[リソース]で確認済み。システム管理者は所属環境のサイトのみ、サービス管理者は全サイトを閲覧可能。
- **参考URL**: <https://learn.microsoft.com/en-us/power-pages/admin/power-platform-admin-center>

### 53. Inventory

- **階層**: 管理 > Inventory
- **英語表記**: Manage > Inventory
- **機能内容**: テナント内のエージェント・アプリ・フロー・コネクタ(プレビュー)・環境・環境グループを一元表示する統合インベントリ。作成/更新/削除が約15分以内に反映され、全属性でのフィルター・並べ替え・全件検索・CSVダウンロードに対応する。公開済みエージェントやキャンバスアプリのブロック(検疫・可逆)と削除もコマンドバーから実行できる。詳細パネルは概要/コネクタ/使用状況の3タブ構成。
- **主な設定値と違い**: 表示列の追加/削除(列選択アイコン)、フィルター/並べ替え(累積適用・Clear all filtersで解除)、検索(グリッド未読込分も対象)、[Download]でCSV全件出力。リソース操作は[Delete](削除)と[Block](ブロック=公開済みエージェント/キャンバスアプリのみ、Unblockで復帰)。コネクタ列(Connectors)はプレビューで、フローはトリガーコネクタ/操作も取得。
- **推奨される設定（想定）**: DLP適用範囲の検討、Premiumコネクタ利用状況の把握、退職者所有リソースの棚卸し、非承認リージョン作成の検出の起点として定期確認するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Inventory]。Microsoft Entraロールが必要(全体管理者/Power Platform管理者/Dynamics 365管理者/グローバル閲覧者=全リソース、AI管理者/AI閲覧者=AI関連リソースのみ)。Power Platform組み込みRBACロールでは閲覧不可。
- **備考**: 日本語表記未確認。GCC/GCC High/DoD/21Vianet/エアギャップ環境では利用不可。Azure Resource Manager向けMFA条件付きアクセスが構成されていると読み込めない場合あり(PPACアプリのポリシー包含が必要)。クラシックチャットボットは対象外(Manage>Copilot Studio>Classic chatbotsで確認)。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/power-platform-inventory>

### 54. Power Apps > App inventory / 管理者分析

- **階層**: 管理 > Power Apps > App inventory / 管理者分析
- **英語表記**: Manage > Power Apps (Products) > App inventory tab / Admin analytics
- **機能内容**: 管理ペインの[Products]配下にある製品別ページ。キャンバス/モデル駆動/コード/vibe/App Builderアプリのインベントリ(App inventoryタブ)と、Power Apps管理者向け分析レポートを表示する。キャンバスアプリのブロック操作もこのページから可能。
- **主な設定値と違い**: インベントリのフィルター/列カスタマイズ/ダウンロードは統合Inventoryページと同等。コネクタ列はプレビュー。分析はテナントレベル分析の有効化状態(テナント設定>Analytics)に依存する。
- **推奨される設定（想定）**: アプリ単位の棚卸しや利用状況確認は本ページ、テナント横断はManage>Inventoryと使い分けるのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Products]セクション>[Power Apps]。インベントリ閲覧には所定のEntraロールが必要。
- **備考**: 日本語表記未確認。左ペインリストではライセンス配下のPower Appsのみ登録済みで、管理(Manage)配下の製品ページが未収載だった。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/analytics-powerapps>

### 55. Power Automate > Flow inventory / 分析

- **階層**: 管理 > Power Automate > Flow inventory / 分析
- **英語表記**: Manage > Power Automate (Products) > Flow inventory tab / Analytics
- **機能内容**: 管理ペインの[Products]配下にある製品別ページ。クラウドフローのインベントリ(Flow inventoryタブ)とPower Automateのテナントレベル分析を表示する。
- **主な設定値と違い**: インベントリのフィルター/列カスタマイズ/ダウンロードは統合Inventoryページと同等。コネクタ列(トリガーコネクタ/操作を含む)はプレビュー。
- **推奨される設定（想定）**: コネクタ廃止・ライセンス変更時の影響フロー特定や、所有者不在フローの検出に活用するのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Products]セクション>[Power Automate]。
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/power-automate-analytics-reports>

### 56. Copilot Studio > エージェント インベントリ / Classic chatbots

- **階層**: 管理 > Copilot Studio > エージェント インベントリ / Classic chatbots
- **英語表記**: Manage > Copilot Studio (Products) > Agent inventory / Classic chatbots
- **機能内容**: 管理ペインの[Products]配下にある製品別ページ。Copilot StudioおよびMicrosoft 365 Copilot Agent Builderで作成された全エージェント、エージェントフロー、ワークフローのインベントリを表示する。公開済みエージェントのブロック(検疫)も可能。クラシックチャットボットは[Classic chatbots]から別途確認する。カスタムエージェントのインベントリ検索は2025-06-02プレビュー開始、2026-03-31にGA。
- **主な設定値と違い**: フィルター/列カスタマイズ/ダウンロード/[Block]・[Delete]操作は統合Inventoryページと同等。AI管理者/AI閲覧者ロールでも閲覧可能(エージェント関連のみ)。
- **推奨される設定（想定）**: エージェントの乱立防止・オーナー不在エージェントの検出・検疫運用の起点として、Copilotハブ配下のCopilot Studioページ(利用状況)と役割を分けて確認するのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Products]セクション>[Copilot Studio]。クラシックチャットボットは同ページ内[Classic chatbots]を選択。
- **備考**: 日本語表記未確認。左ペインリストのCopilot(ハブ)>Copilot Studioとは別ページ。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/power-platform-inventory>

### 57. Dataverse > Dataverse 分析

- **階層**: 管理 > Dataverse > Dataverse 分析
- **英語表記**: Manage > Dataverse (Products) > Dataverse analytics
- **機能内容**: 管理ペインの[Products]配下からDataverse分析ダッシュボードを表示する。ホーム(既定)/アクティブユーザー/システムジョブ/プラグイン/API呼び出し統計/メールボックス使用状況の各ダッシュボードと、Excel形式のレポートダウンロード(最大3000件・30日分)を提供する。APIピークコールレートレポートはプレビューで、サービス保護制限への接近を可視化する。
- **主な設定値と違い**: [Change filters]で環境と期間を切り替え。多くのグラフは24時間毎更新。ダウンロードには非準拠利用(Team Memberライセンス)レポートやCEプランのアプリ別利用レポートを含む。
- **推奨される設定（想定）**: ストレージ・API制限・失敗プラグインの定期監視に用い、ライセンス準拠性の確認(Team Member非準拠利用)も併せて確認するのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Products]セクション>[Dataverse]。環境管理者は自身がアクセス可能な環境のみ、Power Platform管理者/Dynamics 365管理者/Microsoft 365全体管理者は全環境を閲覧可能。
- **備考**: 日本語表記未確認。左ペインリストのライセンス>Dataverse(容量)とは別の分析ページ。旧UIの[分析]>[Dataverse]に相当。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/analytics-common-data-service>

### 58. Data export > App Insights / セルフサービス分析エクスポート

- **階層**: 管理 > Data export > App Insights / セルフサービス分析エクスポート
- **英語表記**: Manage > Data export > App Insights tab / Self-service analytics export (preview)
- **機能内容**: テレメトリと利用データの外部エクスポートを設定するページで2系統ある。(1)App Insightsタブ: Dataverse診断・パフォーマンス、Power Automate、Copilot StudioのテレメトリをAzure Application Insightsへ送出(Managed Environments限定、SLA24時間)。(2)セルフサービス分析エクスポート(プレビュー): Power Apps/Power Automateのインベントリ・使用状況データをAzure Data Lake Storage Gen2へ日次エクスポートし、Power BIカスタムレポートに利用できる。
- **主な設定値と違い**: App Insights: データ種別(Dataverse診断/Power Automate=実行・トリガー・アクション選択/Copilot Studio)、フィルター、エクスポート元環境、エクスポート先サブスクリプション/リソースグループ/App Insightsを指定。Data Lake: テナントレベル分析の有効化が前提で、初回接続はEntra全体管理者(対象ストレージへのContributor+User Access Administrator相当)が作成する必要がある。
- **推奨される設定（想定）**: 組織の保持ポリシーに沿った長期保管や独自ダッシュボードが必要な場合に構成するのが良いと想定する。実施対応者は情報システム部門の確認と指示の上で行う。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Data export]。App Insights連携は[App Insights]タブ>[New data export]、Data Lake連携は[New data export]>[Power Apps]または[Power Automate]を選択。
- **備考**: 日本語表記未確認。セルフサービス分析エクスポートはプレビューで、有償Dataverseライセンスが前提。GCCはサポートリクエスト経由。旧UIの[分析]>[データエクスポート]に相当。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/set-up-export-application-insights>

### 59. Data integration

- **階層**: 管理 > Data integration
- **英語表記**: Manage > Data integration
- **機能内容**: Data Integrator(旧来からのポイントツーポイント統合サービス)のプロジェクト・接続セット・テンプレートを管理するページ。Dynamics 365 Sales⇔Finance and Operationsなどの標準テンプレートに基づき、Dataverseと外部システム間のスケジュール同期を構成する。
- **主な設定値と違い**: プロジェクト(同期タスク・マッピング)、接続セット(2つの接続と環境・組織マッピング・統合キーの組)、テンプレートの3要素を管理。スケジュール実行と実行履歴の確認が可能。
- **推奨される設定（想定）**: 新規連携はSynapse Link/dataflows等の後継手段との比較検討が行われるのが良いと想定する。既存プロジェクトが存在する場合のみ棚卸し対象とする。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Data integration]。表示されない場合はURL直打ち(https://admin.powerplatform.microsoft.com/ext/DataIntegration)で到達できる場合がある。
- **備考**: 日本語表記未確認(旧UIでは「データ統合」)。レガシー機能の位置付けで、テナントによっては非表示の可能性がある。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/data-integrator>

### 60. Data (preview) > On-premises data gateways / Virtual network data gateways

- **階層**: 管理 > Data (preview) > On-premises data gateways / Virtual network data gateways
- **英語表記**: Manage > Data (preview) > On-premises data gateways / Virtual network data gateways
- **機能内容**: リスト収載済みのData (preview)ページの配下ビュー。オンプレミスデータゲートウェイの一覧・状態・クラスター管理と、仮想ネットワーク(VNet)データゲートウェイの管理を行う。ゲートウェイ管理者の追加/削除、ゲートウェイの削除、状態監視が可能。
- **主な設定値と違い**: [Tenant administration]切替: オン=テナント内の全ゲートウェイを表示・管理(全体管理者/Power BIサービス管理者のみ)、オフ=自分が管理者のゲートウェイのみ表示。ロール毎(全体管理者/Power BIサービス管理者/ゲートウェイ管理者)に実行可能な操作が異なる。
- **推奨される設定（想定）**: 野良ゲートウェイの検出のためTenant administrationをオンにした定期棚卸しが行われるのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[Data (preview)]>[On-premises data gateways]または[Virtual network data gateways]を選択。
- **備考**: 日本語表記未確認。左ペインリストにはData (preview)のトップのみ収載で配下ビューが未収載だった。
- **参考URL**: <https://learn.microsoft.com/data-integration/gateway/service-gateway-manage>

### 61. 環境 > History

- **階層**: 管理 > 環境 > History
- **英語表記**: Manage > Environments > History (environment operations)
- **機能内容**: 環境の作成から削除までのライフサイクル操作(編集・コピー・リセット等)のタイムラインを表示する環境単位のページ。左ペインには存在せず、環境詳細のコマンドバーからのみ到達する。
- **主な設定値と違い**: 表示のみ(操作の実行者・日時・種別)。[編集]操作は行として表示されるが変更内容の詳細は表示されない。環境を削除すると履歴も削除される。
- **推奨される設定（想定）**: 環境の変更経緯の監査証跡として、重要環境では定期的に確認・記録されるのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[環境]>対象環境を選択>コマンドバーの[History]を選択。
- **備考**: 日本語表記未確認(「履歴」と推定されるが未検証)。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/environments-overview>

### 62. 環境 > Backup & Restore

- **階層**: 管理 > 環境 > Backup & Restore
- **英語表記**: Manage > Environments > Backup & Restore
- **機能内容**: 環境のシステムバックアップ(Azure SQLによる継続的自動バックアップ)と手動バックアップの管理・復元を行う。左ペインには存在せず環境コマンドバーから到達する。復元は運用環境へ直接実行できず、一旦サンドボックスへ種類変更が必要。復元には1GB以上の空き容量と同一リージョンが条件。
- **主な設定値と違い**: 保持期間は既定7日。運用Managed Environmentのみ[編集]>[Backup retention]で7/14/21/28日から選択可能(環境グループルールが設定済みの場合は個別上書き不可)。手動バックアップは既定環境では作成不可。復元時に監査ログを含めるかを選択可能(既定は除外)。
- **推奨される設定（想定）**: 大規模カスタマイズや更新適用の前に手動バックアップを作成し、運用Managed Environmentでは保持期間の延長が検討されるのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[環境]>対象環境を選択>コマンドバーの[Backup & Restore]>[Restore or manage]。保持期間変更はコマンドバーの[編集]から。
- **備考**: 日本語表記未確認(「バックアップと復元」と推定されるが未検証)。バックアップのダウンロードは不可。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/backup-restore-environments>

### 63. 環境 > Recently deleted environments

- **階層**: 管理 > 環境 > Recently deleted environments
- **英語表記**: Manage > Environments > Recently deleted environments
- **機能内容**: 削除済み環境の一覧(Deletedページ)を表示し、削除後7日以内(Dynamics 365アプリを含む運用環境は最大28日)の環境を復旧できる。左ペインには存在せず環境一覧のコマンドバーから到達する。復旧には数時間かかる場合があり、環境の種類により空き容量が必要な場合がある。
- **主な設定値と違い**: 復旧操作のみ(環境毎の[...]>[Continue]で確定)。PowerShell(Get-AdminPowerAppSoftDeletedEnvironment / Recover-AdminPowerAppEnvironment)でも同等操作が可能。復旧後、ソリューションフローは無効化されるため再有効化が必要。
- **推奨される設定（想定）**: 誤削除対応の初動手順として運用手順書に記載されるのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[環境]>コマンドバーの[Recently deleted environments]>Deletedページで対象環境の[...]から復旧。
- **備考**: 日本語表記未確認(「最近削除された環境」と推定されるが未検証)。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/recover-environment>

### 64. 環境 > Enable/Edit Managed Environments

- **階層**: 管理 > 環境 > Enable/Edit Managed Environments
- **英語表記**: Manage > Environments > Enable/Edit Managed Environments
- **機能内容**: 環境をManaged Environment(マネージド環境)として有効化/編集/無効化する設定パネル。左ペインのメニューではなく環境一覧の省略記号(...)メニューから開く。有効化すると週次ダイジェスト・共有制限・データポリシー適用状況・メーカーオンボーディング・ソリューションチェッカー強制などの統制機能が使えるようになり、リスト収載済みのCustomer Lockbox・環境ルーティング・週次ダイジェスト等の前提にもなる。
- **主な設定値と違い**: パネル内で使用状況インサイト(週次ダイジェスト)、キャンバスアプリ共有制限(セキュリティグループ必須化/共有人数上限)、ソリューションチェッカーの検証(なし/警告/ブロック)、メーカーオンボーディング(初回アクセス時のメッセージ/URL)等を構成。PowerShell(protectionLevel=Standard/Basic)でも有効化/無効化/設定コピーが可能。
- **推奨される設定（想定）**: 利用者にプレミアムライセンスが必要となる課金境界であるため、有効化前にライセンス影響の確認が行われるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[環境]>対象環境の横の省略記号(...)>[Enable Managed Environments](有効化済みの場合は[Edit Managed Environments])。Power Platform管理者またはDynamics 365管理者ロールが必要(環境管理者/委任管理者では変更不可)。
- **備考**: 日本語表記未確認。コピー/復元のライフサイクル操作はソース・ターゲットでManaged設定が一致している必要がある。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/managed-environment-enable>

### 65. 環境 > 環境ライフサイクル操作 (コピー/リセット/削除/種類の切り替え/管理モード)

- **階層**: 管理 > 環境 > 環境ライフサイクル操作 (コピー/リセット/削除/種類の切り替え/管理モード)
- **英語表記**: Manage > Environments > Environment lifecycle commands (Copy/Reset/Delete/Convert/Administration mode)
- **機能内容**: 環境詳細のコマンドバーおよび[編集]パネルから実行するライフサイクル操作群。コピー(すべて/カスタマイズとスキーマのみ)、リセット、削除、運用⇔サンドボックスの種類切り替え、管理モード(管理者のみアクセス+バックグラウンド操作停止)の設定が含まれる。左ペインのメニューとしては現れない。
- **主な設定値と違い**: コピーは対象範囲(Everything/Customizations and schemas only)とターゲット環境を選択(1GB空き容量が必要)。種類切り替えはサンドボックス化でバックアップ保持に影響。管理モードは[編集]パネルで有効化し、バックグラウンド操作の無効化とカスタムメッセージを併せて設定可能。
- **推奨される設定（想定）**: 運用環境の種類切り替えを伴う操作(復元等)は保持期間への影響があるため、完了後速やかに運用へ戻すのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[管理(Manage)]>[環境]>対象環境を選択>コマンドバーの[コピー]/[リセット]/[削除]等、または[編集]パネル内の各設定。
- **備考**: 複数コマンドを1行に集約して収載。個別の日本語表記は環境により異なる可能性があり未確認。
- **参考URL**: <https://learn.microsoft.com/power-platform/admin/copy-environment>

### 66. Power Apps > Move apps out of the default environment

- **階層**: 管理 > Power Apps > Move apps out of the default environment
- **英語表記**: Manage > Power Apps (Products) > Move apps out of the default environment
- **機能内容**: 既定環境に滞留したアプリを他環境へ移動できる新機能。2026-01-30にパブリックプレビュー開始、GAは2026-09予定(2025リリースウェーブ2/2026ウェーブ1)。既定環境の縮退運用・市民開発統制の実行手段として位置付けられる。
- **主な設定値と違い**: リリースプラン記載のみで設定項目の詳細は未確認。
- **推奨される設定（想定）**: 既定環境ガバナンス(棚卸し・本番移行)の運用に組み込むことが検討されるのが良いと想定する。
- **呼び出し手順・表示条件**: 管理(Manage)>Power Appsのアプリインベントリまたはアクション(推奨事項)からの実行と想定されるが、正確な呼び出し手順は未確認。
- **備考**: 日本語表記未確認。プレビュー機能。呼び出し手順未確認(リリースプランのみで検証)。
- **参考URL**: <https://learn.microsoft.com/power-platform/release-plan/2025wave2/power-platform-governance-administration/planned-features>

### 67. Agentic Center of Enablement

- **階層**: 管理 > Agentic Center of Enablement
- **英語表記**: Manage > Automate governance with Agentic Center of Enablement
- **機能内容**: テナントの監視・修復を自動化するAIガバナンスエージェント群(Agentic Center of Enablement)。2026-07にパブリックプレビュー予定(2026リリースウェーブ1)で、2026-08-14時点で提供開始済みかは未確認。ガバナンス作業の自動化をPPACに組み込む新領域。
- **主な設定値と違い**: リリースプラン記載のみで設定項目の詳細は未確認。
- **推奨される設定（想定）**: 提供開始後に機能範囲と権限要件を確認したうえで採否が判断されるのが良いと想定する。
- **呼び出し手順・表示条件**: PPAC内の配置先・呼び出し手順は未確認(リリースプランのみで検証)。
- **備考**: 日本語表記未確認。プレビュー予定機能。配置先未確認。
- **参考URL**: <https://learn.microsoft.com/power-platform/release-plan/2026wave1/power-platform-governance-administration/planned-features>

---

## セキュリティ（Security）

### 68. 概要 > セキュリティ スコア (プレビュー)

- **階層**: セキュリティ > 概要 > セキュリティ スコア (プレビュー)
- **英語表記**: Security > Overview > Security score (preview)
- **機能内容**: テナントのセキュリティ状態をLow(0〜50)/Medium(51〜80)/High(81〜100)の定性スケールで表示するプレビュー機能。有効化されているセキュリティ機能ごとの配点に基づき「(獲得スコア÷満点)×100」で算出され、24時間ごとに更新される。マネージド/非マネージドの全環境が計算対象。
- **主な設定値と違い**: 設定項目なし（表示のみ）。表示の前提としてテナントレベル分析の有効化が必要（反映まで最大24時間）。
- **推奨される設定（想定）**: 現時点では評価目的での利用が良いと想定する（Learnに「プレビュー実装のロジック・スコア計算には投資しない」「評価目的での使用を推奨」と明記）。
- **備考**: プレビュー機能。スコアカードと推奨事項の閲覧はテナント管理者（Power Platform管理者/Dynamics 365管理者）のみ。新機能追加により設定不変でもスコアが変動し得る。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/security/security-overview>

### 69. 概要 > 推奨事項 (アクティブ/却下)

- **階層**: セキュリティ > 概要 > 推奨事項 (アクティブ/却下)
- **英語表記**: Security > Overview > Recommendations (Active / Dismissed tabs)
- **機能内容**: 「セキュリティスコアを上げる」セクションに表示されるシステム生成の推奨事項。監査オフ環境・セキュリティグループ未設定環境・テナントレベルDLP未設定・テナント分離オフ等の条件で推奨が生成され、各推奨にスコアへの効果が示される。別手段で対応済みの推奨は理由を選んで却下でき、却下済みタブから再アクティブ化できる。
- **主な設定値と違い**: 操作のみ（却下/再アクティブ化、推奨からの機能有効化）。共有(Sharing)/IPファイアウォール/IPアドレスベースのCookieバインドは環境グループ・環境単位での一括適用に対応。推奨内容自体のカスタマイズは不可。
- **推奨される設定（想定）**: 対応済み・非該当の推奨は却下し、スコアを実態に合わせるのが良いと想定する（Learn: 却下でスコアへの悪影響がなくなる）。アクションは推奨からマネージド環境に対して実行し、非マネージド環境は各環境の設定ページで有効化する。
- **備考**: 推奨への対応（アクション実行）はマネージド環境のみ。非マネージド環境の一括マネージド化導線（Get started）はロールアウト中。反映まで最大24時間。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/security/security-overview>

### 70. データ保護とプライバシー > データ ポリシー

- **階層**: セキュリティ > データ保護とプライバシー > データ ポリシー
- **英語表記**: Security > Data and privacy > Data policies
- **機能内容**: コネクタへのアクセスを制御するDLP(データ損失防止)ポリシーの作成・編集・削除を行う画面。テナントレベル/環境レベルでポリシーを設定し、メーカーが業務データを意図せず外部に露出するリスクを下げるガードレールとして機能する。ポリシー違反のアプリ/フロー/エージェントは停止(suspended)状態になる。
- **主な設定値と違い**: ポリシーのスコープ（テナントレベル: 全環境/選択環境/除外環境、環境レベル）、コネクタ単位の制御、Copilot Studio統制用の仮想コネクタ、デスクトップフローアクション（テナント設定で表示化）等。ポリシー変更の完全反映には最大24時間（多くは1時間以内）。
- **推奨される設定（想定）**: テナントレベルのポリシーを最低1つ設定するのが良いと想定する（セキュリティページの推奨条件が「テナントレベルポリシー未設定」で発火するため。環境スコープのポリシーはテナント評価に考慮されない）。
- **備考**: 旧UIの[ポリシー]>[データ ポリシー]に相当。コネクタの分類（ビジネス/ビジネス以外/ブロック済み）の詳細は関連ページ(prevent-data-loss)が根拠であり、本調査では分類仕様の詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention>

### 71. データ保護とプライバシー > Customer-managed key

- **階層**: セキュリティ > データ保護とプライバシー > Customer-managed key
- **英語表記**: Security > Data and privacy > Customer-managed key
- **機能内容**: 顧客管理キー(CMK)の管理画面。Power Platform/Dynamics 365データを暗号化するデータベース暗号化キーを顧客自身のAzure Key Vault上のキーで管理し、データ保護要件への適合と外部アクセス防止を図る。既定ではMicrosoftがキーを保管・管理する。
- **主な設定値と違い**: エンタープライズポリシーによるキーの適用・ローテーション等（詳細な設定手順は本調査では未確認）。
- **推奨される設定（想定）**: 規制要件等でキーの自己管理が必要な場合のみCMKを適用し、通常はMicrosoftマネージドキー（既定）のままで良いと想定する（既定値、および運用負荷の観点）。
- **備考**: マネージド環境のみ適用。日本語UI名未確認。BYOKからの移行が推奨される旨の記載あり（IP firewall監査ログ非対応等）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/security/data-protection-privacy>

### 72. データ保護とプライバシー > Azure Virtual Network

- **階層**: セキュリティ > データ保護とプライバシー > Azure Virtual Network
- **英語表記**: Security > Data and privacy > Azure Virtual Network
- **機能内容**: 環境のAzure Virtual Networkポリシーの管理画面。VNet統合によりPower Platform環境からの送信ネットワークトラフィックを信頼済み境界内に閉じ、オンプレミスネットワークやAzureサービスへ安全に接続してデータ流出リスクを低減する。
- **主な設定値と違い**: 環境へのVNetポリシーの適用（サブネット委任等の詳細な設定手順は本調査では未確認）。
- **推奨される設定（想定）**: 高いデータ保護・コンプライアンス水準が必要な環境（機密データを扱う運用環境等）に適用するのが良いと想定する（Learn: 高度なデータ保護が必要なシナリオで有益との記載）。
- **備考**: マネージド環境のみ適用。日本語UI名未確認。セキュリティ推奨条件「VNetポリシー未設定の環境」で推奨が表示される。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/security/data-protection-privacy>

### 73. ID とアクセス管理 > IP ファイアウォール

- **階層**: セキュリティ > ID とアクセス管理 > IP ファイアウォール
- **英語表記**: Security > Identity and access > IP firewall
- **機能内容**: 許可したIPアドレス範囲からのみDataverseへのアクセスを許可する環境単位のセキュリティ制御。要求元IPをリアルタイム評価し、範囲外からのアクセス（データ持ち出しやトークン再生攻撃を含む）を拒否する。マネージド環境+Dataverseが前提。
- **主な設定値と違い**: IP Firewallオン/オフ(既定オフ・未構成)、許可IP範囲(CIDR、最大200範囲/4,000文字、IPv6可)、許可サービスタグ、Microsoft信頼サービスの許可(既定オン)、全アプリケーションユーザーの許可(既定オン)、監査専用モード(既定オン)、リバースプロキシIP。変更反映は約5〜10分。
- **推奨される設定（想定）**: まず監査専用モードで1週間以上運用し、監査ログを確認してから強制モードへ移行するのが良いと想定する（Learnの推奨手順）。信頼サービス/アプリケーションユーザー許可をオフにするとフロー等が停止し得る点に注意。
- **備考**: マネージド環境のみ。有効化にはPower Platform管理者ロールが必要。利用ユーザーにM365/O365 E5等のライセンス要件あり。BYOK環境では監査ログ非対応。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/ip-firewall>

### 74. ID とアクセス管理 > IP アドレスベースの Cookie バインド

- **階層**: セキュリティ > ID とアクセス管理 > IP アドレスベースの Cookie バインド
- **英語表記**: Security > Identity and access > IP address-based cookie binding
- **機能内容**: Cookieの窃取・再生によるDataverseセッションハイジャックを防ぐため、セッションCookieをIPアドレスにバインドする環境単位のセキュリティ機能。マネージド環境+Dataverseが前提。
- **主な設定値と違い**: 環境単位の有効/無効（詳細設定は関連ページblock-cookie-replay-attack参照。リバースプロキシIP設定はIPファイアウォールと共通）。
- **推奨される設定（想定）**: 機密データを扱うマネージド環境では有効化が良いと想定する（セキュリティ推奨条件「未構成の環境」で推奨が表示されるため）。プロキシ経由アクセスがある場合はリバースプロキシ設定を併せて確認。
- **備考**: マネージド環境のみ。既定値・詳細設定は本調査では未確認。環境グループ単位の一括適用に対応。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/security/identity-access-management>

### 75. ID とアクセス管理 > テナント分離

- **階層**: セキュリティ > ID とアクセス管理 > テナント分離
- **英語表記**: Security > Identity and access > Tenant isolation
- **機能内容**: Microsoft Entra ID認証ベースのコネクタ（Office 365 Outlook、SharePoint等）による他テナントとの接続（受信/送信）を統制するテナント単位の設定。既定はオフで、クロステナント接続は資格情報があれば許可される。オンにすると全テナントとの受信・送信接続がブロックされ、例外ルールで許可する方式になる。
- **主な設定値と違い**: 「Restrict cross-tenant connections」オン/オフ(既定オフ)。例外ルール: 許可方向(受信/送信/双方向)+テナントID/ドメイン、全テナント許可のワイルドカード「*」、ルール上限500件。オフの間も例外リストの編集は可能（適用はオン時のみ）。
- **推奨される設定（想定）**: データ流出対策としてオン+必要な取引先テナントのみ例外許可が良いと想定する（Learn: セキュリティ推奨条件「テナント分離オフ」で推奨表示）。事前にクロステナント接続レポートで影響範囲を確認してから有効化するのが良いと想定する（Learn記載の手順）。
- **備考**: 設定にはPower Platform管理者ロールが必要。Entra ID全体のテナント制限とは別物で、Power Platform（アプリ/フロー）のみに作用。Azure DevOpsコネクタでポリシーが適用されない既知の問題あり。ポリシー変更の評価反映まで約1時間。旧UIの[ポリシー]>[テナント分離]に相当。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/cross-tenant-restrictions>

### 76. ID とアクセス管理 > 環境セキュリティ グループ

- **階層**: セキュリティ > ID とアクセス管理 > 環境セキュリティ グループ
- **英語表記**: Security > Identity and access > Environment security groups
- **機能内容**: 環境にセキュリティグループを関連付け、環境へアクセスできるライセンスユーザーを制御する機能。グループ未設定の環境では、ライセンスを持つ全ユーザーが環境に追加され得る。
- **主な設定値と違い**: 環境へのセキュリティグループの関連付け（詳細手順は関連ページcontrol-user-access参照）。
- **推奨される設定（想定）**: 各環境（特に運用環境）にセキュリティグループを関連付けるのが良いと想定する（セキュリティ推奨条件「セキュリティグループのない環境」で推奨が表示されるため）。
- **備考**: 詳細な設定値は本調査では未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/security/identity-access-management>

### 77. ID とアクセス管理 > 共有

- **階層**: セキュリティ > ID とアクセス管理 > 共有
- **英語表記**: Security > Identity and access > Sharing controls
- **機能内容**: マネージド環境でメーカーが共有できる対象・範囲を制限する機能。キャンバスアプリ、ソリューション対応クラウドフロー（エージェントフロー含む）、エージェントの共有ルールを環境単位（または環境グループ単位）で設定する。
- **主な設定値と違い**: キャンバスアプリ: 制限なし/セキュリティグループへの共有除外/共有可能人数の上限。クラウドフロー: 共有の許可/禁止。エージェント: Editor権限付与の可否、Viewer権限付与の可否、個人のみ共有(グループ不可)、Viewer数の上限。設定は[環境]→[Edit Managed Environments]の[Manage sharing]またはPowerShellでも可能。
- **推奨される設定（想定）**: 広範な意図しない共有を防ぐ観点で、セキュリティグループ共有の除外と人数上限の設定が良いと想定する（セキュリティ推奨条件「共有制限のない環境」で推奨表示）。既存の共有には遡及しない点、反映まで最大1時間かかる点に注意。
- **備考**: マネージド環境のみ。Dataverse for Teams環境ではチームへの発行(Publish to Teams)には制限が及ばない。環境グループのルールとしても設定可能。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-sharing-limits>

### 78. ID とアクセス管理 > ゲスト アクセス

- **階層**: セキュリティ > ID とアクセス管理 > ゲスト アクセス
- **英語表記**: Security > Identity and access > Guest access
- **機能内容**: 環境ごとにMicrosoft Entra B2Bゲストユーザーのdataverseデータアクセスを許可/ブロックする設定（restrictGuestUserAccess）。新規作成される環境は既定でゲストアクセスが制限され、既存環境で許可するには手動で設定する。
- **主な設定値と違い**: 環境単位のオン(Restricted=制限)/オフ(Allowed=許可)。制限時はゲストのDataverseデータアクセス・アプリ実行・メーカー操作・API呼び出しがブロックされ、既存のゲスト接続は無効化(削除はされない)。Power Platform CLI(pac env update-settings)でも設定可能。
- **推奨される設定（想定）**: 既定どおり制限を維持し、外部協業が必要な開発/テスト環境等に限って許可するのが良いと想定する（新規環境の既定値であり、過剰共有リスク低減の観点）。
- **備考**: Dataverseのある環境のみ対象で、Dataverseを使わないアプリへのゲストアクセスは制限されない。Entra ID/条件付きアクセスのテナントレベルポリシーは上書きしない。Copilot StudioのGraphコネクタ知識ソースは現状ゲストがアクセスできる場合がある。設定にはPower Platform管理者/Dynamics 365管理者/System Administrator等が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/security/guest-access>

### 79. コンプライアンス > カスタマー ロックボックス

- **階層**: セキュリティ > コンプライアンス > カスタマー ロックボックス
- **英語表記**: Security > Compliance > Customer Lockbox
- **機能内容**: Microsoftエンジニアによる顧客データアクセス要求（ロックボックス要求）を確認し、承認/拒否する画面。要求ごとにサポート要求ID・対象環境・状態(Action needed/Expired/Approved/Denied)・要求日時・承認期限・アクセス期間を確認できる。直近28日の要求が表示される。
- **主な設定値と違い**: 設定項目なし（要求の承認/拒否操作のみ。ポリシーの有効化は[管理]>[テナント設定]>[カスタマー ロックボックス]側で実施）。承認期限は4日、アクセス期間は8時間固定で、承認後の取消は不可。
- **推奨される設定（想定）**: ロックボックス有効化時は、承認遅延がサポート対応遅延・障害長期化につながるため、通知メールと本画面を情報システム部門で定常監視する運用が良いと想定する（Learnの注意記載）。
- **備考**: ポリシー適用はマネージド環境のみ。要求の監査ログはPurview/Defenderで確認可能（新スキーマへ移行済み）。旧UIの[ポリシー]>[カスタマー ロックボックス]に相当。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/about-lockbox>

### 80. コンプライアンス > 監査

- **階層**: セキュリティ > コンプライアンス > 監査
- **英語表記**: Security > Compliance > Auditing
- **機能内容**: Dataverse監査を環境横断で一括セットアップする画面。環境を選択して監査を有効化し、Dynamics 365アプリ共通エンティティ（account/contact/systemuser/role等の定義済みテーブル群）の監査対象化とイベントログ保持期間の設定を行える。
- **主な設定値と違い**: Turn on auditing(監査の有効化)、Common entities across Dynamics 365 apps(共通エンティティの一括監査対象化)、Event log retention(保持期間。既定Forever、カスタム最大24,855日)。保持期間の変更は変更後に作成されるログにのみ適用（本画面のオプションは既存ログへの適用が可能な柔軟性を持つ旨の記載あり）。
- **推奨される設定（想定）**: すべての環境で監査を有効化するのが良いと想定する（セキュリティ推奨条件「監査がオフの環境」で推奨が表示されるため）。保持期間は組織のデータ保持ポリシーに合わせて設定する。
- **備考**: 操作にはSystem Administrator/System Customizer相当が必要。テーブル/列単位の監査対象設定はPower Apps(make.powerapps.com)側で行う。保持期間設定はCMK暗号化環境・オンプレミスでは利用不可。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/manage-dataverse-auditing>

### 81. Manage agent security with enhanced admin controls

- **階層**: セキュリティ > Manage agent security with enhanced admin controls
- **英語表記**: Security > Manage agent security with enhanced admin controls
- **機能内容**: エージェント(Copilot Studio等)向けのセキュリティ管理を強化する管理者コントロール群。2026-05-31にパブリックプレビュー開始、GAは2026-09予定(2026リリースウェーブ1)。エージェントのセキュリティ態勢管理をPPACのセキュリティ領域で扱う流れの一部。
- **主な設定値と違い**: リリースプラン記載のみで設定項目の詳細は未確認。
- **推奨される設定（想定）**: エージェント全社展開の前提統制としてプレビュー段階から内容を確認しておくのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[セキュリティ(Security)]配下に追加されると想定されるが、正確な呼び出し手順は未確認。
- **備考**: 日本語表記未確認。プレビュー機能。呼び出し手順未確認(リリースプランのみで検証)。
- **参考URL**: <https://learn.microsoft.com/power-platform/release-plan/2026wave1/power-platform-governance-administration/planned-features>

---

## Copilot

### 82. Get started

- **階層**: Copilot > Get started
- **機能内容**: Copilotの仕組み、Copilot機能のデータとセキュリティの基礎、Microsoftの責任あるAI原則を管理者が理解するための学習リソース・ドキュメントを集約したページ。新しいCopilot機能のリリースに合わせてMicrosoftが内容を更新する。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（学習リソースの閲覧ページ）
- **備考**: テナント管理者・環境管理者がアクセス可。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/copilot/copilot-hub>

### 83. What's new

- **階層**: Copilot > What's new
- **機能内容**: 今後提供予定および最近提供開始されたAI機能の通知・更新情報を一元的に表示するページ。管理者は機能の内容と組織への影響を確認し、新機能に備えた環境構成の準備ができる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧ページ）
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/copilot/copilot-hub>

### 84. Settings

- **階層**: Copilot > Settings
- **機能内容**: Copilot/AI関連設定を製品別にグループ化して表示するページ。Power Platform横断の設定は上部のPower Platformセクションに表示される。設定を選択するとパネルが開き、環境または環境グループを選んで[Edit setting]で構成する。Copilot Studioの一部設定はDLPポリシーのドキュメントや[Security]エリアへ誘導される。
- **主な設定値と違い**: 主要例: (1)モデル駆動型アプリのAI機能の利用者制御=特定ユーザーのみ許可/除外リスト以外の全ユーザーに許可の2方式（プレビュー、マネージド環境のみ。対象はCopilotチャット・フォーム入力支援・スマート貼り付け・行の概要・自然言語検索/フィルター・Visualize with Copilot・D365 Salesのリード/営業案件の概要等）。(2)Dynamics 365 SalesのAI Agents/CopilotのON/OFF=既定は全環境でON、OFFにするとD365 Sales側の機能が自動的に無効化。他にPower Pages等の製品別AI設定等。
- **推奨される設定（想定）**: AI機能は既定でONのものが多いため、組織のAI利用方針に沿って環境グループ単位で統制し、本番環境は情報システム部門の確認のうえ段階的に有効化するのが良いと想定する（既定値と一般的なガバナンス観点）。
- **備考**: モデル駆動型アプリの利用者制御はプレビューかつマネージド環境限定で、対応するのは一部のCopilot機能のみ。環境アクセスを持つテナントユーザーは設定の閲覧が可能。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/copilot/copilot-hub>

### 85. Copilot Studio

- **階層**: Copilot > Copilot Studio
- **機能内容**: Copilot Studioで構築されたエージェントの利用状況インサイトのページ。メッセージ（クレジット）消費、アクティブエージェント数（過去28日にアクティブセッションのあるエージェント）、エージェントセッション成功率（会話型は解決率、自律型は実行成功率）を表示し、月間アクティブセッション上位10エージェントの表を確認できる。詳細なライセンス情報はLicensingエリアで確認する。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（分析閲覧ページ）
- **備考**: M365 CopilotのAgent Builderで作成されたエージェントは現時点で対象外。ロールアウト初期は28日ルックバックでデータが蓄積されるため月次データが不完全になる。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/copilot/copilot-hub>

### 86. Power Apps

- **階層**: Copilot > Power Apps
- **機能内容**: Power AppsのAI機能（データ入力エージェント/データ探索エージェント）の利用分析ページ。エージェント別の月間アクティブユーザー数とアクション数（データ入力=Copilotが情報入力を支援したフォーム数、データ探索=グリッドの自然言語検索クエリ数）を表示する。下部の表からエージェントを選ぶと上位環境と利用の多いアプリを調査できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（分析閲覧ページ）
- **備考**: ロールアウト初期は28日ルックバックでデータが蓄積されるため月次データが不完全になる。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/copilot/copilot-hub>

### 87. Power Pages

- **階層**: Copilot > Power Pages
- **機能内容**: Power PagesのAI機能の分析とガバナンスの専用ページ。メーカー向けCopilot（Studio Copilot/Prodev Copilot）とエンドユーザー向けCopilot（チャットエージェント、検索要約、要約API、AIフォーム入力支援、AI要約リスト）のMAU・利用トレンド・有効サイト数を環境単位で切り替えて表示できる。
- **主な設定値と違い**: ガバナンス制御はCopilotのSettingsページ（製品フィルター=Power Pages）から実施。機能単位で環境レベル/サイトレベルに設定でき、選択肢は「On - All sites」「All sites except specific sites」「Specific sites」「None of the sites」の4種。除外/無効の指定はメーカーの構成を上書きする。
- **推奨される設定（想定）**: 外部公開サイトが関わるため、エンドユーザー向けAI機能は必要なサイトに限定（Specific sites）して有効化するのが良いと想定する（一般的なガバナンス観点。公開方針に依存）。
- **備考**: サイトはランタイム9.7.4.xx以降が必要。設定変更はテナントレベル管理者（Power Platform管理者/Dynamics 365管理者）のみ。テナントレベルのPowerShell設定で無効化されている場合は環境レベルで構成不可。旧テナントレベルガバナンス構成機能は非推奨化されCopilotハブへ移行。
- **参考URL**: <https://learn.microsoft.com/en-us/power-pages/admin/copilot-hub>

### 88. Dynamics 365 Sales

- **階層**: Copilot > Dynamics 365 Sales
- **機能内容**: Copilot in Dynamics 365 Salesの利用分析ページ。月間アクティブユーザー数を表示し、下部の表からCopilotを選択すると上位環境と利用の多いアプリを調査できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。AI機能のON/OFF自体はCopilot>SettingsのDynamics 365 Salesセクションで行う。
- **推奨される設定（想定）**: 該当なし（分析閲覧ページ）
- **備考**: 特記事項なし（Learn上ではプレビュー表記なし）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/copilot/copilot-hub>

### 89. Dynamics 365

- **階層**: Copilot > Dynamics 365
- **機能内容**: 財務と運用アプリやProject OperationsなどDynamics 365アプリケーション向けAIエージェントを展開するページ。エージェント展開ウィザードにより、ガイド付きのエンドツーエンド設定で構成を簡素化し、環境間で一貫したエージェント展開ができる。
- **主な設定値と違い**: 設定項目なし（ウィザードによる展開操作のみ）
- **推奨される設定（想定）**: 該当なし（展開の要否は対象アプリの導入計画に依存）
- **備考**: 特記事項なし。ウィザードの詳細はDynamics 365側ドキュメント（agent-deployment）参照。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/copilot/copilot-hub>

---

## 監視（Monitor）

### 90. 概要

- **階層**: 監視 > 概要
- **英語表記**: Monitor > Overview
- **機能内容**: 監視エリアのトップページ。トリガーされたカスタムアラートの状態（重大度別内訳と直近のトップ優先項目）と、Microsoft定義済みアラート（高使用リソースの成功率/可用性90%未満）のトリガー状況を2枚のカードで表示し、運用正常性が低下したリソースへ注意を促す。カード内の項目を選択するとトリガー元リソースの一覧とメトリック推移を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧ページ）
- **備考**: テナントレベル分析ONが前提。メトリックは最大28日・イベントログは最大7日保持。推奨（Recommendations）の表示はマネージド環境のみ。メトリックは日次集計でリアルタイムではない。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/monitoring/monitoring-overview>

### 91. Power Apps

- **階層**: 監視 > Power Apps
- **英語表記**: Monitor > Power Apps
- **機能内容**: キャンバスアプリ/モデル駆動型アプリ/コードアプリの正常性メトリック（アプリ起動成功率、TTI、TTFL、セッション数、データ要求成功率/待機時間、行の概要ドウェル時間等）を表示するページ。リソースを選択すると時系列チャート・推奨事項・関連ログを確認でき、推奨はメーカーへの共有も可能。
- **主な設定値と違い**: 設定項目なし（表示・操作が中心）。リソース詳細ペインの[+ New alert rule]から当該リソースへのアラート作成が可能。メーカーへの分析データ公開はPowerShell（Set-AdminPowerAppEnvironmentMakerAnalyticsSettings）で環境単位に制御（メーカー閲覧は既定ON、セッションID等EUPI表示は既定OFF）。
- **推奨される設定（想定）**: 該当なし（閲覧が主体。重要アプリへのアラート設定は状況依存）
- **備考**: キャンバスアプリ/モデル駆動型アプリはGA、行の概要ドウェル時間メトリックはプレビュー。モバイル利用のキャンバスアプリはテレメトリが送信されない。時間系メトリックは75パーセンタイルのみ。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/monitoring/monitor-power-apps>

### 92. Power Automate

- **階層**: 監視 > Power Automate
- **英語表記**: Monitor > Power Automate
- **機能内容**: クラウドフロー（成功率・実行数・平均所要時間）とデスクトップフロー（キュー待機時間）の正常性メトリックと推奨を表示するページ（GA）。作業キュー（Queued/Processed/SLA違反/SLAリスク/ビジネス例外/IT例外/汎用例外の日次集計）はパブリックプレビューで提供される。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧が主体）
- **備考**: 作業キューのメトリックはパブリックプレビュー。ユーザー作成のクラウドフローのみが対象で、SLA構成時などのシステム生成フローは表示されない。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/monitoring/monitor-power-automate>

### 93. Copilot Studio

- **階層**: 監視 > Copilot Studio
- **英語表記**: Monitor > Copilot Studio
- **機能内容**: Copilot Studioで作成された会話型/自律型エージェントの正常性メトリックを表示するページ。エージェントセッション成功率（自律型はタスク実行成功、会話型はセッション解決の割合）と直近のエージェントセッション数（1日の個別ユーザーセッション数）を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧ページ）
- **備考**: 両メトリックともプレビュー段階（パブリックプレビュー）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/monitoring/monitor-copilot-studio>

### 94. Alerts

- **階層**: 監視 > Alerts
- **英語表記**: Monitor > Alerts
- **機能内容**: Monitorのメトリックに対するカスタム閾値アラートを作成・管理するページ。環境スコープまたは特定リソースへのアラート規則を作成でき、[Alert rules]タブで編集・削除・オン/オフを行う。Microsoft定義済みアラート（高使用リソースの成功率/可用性90%未満。既定でON・編集不可・メール通知なし）もページ下部で確認できる。
- **主な設定値と違い**: アラート規則の主要設定: 規則名/製品（Power Apps・Power Automate・Copilot Studio）/製品種類/スコープ（環境またはリソース）/メトリック/演算子（Is Under・Is Over・Equals）/しきい値/重大度（Low・Medium・High=分類ラベルで評価頻度や通知には影響しない）/通知タイプ（None=画面確認のみ、Email=本人+最大4名へPowerPlat-noreply@microsoft.comから送信）。リソーススコープではデータレビュー期間（24時間/1時間）も設定可（プレビュー、コードアプリのみ）。同時にONにできる規則はテナントで50件まで。
- **推奨される設定（想定）**: 本番影響の大きいメトリック（起動成功率・エラー率等）から少数の規則で開始し、通知タイプはEmailとして命名規則を統一するのが良いと想定する（Learn記載のベストプラクティス）。
- **備考**: アラートを設定できるのはマネージド環境のみ。テナント管理者または環境管理者が必要で、新しい管理センターの利用が前提。評価は24時間ごとでリアルタイムではない。定義済みアラートは現時点で無効化不可。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/monitoring/alerts>

### 95. Logs

- **階層**: 監視 > Logs
- **英語表記**: Monitor > Logs
- **機能内容**: メトリック算出元のランタイムイベントログ・エラーログを閲覧・ダウンロードするページ。リソースとメトリックを選択して関連ログを表示するほか、リソース詳細の[See logs]からも参照でき、オフライン分析用にダウンロードできる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧ページ）
- **備考**: 現時点ではエラー条件のイベントログのみ利用可能で、メトリックの推奨に関連するログに限られる。保持は最大7日。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/monitoring/logs>

---

## 展開（Deployment）

### 96. Get started

- **階層**: 展開 > Get started
- **英語表記**: Deployment > Get started
- **機能内容**: ALM（アプリケーションライフサイクル管理）のベストプラクティスに基づき展開を設定するための学習コンテンツ・ガイダンスを提供するセクション。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（学習コンテンツの閲覧ページ）
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/alm/admin-deployment-hub>

### 97. Pipelines

- **階層**: 展開 > Pipelines
- **英語表記**: Deployment > Pipelines
- **機能内容**: 選択したパイプラインホスト内の全アクティブパイプラインを一覧表示するページ。委任された展開（サービスプリンシパル）のデプロイ要求の承認/却下もここで行い、承認するとソリューションが展開されソリューションオブジェクトとセキュリティロールが自動共有される。ホスト間のデータ集約はなく、ホストを切り替えて確認する。
- **主な設定値と違い**: 設定項目なし（一覧表示・承認/却下操作のみ）。高度なパイプライン構成はホスト環境のDeployment Pipelines Configurationアプリで行う。
- **推奨される設定（想定）**: 本番環境への展開はサービスプリンシパルによる委任された展開を設定し承認を必須とするのが良いと想定する（Microsoftがセキュアな展開方法として推奨）。
- **備考**: パイプラインのターゲット環境はマネージド環境必須。2026年2月以降、未対応のターゲット環境はMicrosoftによる自動有効化が開始。現時点でDeployment Pipelines Configurationアプリの全機能は本ページに未搭載。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/alm/admin-deployment-hub>

### 98. Pipelines > Run history

- **階層**: 展開 > Pipelines > Run history
- **英語表記**: Deployment > Pipelines > Run history
- **機能内容**: 選択ホストが管理する全展開履歴のビュー。各展開の開始/終了時刻、パイプライン、ソース（開発・エクスポート元環境）、ターゲット（展開先環境）、状態（進行中/成功/失敗/キャンセル）、ソリューション名とバージョンを確認できる。フィルター変更で最大過去365日分を表示できる。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧ビュー。マネージド環境化の対象洗い出しには過去180日フィルターでターゲット環境を確認する使い方がLearnに記載）
- **備考**: データのエクスポートやレポート生成などの追加情報はDeployment Pipelines Configurationアプリ側で利用。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/alm/admin-deployment-hub>

### 99. Pipelines > Failed deployments

- **階層**: 展開 > Pipelines > Failed deployments
- **英語表記**: Deployment > Pipelines > Failed deployments
- **機能内容**: 失敗した展開のみを抽出した専用ビュー。失敗の特定とトラブルシューティングを迅速化し、操作が[Deploy]であった失敗展開は詳細パネルの[Retry]から再実行できる（確認メッセージ表示あり）。
- **主な設定値と違い**: 設定項目なし（表示・Retry操作のみ）
- **推奨される設定（想定）**: 該当なし（操作ビュー）
- **備考**: Retryは操作種別がDeployの場合のみ。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/alm/admin-deployment-hub>

### 100. Settings

- **階層**: 展開 > Settings
- **英語表記**: Deployment > Settings
- **機能内容**: 選択中のパイプラインホストごとに展開関連設定を管理するページ。設定はホスト単位で個別に管理される。
- **主な設定値と違い**: (1)パイプライン環境の自動マネージド環境化=ONにすると展開時にターゲット環境が自動的にマネージド環境へ変換される。(2)リージョン間ソリューション展開=オプトインで別地域の環境間展開を許可（テナント内で地域を跨いだデータ共有が発生する点に注意）。(3)共有されたソリューションのメーカーによるインポート許可=ホストに保存された展開済みソリューションを、共有を受けた非管理者もインポート可能にする。(4)カスタムパイプラインホストの既定化=テナント既定ホストを1つ設定して個人用パイプラインを置き換え（Platform host選択時のみ表示。設定後は非管理者はカスタムホストでアクセス許可を付与されない限りパイプラインを使用不可）。
- **推奨される設定（想定）**: 自動マネージド環境化はONが良いと想定する（2026年2月以降Microsoftが未対応ターゲットの自動有効化を開始するため、先行して準拠状態にできる）。リージョン間展開はデータ所在地要件を情報システム部門が確認のうえで判断するのが良いと想定する（状況依存）。
- **備考**: マネージド環境には自動ライセンス要求（autoclaim）ポリシーが適用されるためライセンス容量の事前確認が必要。各設定の既定値はLearn上に明記なし（未確認）。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/alm/admin-deployment-hub>

---

## ライセンス（Licensing）

### 101. Power Apps

- **階層**: ライセンス > Power Apps
- **英語表記**: Licensing > Power Apps
- **機能内容**: Power Appsのライセンス消費を追跡・管理するプレビュー機能のページ。購入/割当/使用中ライセンス数、アプリ起動に使われたライセンス種類、スタンドアロンライセンスが必要なユーザーの把握に役立つ。[Download Reports]で詳細データをエクスポートできる。
- **主な設定値と違い**: 設定項目は少なく表示・レポート出力・割当操作が中心。Download Reportsの種類: Active users（起動アプリ・最終起動・アプリパス/従量課金/サブスクリプションの別）/All licensed users（ライセンス割当済み全ユーザー）/Users requiring licenses in Managed Environments（マネージド環境で適切なライセンスなしにアプリを起動したユーザー。当月に起動のあったユーザーのみ掲載）。
- **推奨される設定（想定）**: 割当済みで未使用のライセンスと、マネージド環境の要ライセンスユーザーをレポートで定期確認するのが良いと想定する（ライセンス最適化とコンプライアンスの一般観点）。
- **備考**: プレビュー機能（本番利用は想定されず機能制限の可能性あり）。Summaryビューと割当はPower Platform管理者/Dynamics 365管理者、環境ビューは環境管理者も可。テナント設定[Tenant licensing summary view]で環境管理者へSummaryビューを開放可能。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/view-license-consumption-issues>

### 102. Power Apps > Summary

- **階層**: ライセンス > Power Apps > Summary
- **英語表記**: Licensing > Power Apps > Summary (tab)
- **機能内容**: テナント全体のPower Appsライセンス消費のサマリータブ。ユーザー単位ライセンス（過去90日の起動実績ベースの使用数・割当数・購入数）、アプリ単位ライセンス（環境への割当数・購入数）、従量課金プラン数、月次のユーザー単位/アプリ単位ライセンス消費トレンドをウェブパーツで表示する。
- **主な設定値と違い**: [Manage capacity]リンクからアプリパスの環境割当や従量課金プラン設定の確認・更新が可能。表示が中心のため他の設定項目なし。
- **推奨される設定（想定）**: 該当なし（閲覧が主体）
- **備考**: プレビュー機能。アプリパス消費は月末にリセットされる。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/view-license-consumption-issues>

### 103. Power Apps > Environments

- **階層**: ライセンス > Power Apps > Environments
- **英語表記**: Licensing > Power Apps > Environments (tab)
- **機能内容**: 選択した環境単位でPower Appsのライセンス消費を追跡するタブ。環境を選択して当該環境のライセンス使用状況を確認する。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧タブ）
- **備考**: プレビュー機能。環境管理者もアクセス可。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/view-license-consumption-issues>

### 104. Power Automate

- **階層**: ライセンス > Power Automate
- **英語表記**: Licensing > Power Automate
- **機能内容**: Power Automateのライセンス消費を追跡するプレビュー機能のページ。Summaryタブでは過去30日のライセンス種類別（Dynamics 365/Microsoft 365/フロー単位/Power Apps Premium/従量課金/試用/開発者）のアクティブユーザー数・ユニークフロー数・割当/購入ライセンス数と、[Attention needed]（所有者のないフロー、標準/期限切れライセンスで実行されるプレミアムフロー、コンテキスト外フロー）を表示する。Environmentsタブでは環境単位の消費とマネージド環境化の推奨アクションを確認できる。
- **主な設定値と違い**: 設定項目なし（表示・CSVダウンロードのみ。ライセンス種類を選択してダウンロードを開始し、生成後5日間は再ダウンロード可能な非同期処理）。
- **推奨される設定（想定）**: [Attention needed]に挙がる所有者なしフローやライセンス不整合のフローを定期的に確認・是正するのが良いと想定する（ライセンスコンプライアンスの一般観点）。
- **備考**: プレビュー機能。閲覧はPower Platform管理者/Dynamics 365管理者。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/view-license-consumption-power-automate>

### 105. Dataverse

- **階層**: ライセンス > Dataverse
- **英語表記**: Licensing > Dataverse
- **機能内容**: Dataverseストレージ容量（データベース/ファイル/ログ）のテナント・環境単位の使用状況を追跡し、環境への容量割り当てを行うページ。Summaryビューと環境ビューがあり、前払いエンタイトルメントと従量課金の使用分の両方が表示される。
- **主な設定値と違い**: [Manage capacity]による環境への容量割り当て、超過時の扱いの選択、メールアラートのオプトイン等（詳細はSummary行参照）。
- **推奨される設定（想定）**: 状況依存（Summary行参照）。
- **備考**: 特記事項なし（各タブの詳細は子行参照）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 106. Dataverse > Summary

- **階層**: ライセンス > Dataverse > Summary
- **英語表記**: Licensing > Dataverse > Summary
- **機能内容**: ストレージ種類別使用量タイルでDatabase/File/Logの前払いエンタイトルメントと消費（Dataverseと財務と運用=Operationsの双方）、予約容量、従量課金使用分を表示する。上位消費環境タイル、種類別の日次トレンド、ライセンス別エンタイトルメント内訳（See Dataverse capacity per license）も確認できる。[Manage capacity]で環境へ容量を割り当てる。
- **主な設定値と違い**: 容量割り当て: 環境を選択しDatabase/File/Logの値（正の整数・利用可能容量以内）を設定。消費が割当の一定割合に達した際にテナント/環境管理者へ日次メールを送るオプトイン設定あり。超過時の扱いは「テナントの容量プールから利用」または「従量課金プランへの請求」を選択。
- **推奨される設定（想定）**: 重要環境には容量を事前割り当てし、メールアラートをオプトインしておくのが良いと想定する（テナント全体の容量超過時は環境の作成・コピー・復元等が停止するため予防する観点。割当自体の要否は状況依存）。
- **備考**: 容量割り当てができるのはGlobal管理者/Power Platform管理者/Dynamics 365管理者。割当超過は現時点でソフト制限（85%超で通知のみ）。DatabaseとFileはDataverse/Operationsで結合プール、Logは別管理。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 107. Dataverse > Environments

- **階層**: ライセンス > Dataverse > Environments
- **英語表記**: Licensing > Dataverse > Environments (tab)
- **機能内容**: 環境単位の使用状況ビュー。ストレージ種類別の割当・消費・従量課金使用に加え、[Consumption per table]でDataverseテーブル別の消費量と最大過去3か月の日次トレンドを確認できる。Dataverse search（旧RelevanceSearch）のインデックス消費もDataverseSearchテーブルとして環境レベルで表示される。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧ビュー）
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 108. Dataverse > Dataverse storage advisor (preview)

- **階層**: ライセンス > Dataverse > Dataverse storage advisor (preview)
- **英語表記**: Licensing > Dataverse > Dataverse storage advisor (preview)
- **機能内容**: テーブルレベルのストレージ消費を分析し、クリーンアップ可能なデータを推奨するプレビュー機能。Licensing>Dataverseの容量ビュー上にバナー・[Clean up]列・[Free up storage space]セクションとして表示され、クリーンアップ条件に合致するレコードのプレビューもできる。
- **主な設定値と違い**: 推奨に対するアクション選択: (1)アーカイブポリシー作成=長期保持へ移動（監査・コンプライアンス用に保全しつつアクティブ容量を解放）、(2)一括削除=不要データをBulk deleteで削除、(3)Manage capacity=同じビューから容量割当を調整。テーブルトレンドパネルにはクリーンアップ推奨のLearn記事も表示。
- **推奨される設定（想定）**: 削除ではなく長期保持ポリシーによるアーカイブを優先検討するのが良いと想定する（データを保全しつつアクティブ容量を解放できるため。要否は組織の保持要件に依存）。
- **備考**: プレビュー機能。段階的ロールアウト中で利用できないテナントがある。推奨はクリーンアップ余地のある環境にのみ表示。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 109. Copilot Studio

- **階層**: ライセンス > Copilot Studio
- **英語表記**: Licensing > Copilot Studio
- **機能内容**: Copilot Studioのクレジット（メッセージ）容量を管理するページ。Summaryタブに従量課金クレジット（適用中の課金プラン数と月初来の課金クレジット）とプリペイド容量（購入/割当/消費）のカード、Copilot credits capacityタブに製品別消費・過去3か月の日次トレンド・環境別使用量、Environmentsタブに環境ごとの消費内訳（エージェント別・機能別の課金/非課金クレジット）を表示する。Copilot Chat/Standard/GitHub Copilotなど全ハーネス横断の統合容量管理を提供する。
- **主な設定値と違い**: [Manage Capacity]（またはManage Copilot credits/Manage sessions）で環境へのCopilotクレジット/セッション割当。超過時は「テナントの利用可能容量から利用」か「従量課金プランへ請求」を選択。[Manage Agents]でエージェント別の月次消費上限を設定でき、ガードレールとして上限接近時の管理者通知と上限到達時の自動停止（ハードストップ）、エージェントのオフ操作、状態表示（Within/Nearing/Over limit）がある。
- **推奨される設定（想定）**: 課金対象エージェントには月次上限と通知を設定するのが良いと想定する（想定外のクレジット消費・課金を防ぐガバナンス観点）。
- **備考**: 当初はLicensing配下か不明とされていたが、Learn（manage-copilot-studio-messages-capacity、2026-08更新）で[Licensing]>[Products]>[Copilot Studio]配下であることを確認済み。プリペイド容量が枯渇するとエージェントフローの新規実行はブロックされる（親エージェントのフロー以外の応答は継続）。M365 Copilot Chatの消費は専用環境として表示。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/manage-copilot-studio-messages-capacity>

### 110. Capacity add-ons

- **階層**: ライセンス > Capacity add-ons
- **英語表記**: Licensing > Capacity add-ons
- **機能内容**: テナントのストレージ容量と容量アドオンを確認・管理するCapacityページ。Summary/Dataverse/Microsoft Teams/Add-ons/Trialの各タブで構成され、旧UIの[リソース]>[容量]に相当する。
- **主な設定値と違い**: アドオンの環境割当やレポートのダウンロード等は各タブで実施（詳細は各タブ行参照）。
- **推奨される設定（想定）**: 状況依存（各タブ行参照）。
- **備考**: Summaryタブの表示にはテナント管理者/Power Platform管理者/Dynamics 365管理者ロールが必要（環境管理者はテナント設定で許可された場合のみ）。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 111. Capacity add-ons > Summary

- **階層**: ライセンス > Capacity add-ons > Summary
- **英語表記**: Licensing > Capacity add-ons > Summary (tab)
- **機能内容**: テナント全体のストレージ使用状況を示す既定ビュー。ストレージ容量使用量（File and database/Log/Database onlyの対象テーブル分類）、ソース別容量（組織既定付与/ユーザーライセンス/追加購入/合計）、環境別上位使用量、アドオンセクション（[Manage]による割当と[Download reports]）を表示する。
- **主な設定値と違い**: アドオンセクションの[Manage]から環境への割当が可能。[Download reports]で使用状況レポートを取得（レポートは30日で期限切れ）。表示が中心のため他の設定項目なし。
- **推奨される設定（想定）**: 該当なし（閲覧が主体）
- **備考**: Summaryタブは2023年4月以降テナント管理者/Power Platform管理者/Dynamics 365管理者のみ表示（権限のない環境管理者はDataverseタブへリダイレクト）。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 112. Capacity add-ons > Dataverse

- **階層**: ライセンス > Capacity add-ons > Dataverse
- **英語表記**: Licensing > Capacity add-ons > Dataverse (tab)
- **機能内容**: 環境レベルの容量ビュー。環境ごとのDatabase/File/Log消費を一覧表示し、[Details]ボタンで実際のデータベース/ファイル/ログ使用量と上位テーブルの推移を確認できる。CSVダウンロードと環境名・環境種類での検索が可能。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧ビュー）
- **備考**: Microsoft Teams/試用/プレビュー/サポート/開発者環境は容量に算入されず0GB表示。既定環境には3GB Database+3GB File+1GB Logの込み容量があり、一覧では超過分のみ表示（実使用量はDetailsで確認）。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 113. Capacity add-ons > Microsoft Teams

- **階層**: ライセンス > Capacity add-ons > Microsoft Teams
- **英語表記**: Licensing > Capacity add-ons > Microsoft Teams (tab)
- **機能内容**: Microsoft Teams環境が使用するストレージ容量を表示するタブ。CSVダウンロードと環境名・種類での検索が可能。Teams環境の使用量は組織のDataverse容量には算入されない。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧タブ）
- **備考**: 特記事項なし。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 114. Capacity add-ons > Add-ons

- **階層**: ライセンス > Capacity add-ons > Add-ons
- **英語表記**: Licensing > Capacity add-ons > Add-ons (tab)
- **機能内容**: 組織が購入した容量アドオン（アプリパス、フロー/業務プロセス、ポータルページビュー/ログイン、AI Builderクレジット等）の割当状況を使用量ゲージで表示し、環境へ割り当てるタブ。[+ Assign to an environment]または環境選択後の[Manage add-ons]から割当を行う。
- **主な設定値と違い**: [Manage add-ons]パネルで環境を選択し、利用可能容量の範囲でアドオン種類ごとの数量を割当。テナント設定[Add-on capacity assignments]を[Only specific admins]にすると、割当操作をDynamics 365管理者/Power Platform管理者に限定できる。
- **推奨される設定（想定）**: アドオン割当はテナント設定で特定の管理者に限定するのが良いと想定する（誤割当や無秩序な消費を防ぐガバナンス観点。実施は情報システム部門の確認と指示のもとで行う）。
- **備考**: アドオンを保有するテナントのみタブが表示される。Dataverseストレージ容量アドオンはテナントレベルに加算されるため環境割当は不要。大量割当にはプログラムによる一括割当チュートリアル（プレビュー）あり。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-add-on>

### 115. Capacity add-ons > Trial

- **階層**: ライセンス > Capacity add-ons > Trial
- **英語表記**: Licensing > Capacity add-ons > Trial (tab)
- **機能内容**: 試用環境が使用するストレージ容量を表示するタブ。CSVダウンロードと環境名・種類での検索が可能。試用環境の使用量は組織のDataverse容量には算入されない。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）
- **推奨される設定（想定）**: 該当なし（閲覧タブ）
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage>

### 116. Pay-as-you-go plans

- **階層**: ライセンス > Pay-as-you-go plans
- **英語表記**: Licensing > Pay-as-you-go plans
- **機能内容**: 従量課金の課金プラン（Billing plans）を作成・管理するページ。[New billing plan]でAzureサブスクリプションに紐づくプランを作成し、環境をリンクすると当該環境の使用量がAzureサブスクリプションへ従量請求される。旧UIの[請求]>[請求プラン]に相当する。
- **主な設定値と違い**: 新規プラン作成時の設定: プラン種類（Azure subscription/Microsoft 365 Copilot Chat）、プラン名、Azureサブスクリプション、リソースグループ（Power Platformアカウントリソースが作成される）、対象のPower Platform製品（適用メーター）、リージョンとリンクする環境（従量課金はproduction/sandbox環境が対象）。M365 Copilot Chat種類で作成すると専用環境「Microsoft 365 Copilot Chat」が自動プロビジョニングされる（管理者による削除は不可、プランからのリンク解除は可）。従量課金の停止はプランからの環境削除またはプラン削除で行う。
- **推奨される設定（想定）**: 状況依存。プリペイド容量の枯渇による業務停止リスクを避けたい環境では従量課金プランのリンクが良いと想定する（Microsoftが柔軟性・事業継続性の利点として説明。コスト管理はAzure側の予算監視と併用）。
- **備考**: プラン作成は環境管理者（自作プランのみ編集可）/Power Platform管理者/Global管理者/Dynamics 365管理者。Azure側でサブスクリプションの所有者/共同作成者相当の権限が必要。プランを削除してもAzure側のPower Platformアカウントリソースは自動削除されない。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/pay-as-you-go-set-up>

### 117. Power Pages > 容量管理 / ライセンスサマリー

- **階層**: ライセンス > Power Pages > 容量管理 / ライセンスサマリー
- **英語表記**: Licensing > Power Pages > Capacity management / Licensing summary
- **機能内容**: Power Pagesの認証済みMAU/匿名MAUの2容量カテゴリについて、テナント/環境/サイトの各レベルで割り当てと消費を管理するビュー。ライセンスサマリー(ライセンス種別カード・割り当て円グラフ・消費履歴グラフ)、事前購入容量の環境への割り当て([Manage capacity]ペイン)、レガシーライセンス(ページビュー/ログイン、Portal Add-on)からの移行ビューを提供する。
- **主な設定値と違い**: 容量カテゴリのピボット(認証済み/匿名)、期間(当月/過去2か月日次/過去12か月月次)、[Migration view]トグル(レガシーサイトの消費を現行容量換算で表示)、環境毎の[Assigned units]変更。データ反映は最大24時間遅延。
- **推奨される設定（想定）**: レガシーライセンスモデルのサイトが残る場合は移行ビューで必要容量を試算したうえで現行モデルへの移行計画が立てられるのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペイン[ライセンス(Licensing/Billing>Licenses)]>製品セレクターで[Power Pages]を選択。環境レベルは[Environments]タブから環境を選択。
- **備考**: 日本語表記未確認。左ペインリストのライセンス配下にPower Pagesが未収載だった。一部ドキュメントでは(preview)表記が併存する。
- **参考URL**: <https://learn.microsoft.com/power-pages/admin/capacity-management>

---

## サポート（Support）

### 118. サポート リクエスト

- **階層**: サポート > サポート リクエスト
- **英語表記**: Support > Support requests
- **機能内容**: テナントのサポート要求を作成・表示・管理する画面。アクティブ/解決済みの要求一覧、各要求の詳細、Microsoftとのやり取り履歴、高度な診断への同意状態を確認できる。[Get support]からAI搭載のサポート エージェント(不調時はWebフォームの代替体験に切替)でセルフヘルプの解決策確認とサポート要求作成を行う。
- **主な設定値と違い**: 画面固有の恒久的な設定項目は少なく、一覧のフィルター(状態=開いている/クローズ/すべて、作成者=自分/他ユーザー、表示件数、キーワード検索)、Excelへのエクスポート、要求ごとの編集(高度な診断への同意・連絡先)とクローズ操作が中心。作成時には製品、技術/アドバイザリ種別、サポート プラン、重要度(Severity A等)、診断同意、ライブ チャット希望を設定する。関連するテナント設定として「Support requests visibility」(サポート ページへのアクセス権を持つユーザーに、他ユーザーが作成した要求を表示させる)がある。
- **推奨される設定（想定）**: 高度な診断への同意は、トラブルシューティングに必要な場合にケース単位で付与するのが良いと想定する(Microsoftは同意なしにテナント/環境のデータへアクセスできないとLearnに明記)。重要度は実態に即して設定するのが良いと想定する(低優先の問題にSeverity Aを設定すると自動的に適切な重要度へ格下げされるとLearnに記載)。他ユーザーの要求の表示可否(Support requests visibility)は運用体制に依存するため状況依存。
- **備考**: 閲覧にはBilling Admin/Environment Admin(DataverseのSystem Admin)/Power Platform Admin/Helpdesk Admin/Fabric Admin等、Learn記載の所定セキュリティ ロールのいずれかが必要。セルフヘルプはサポート プラン不要だが、サポート要求の作成には有効なサポート プラン(Subscription/Professional Direct/Unified)が必要。解決済み要求の保持は最大18か月。[Report outage]ボタンはテナントにより表示有無が異なる。AI生成コンテンツは誤りを含む可能性がある旨Learnに明記。テナント設定「Support requests visibility」の既定値と日本語表記はLearn未記載のため未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/get-help-support>

### 119. Service health

- **階層**: サポート > Service health
- **英語表記**: Support > Service health
- **機能内容**: Dynamics 365およびPower Platform製品のサービス正常性を確認する画面。アクティブおよび最近解決されたインシデント/アドバイザリを製品別に一覧表示する。サポート要求の作成フロー中にもService Healthカードとして関連アラートが提示される。
- **主な設定値と違い**: 設定項目なし(表示のみ)。表示フィルターとして製品カテゴリ、問題の種類(すべて/アドバイザリ/インシデント)、状態(すべて/アクティブ/解決済み)を指定できる。
- **推奨される設定（想定）**: 該当なし(閲覧画面)。メールでの更新通知を購読する場合はMicrosoft 365管理センター側のサービス正常性で行えるとLearnに記載。
- **備考**: URLは/support/serviceHealth(get-help-supportのLearn記事に記載)。Learnの手順ではDynamics 365管理者またはPower Platform管理者でのサインインを前提に記載。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/view-service-health>

### 120. Known issues

- **階層**: サポート > Known issues
- **英語表記**: Support > Known issues
- **機能内容**: 修正が特定済みまたは進行中の製品既知の問題を検索・閲覧する画面。各問題の詳細ページで問題の説明と、提供されている場合は回避策(Workaround)や修正時期の情報を確認できる。サポート要求作成時にも、該当する既知の問題があればCopilotタブに表示される。
- **主な設定値と違い**: 設定項目なし(表示・検索のみ)。フィルターとして製品カテゴリ(既定では既知の問題がある全製品が選択)、状態(すべて/アクティブ=対応中/解決済み=修正済みだが展開済みとは限らない)、キーワード検索を指定できる。
- **推奨される設定（想定）**: 該当なし(閲覧画面)。Learnでは、問題が既知の問題に掲載されている場合はサポート要求の作成は不要(修正進行中で詳細ページが更新される)とされ、詳細ページのURLをブックマークして更新を確認する方法が案内されている。
- **備考**: 日本語表記未確認。既知の問題の対象製品の網羅範囲はLearn未記載のため未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/view-known-issues>

---

## 設定 (歯車アイコン)（Settings (gear icon)）

### 121. Power Platform 設定

- **階層**: 設定 (歯車アイコン) > Power Platform 設定
- **英語表記**: Settings (gear icon) > Power Platform settings
- **機能内容**: 歯車メニューの項目で、選択すると[管理]>[テナント設定]ページへ遷移する(歯車アイコン→[Power Platform settings]で到達できるとLearnのテナント設定記事に明記)。テナント全体に適用される設定を管理する入口となる。
- **主な設定値と違い**: この項目自体に設定値はなく、テナント設定ページへのリンク。遷移先の主な設定は、運用/サンドボックス・試用版・開発者環境の作成者制御、アドオン容量割当の制御、テナント レベル分析、Copilotフィードバック/データ共有、環境ルーティング(マネージド環境限定)、Support requests visibility、容量/ライセンス サマリー閲覧者の制御等。
- **推奨される設定（想定）**: リンク項目自体は該当なし。遷移先のテナント設定では、ガバナンス観点から環境作成や容量割当を情報システム部門の特定管理者に限定する運用が良いと想定する(Learnでも環境作成・容量割当の制御が管理項目として提供されている)。実施対応者は確認と指示の上で行う想定。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の歯車(設定)アイコン→[Power Platform 設定]を選択。
- **備考**: Learn(power-platform-settings)には歯車メニューの閲覧にPower Platform管理者ロール、更新にグローバル管理者ロールが必要と記載。一方テナント設定記事ではGlobal Administrator/Power Platform Administrator/Dynamics 365 Administratorがアクセス可と記載され、両記事で記述に差異あり(要実機確認)。歯車メニュー内の正確な日本語表記は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/tenant-settings>

### 122. セッションの詳細

- **階層**: 設定 (歯車アイコン) > セッションの詳細
- **英語表記**: Settings (gear icon) > Session details
- **機能内容**: 歯車メニューの項目で、現在のサインイン セッションの詳細情報(セッションID等)を表示するダイアログとされる。サポートへの問い合わせ時に問題の切り分け情報として提示する用途が想定される。
- **主な設定値と違い**: 設定項目なし(表示のみ)。
- **推奨される設定（想定）**: 該当なし。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の歯車(設定)アイコンから選択。
- **備考**: PPACの歯車メニューを解説するLearn記事(power-platform-settings)の一覧に本項目の記載がなく、表示内容の詳細はLearnで未確認。同記事の一覧には代わりに[Notifications](通知)が記載されており、メニュー構成の記述と実画面に差異がある可能性あり。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-settings>

### 123. テーマ

- **階層**: 設定 (歯車アイコン) > テーマ
- **英語表記**: Settings (gear icon) > Theme
- **機能内容**: 歯車メニューの項目。用意されたテーマからPower Platform管理センターの画面の外観(配色)を変更する。
- **主な設定値と違い**: 提供されるテーマからの選択(選択肢の一覧・既定値はLearn未記載)。
- **推奨される設定（想定）**: 該当なし(個人の表示設定であり管理上の影響はないと想定する)。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の歯車(設定)アイコンから選択。
- **備考**: Learnでは[Themes]として記載。テーマの選択肢・既定値の詳細は未確認。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-settings>

### 124. パスワードの変更

- **階層**: 設定 (歯車アイコン) > パスワードの変更
- **英語表記**: Settings (gear icon) > Change password
- **機能内容**: 歯車メニューの項目。Microsoft 365のすべてのアプリとサービスで使用するサインイン パスワードを変更する。
- **主な設定値と違い**: 設定項目なし(パスワード変更操作のみ)。
- **推奨される設定（想定）**: 該当なし(操作項目)。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の歯車(設定)アイコンから選択。
- **備考**: Learnでは[Password]として記載。実際の変更画面(マイ アカウント ポータル等)への遷移先はLearn未記載のため未確認。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-settings>

### 125. 連絡先の基本設定

- **階層**: 設定 (歯車アイコン) > 連絡先の基本設定
- **英語表記**: Settings (gear icon) > Contact preferences
- **機能内容**: 歯車メニューの項目。メール・電話など、本人への連絡に関する基本設定を変更する。
- **主な設定値と違い**: メール/電話の連絡設定(個別の設定項目・既定値はLearn未記載)。
- **推奨される設定（想定）**: 該当なし(個人設定)。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の歯車(設定)アイコンから選択。
- **備考**: Learnでは[Contact preferences]として記載。詳細な設定項目は未確認。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/power-platform/admin/power-platform-settings>

---

## 管理センターのリンク（Admin center links）

### 126. Microsoft 365 管理センター

- **階層**: 管理センターのリンク > Microsoft 365 管理センター
- **英語表記**: Admin center links > Microsoft 365 admin center
- **機能内容**: Microsoft 365管理センター(admin.microsoft.com)へのリンク。ユーザーの作成/ライセンス割当、Teamsとグループ、役割(Entraロール割当)、課金、サポート、サービス正常性・メッセージ センター、各専門管理センターへの入口など、Microsoft 365全体の中核管理を行うポータル。
- **主な設定値と違い**: 設定項目なし(外部管理センターへのリンク)。
- **推奨される設定（想定）**: 該当なし(リンク項目)。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の関連管理センターへのリンクから遷移。
- **備考**: リンク先のMicrosoft 365管理センターの機能自体はLearnで確認済みだが、PPAC上のリンクの正確な表記・配置を説明するLearn記事は未確認。利用には所定の管理者ロールが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/microsoft-365/admin/admin-overview/admin-center-overview>

### 127. Microsoft Entra 管理センター

- **階層**: 管理センターのリンク > Microsoft Entra 管理センター
- **英語表記**: Admin center links > Microsoft Entra admin center
- **機能内容**: Microsoft Entra管理センター(entra.microsoft.com)へのリンク。ユーザー/グループ/デバイス/アプリケーション、ロール、条件付きアクセス、多要素認証、ID保護(ID Protection)、IDガバナンス等、Microsoft Entra製品群のID管理を一元的に行うポータル。
- **主な設定値と違い**: 設定項目なし(外部管理センターへのリンク)。
- **推奨される設定（想定）**: 該当なし(リンク項目)。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の関連管理センターへのリンクから遷移。
- **備考**: リンク先のEntra管理センターの機能自体はLearnで確認済みだが、PPAC上のリンクの正確な表記・配置を説明するLearn記事は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/entra/fundamentals/entra-admin-center>

### 128. Power BI 管理ポータル

- **階層**: 管理センターのリンク > Power BI 管理ポータル
- **英語表記**: Admin center links > Power BI admin portal
- **機能内容**: Power BI管理ポータル(現在はMicrosoft Fabric管理ポータルに統合)へのリンク。テナント設定、容量設定、ワークスペース管理、埋め込みコード、組織の視覚エフェクト、監査ログ等、Power BI/Fabricのガバナンスを行う。Power BIの管理は本ポータルで行うが、Power BIのサポート要求はPPACの[サポート]から行うとLearnに明記。
- **主な設定値と違い**: 設定項目なし(外部管理ポータルへのリンク)。リンク先の管理ポータルではテナント設定の有効/無効化、容量(F/P/EM/A SKU)、埋め込みコード、組織の視覚エフェクト等を管理する。
- **推奨される設定（想定）**: 該当なし(リンク項目)。
- **呼び出し手順・表示条件**: 左ペインではなく、画面上部の関連管理センターへのリンクから遷移。
- **備考**: 管理ポータルへのアクセスにはFabricライセンスとFabric管理者ロール等が必要(該当ロールがない場合は容量設定のみ表示)とLearnに記載。PPAC上のリンクの正確な表記・遷移先URLはLearn未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/fabric/admin/admin-overview>
