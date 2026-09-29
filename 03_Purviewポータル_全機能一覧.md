# Microsoft Purview ポータル 全機能一覧（183項目）

- **ポータルURL**: https://purview.microsoft.com
- **情報基準日**: 2026年8月時点の公開情報（Microsoft Learn・Message Center告知等）
- **収載数**: 183項目（うち「未確認」を含む項目 69件）
- **利用上の前提**: 00_README.md の「利用上の前提」を参照（公開情報ベースの机上調査・実機未確認）

## 目次（階層1）

- ホーム（Home） … 5項目
- ソリューション（Solutions） … 24項目
- エージェント（Agents） … 3項目
- 学習（Learn） … 1項目
- 使用状況センター（Usage center） … 1項目
- 設定（Settings） … 19項目
- 上部コマンド バー（参考）（Top command bar (reference)） … 6項目
- データ損失防止（Data Loss Prevention） … 12項目
- 情報保護（Information Protection） … 11項目
- インサイダー リスク管理（Insider Risk Management） … 9項目
- DSPM（Data Security Posture Management） … 11項目
- DSPM for AI (classic) … 7項目
- Data Security Posture Management (classic) … 1項目
- データ セキュリティ調査（Data Security Investigations） … 4項目
- 情報バリア（Information Barriers） … 4項目
- 特権アクセス管理（Privileged Access Management） … 1項目
- 監査（Audit） … 2項目
- コミュニケーション コンプライアンス（Communication Compliance） … 5項目
- コンプライアンス マネージャー（Compliance Manager） … 12項目
- データ ライフサイクル管理（Data Lifecycle Management） … 7項目
- 電子情報開示（eDiscovery） … 8項目
- レコード管理（Records Management） … 6項目
- データ マップ（Data Map） … 6項目
- 統合カタログ（Unified Catalog） … 12項目
- データ損失防止 / 情報保護（Data Loss Prevention / Information Protection） … 1項目
- 情報保護 / データ損失防止（Information Protection / Data Loss Prevention） … 2項目
- データ ライフサイクル管理 / レコード管理（Data Lifecycle Management / Records Management） … 1項目
- 上部コマンド バー（Top command bar） … 2項目

---

## ホーム（Home）

### 1. ソリューション カード

- **階層**: ホーム > ソリューション カード
- **英語表記**: Home > Solution cards
- **機能内容**: ホーム画面に表示され、アクセス権のあるPurviewソリューションへワンクリックで移動できるカード群。表示されるカードは利用者の権限とサブスクリプションにより変化し、権限のないソリューションのカードは表示されない。「すべてのソリューションを表示」でソリューション一覧ページに遷移できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。表示カードのカスタマイズは不可（公式に明記）。
- **推奨される設定（想定）**: 該当なし
- **備考**: 表示内容は権限・サブスクリプション依存。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 2. コンプライアンス体制の状態

- **階層**: ホーム > コンプライアンス体制の状態
- **英語表記**: Home > Compliance posture status
- **機能内容**: Compliance Managerの要約カード。規制アセスメントの要件達成率（%）と、上位アセスメントの完了率・対象サービスを示すPosture breakdownを表示する。「Compliance Managerで評価」等のリンクからCompliance Manager本体に遷移してアセスメントを管理できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 3. 試用版と推奨事項

- **階層**: ホーム > 試用版と推奨事項
- **英語表記**: Home > Trials and recommendations
- **機能内容**: 未導入のPurviewソリューションの試用開始や推奨事項へのリンクを表示するカード。「すべての試用版と推奨事項を表示」で無料試用可能なセキュリティ・コンプライアンス機能の一覧を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし（試用開始はライセンス・課金に関わるため、情報システム部門の確認と指示の上で行うのが良いと想定する。一般的なガバナンス観点）
- **備考**: 試用開始操作自体はテナントへの試用ライセンス追加を伴う。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 4. ナレッジ センター

- **階層**: ホーム > ナレッジ センター
- **英語表記**: Home > Knowledge Center
- **機能内容**: 記事・製品デモ・チュートリアル等の学習資料を紹介するカード。「ナレッジセンターに移動」で全学習資料の一覧ページを開き、ソリューションエリア別フィルタやキーワード検索で目的の資料を探せる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 5. 試用版と推奨事項 > すべての試用版と推奨事項を表示（試用版ハブ）

- **階層**: ホーム > 試用版と推奨事項 > すべての試用版と推奨事項を表示（試用版ハブ）
- **英語表記**: Home > Trials and recommendations > View all trials and recommendations (Trials hub)
- **機能内容**: ホームのカード末尾のリンクから遷移する試用版の一覧ページで、Purviewソリューション試用版(E5相当を最大90日)やCompliance Managerプレミアム評価試用版、Privaの試用版(Privacy Risk Management/Subject Rights Requests)をまとめて開始できる。開始後、全ソリューションが左ペインに反映されるまで最大2時間かかる。
- **主な設定値と違い**: 試用版を開始するかどうかで左ペインの表示ソリューション自体が変わる(本監査の網羅性にも影響)。E3系ライセンス保有かつE5未保有のテナントが対象で、開始には課金管理者等の特定ロールが必要。
- **推奨される設定（想定）**: 監査目的で全メニューを確認する場合、試用版有効化で表示項目が増える点を踏まえて実機確認するのが良いと想定する。試用開始の判断は情報システム部門への確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル ホーム > 「試用版と推奨事項」セクション > View all trials and recommendations。
- **備考**: 調査済みリストはホームのカードまでで、遷移先の一覧ページ(試用版ハブ)が未記載。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-easy-trials>

---

## ソリューション（Solutions）

### 6. コア > 監査

- **階層**: ソリューション > コア > 監査
- **英語表記**: Solutions > Core > Audit
- **機能内容**: 統合監査ログの検索・管理ソリューション。数十のMicrosoftサービスで実行された数千種類のユーザー/管理者操作の監査レコードを検索し、CSVエクスポートできる。Audit(Premium)では監査ログ保持ポリシーの作成やインテリジェントインサイト（MailItemsAccessed等）が利用できる。
- **主な設定値と違い**: 監査の有効/無効（対象サブスクリプションでは既定で有効）。Standardは180日保持（2023/10/17以降のログ）。PremiumはEntra ID/Exchange/SharePoint/OneDriveを既定で1年保持し、カスタム保持ポリシーでサービス/アクティビティ/ユーザー単位に最長1年（アドオンで10年）まで延長可。検索は日付範囲/ユーザー/アクティビティで条件指定。
- **推奨される設定（想定）**: 既定の有効状態を維持し、フォレンジック要件に応じてPremiumの保持ポリシーで延長するのが良いと想定する（Microsoft既定値・調査対応の観点）。
- **備考**: Premium機能はE5等のライセンスとユーザーへのライセンス割当が必要。10年保持は別途アドオンライセンス。監査ログ検索には権限割当が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/audit-solutions-overview>

### 7. コア > 設定

- **階層**: ソリューション > コア > 設定
- **英語表記**: Solutions > Core > Settings
- **機能内容**: Purview全体のアプリ体験を設定・構成するための入口。ソリューション一覧のCoreセクションから選択すると、グローバル左ペイン最下部の歯車アイコンと同じポータル設定ページに遷移する。
- **主な設定値と違い**: 設定項目なし（設定ページへのリンク。実際の設定項目はL1「設定」の各行を参照）。
- **推奨される設定（想定）**: 該当なし
- **備考**: Coreセクションの位置付けはポータル概要ドキュメントで確認済み。Core内の「設定」項目単体の詳細ページは未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 8. リスク & コンプライアンス > コミュニケーション コンプライアンス

- **階層**: ソリューション > リスク & コンプライアンス > コミュニケーション コンプライアンス
- **英語表記**: Solutions > Risk & Compliance > Communication Compliance
- **機能内容**: メール/Teams/Viva Engage/Copilot対話/サードパーティデータ等のメッセージから、規制違反（SEC/FINRA等）やハラスメント・機密情報共有などの不適切コミュニケーションを検出し、レビュー担当者が調査・修復するソリューション。修復アクションとして解決/タグ付け/ユーザー通知/エスカレーション/Teamsメッセージ削除/eDiscovery(Premium)への調査エスカレーションが可能。
- **主な設定値と違い**: ポリシーテンプレート（不適切テキスト検出/不適切画像検出/機密情報種類検出/金融規制コンプライアンス検出/利益相反検出/カスタム）、対象ユーザー・グループとチャネル、条件（分類子/SIT/キーワード）、レビュー担当者。ユーザー報告メッセージポリシーは既定で有効（Teams管理センター側設定）。アダプティブスコープの利用可。他にOCR、翻訳、Copilotによる要約等。
- **推奨される設定（想定）**: ユーザー名の仮名化既定を維持し、小規模ユーザーでのテストポリシーから段階展開するのが良いと想定する（プライバシーバイデザイン設計とMicrosoftの構成ガイダンス）。
- **備考**: グローバル管理者は既定でCommunication Compliance機能にアクセス不可（役割グループへの明示的な追加が必要）。E5等のライセンスまたは従量課金（Usage centerにStandard/Premiumメーターあり）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/communication-compliance>

### 9. リスク & コンプライアンス > コンプライアンス マネージャー

- **階層**: ソリューション > リスク & コンプライアンス > コンプライアンス マネージャー
- **英語表記**: Solutions > Risk & Compliance > Compliance Manager
- **機能内容**: マルチクラウド環境のコンプライアンス評価を自動化するソリューション。360超の規制テンプレートからアセスメントを作成し、改善アクションの割当・実装・テストを通じてリスクベースのコンプライアンススコアで体制を管理する。
- **主な設定値と違い**: アセスメントの作成・管理（対象規制・サービス）、改善アクションの担当者割当・証拠保存・状態更新、カスタム規制テンプレート作成、アラートポリシー。初期スコアは既定でMicrosoft 365データ保護ベースラインに基づき算出。
- **推奨される設定（想定）**: 自組織に適用される規制のアセスメントを追加し、キー改善アクションから優先対応するのが良いと想定する（スコアへの影響が大きい順に提示されるMicrosoftの設計）。
- **備考**: 利用可能なアセスメント（規制テンプレート）はライセンス契約に依存。Premiumアセスメントは追加購入または試用。日本語UIに対応。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager>

### 10. リスク & コンプライアンス > データ ライフサイクル管理

- **階層**: ソリューション > リスク & コンプライアンス > データ ライフサイクル管理
- **英語表記**: Solutions > Risk & Compliance > Data Lifecycle Management
- **機能内容**: 保持ポリシーと保持ラベルにより、Exchange/SharePoint/OneDrive/Teams/Viva Engageのコンテンツの保持と削除を管理するソリューション（旧称: 情報ガバナンス）。メールボックスアーカイブ、非アクティブメールボックス、PSTインポートサービスも含む。
- **主な設定値と違い**: 保持ポリシー（保持のみ/削除のみ/保持後削除、期間、全体適用または個別適用、静的/アダプティブスコープ）、保持ラベル（公開して手動適用/条件による自動適用）、アーカイブ（既定のアーカイブポリシーのカスタマイズ可）、PSTインポート（ネットワークアップロード/ドライブ配送）。
- **推奨される設定（想定）**: 全体には保持ポリシー、例外には保持ラベルという組合せ（保持後削除の構成が典型）が良いと想定する（Microsoftドキュメントの典型構成）。Exchangeレガシー機能（MRM保持タグ等）より新しいMicrosoft 365機能の利用をMicrosoftが推奨。
- **備考**: 自動適用ラベル・アダプティブスコープ等はE5系ライセンスが必要。重要記録の管理はレコード管理の利用をMicrosoftが案内。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-lifecycle-management>

### 11. リスク & コンプライアンス > 電子情報開示

- **階層**: ソリューション > リスク & コンプライアンス > 電子情報開示
- **英語表記**: Solutions > Risk & Compliance > eDiscovery
- **機能内容**: 訴訟・調査向けに電子的に保存された情報（ESI）を特定・保持・エクスポートする統合eDiscoveryソリューション。ケースを中心に検索（KeyQL）・ホールド・エクスポートを行い、Premium機能ではレビューセット・分析・OCR・会話スレッド等が使える。旧Content Searchの機能はeDiscoveryの検索体験に統合された。
- **主な設定値と違い**: ケース作成とメンバー管理（アクセス制御）、検索クエリと条件、統計/サンプル確認、コンテンツの場所のホールド、エクスポート、（Premium）レビューセット・外部データ取込・分析・タグ付け・予測コーディング・Security Copilot連携等。
- **推奨される設定（想定）**: ケース設定によるメンバー管理でアクセスを必要最小限に絞るのが良いと想定する（Content Search機能は既定でeDiscovery Manager/Administrator全員が利用できるため。最小権限の観点）。
- **備考**: Premium機能はE5または関連アドオンが必要。一部機能はプレビュー（レビューセットKQLクエリ、クエリレポート、ゲストユーザーアクセス等）。従量課金の対象機能もあり。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc>

### 12. リスク & コンプライアンス > レコード管理

- **階層**: ソリューション > リスク & コンプライアンス > レコード管理
- **英語表記**: Solutions > Risk & Compliance > Records Management
- **機能内容**: 規制・法務・業務上の重要記録を管理するソリューション。保持ラベルによるレコード/規制レコード宣言、ファイルプランによる保持計画の取込・管理、イベントベース保持、廃棄レビューと廃棄証明を提供する。
- **主な設定値と違い**: ファイルプラン、レコード宣言用保持ラベル（レコード=編集/削除ブロック、規制レコード=ラベル解除も不可）、イベントベース保持、廃棄レビュー（多段レビュー・エクスポート）。規制レコードのオプションは誤用防止のため既定で非表示でありPowerShellでの有効化が必要。テナント設定（レコードプロパティ編集許可/削除ブロック）は設定>ソリューション設定>Records Managementに配置。
- **推奨される設定（想定）**: 規制レコードは適用後に誰も（グローバル管理者でも）解除できないため、真に必要な場合のみ有効化・使用するのが良いと想定する（Microsoftが明記する注意事項）。
- **備考**: E5系ライセンスが必要（詳細はサービス記述参照）。レコードのロック/ロック解除（record versioning）はSharePoint/OneDriveのみでExchange非対応。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/records-management>

### 13. データ ガバナンス > データ マップ

- **階層**: ソリューション > データ ガバナンス > データ マップ
- **英語表記**: Solutions > Data Governance > Data Map
- **機能内容**: データ検出・ガバナンスの基盤となるメタデータマップ。オンプレミス/マルチクラウド/SaaSのデータソースを登録し、スキャンと組込み分類で技術メタデータとリネージを収集・維持する。
- **主な設定値と違い**: データソース登録、スキャン設定（スキャンルールセット/スケジュール）、コレクションによるアクセス制御、自動分類。容量はキャパシティユニット（1CU=25操作/秒+10GBストレージ）で既定1CUから弾性スケールし、時間単位で課金。既定の操作スループット上限は10CUでクォータ申請により拡張可。
- **推奨される設定（想定）**: 既定の1CU開始と自動スケールに任せ、必要なソースから小さく始めるのが良いと想定する（Microsoftの既定設計）。
- **備考**: 従量課金（CU時間単位）。全機能の利用にはエンタープライズ版が必要（無料版は機能制限あり）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-map>

### 14. データ ガバナンス > 統合カタログ

- **階層**: ソリューション > データ ガバナンス > 統合カタログ
- **英語表記**: Solutions > Data Governance > Unified Catalog
- **機能内容**: ガバナンスドメイン・データプロダクト・用語集を軸にデータ資産を整理・公開する統合データカタログ。検索/参照、セルフサービスアクセス要求、データ品質ルールとスコア、健全性管理（ヘルスコントロール/ヘルスアクション/レポート）、OKRによる事業目標との紐付けを提供する。
- **主な設定値と違い**: ガバナンスドメイン作成、データプロダクト定義、用語集用語（ポリシー付与可）、アクセスポリシー（セルフサービスアクセス）、重要データ要素、データ品質ルール、健全性コントロール、OKR。
- **推奨される設定（想定）**: ガバナンスドメインの設計から着手し、所有権を各部門に分散するフェデレーテッドガバナンスの採用が良いと想定する（Microsoftが推奨するアプローチ）。
- **備考**: 新しいUnified Catalog体験はリージョン順次展開中。エンタープライズ版へのアップグレードが必要。従量課金（Enterprise Data Management/Data Catalogue Governed AssetsメーターがUsage centerに表示）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog>

### 15. データ セキュリティ > データ損失防止

- **階層**: ソリューション > データ セキュリティ > データ損失防止
- **英語表記**: Solutions > Data Security > Data Loss Prevention
- **機能内容**: 機密情報の不適切な共有・持ち出しを検出・防止するDLPポリシーの管理画面。Exchange/SharePoint/OneDrive/Teams/エンドポイント/オンプレミス/クラウドアプリ/Fabric・Power BI/Copilot、さらにEdge for BusinessやネットワークによるインラインWebトラフィック（プレビュー）を対象にできる。
- **主な設定値と違い**: ポリシー作成（テンプレートまたはカスタム）、対象の場所、条件（SIT/秘密度ラベル/保持ラベル等）、アクション（監査のみ/ポリシーヒント表示/上書き許可付きブロック/ブロック/検疫）、管理単位によるスコープ、アラート・インシデントレポート設定。ポリシーモードはシミュレーションモードと有効化の切替（有効化後の反映は約1時間）。
- **推奨される設定（想定）**: シミュレーションモードで影響を評価・チューニングしてから有効化するのが良いと想定する（Microsoftが推奨するデプロイ手順）。
- **備考**: アラートはPurviewのDLPアラートダッシュボードでは30日間、Defenderポータルでは6か月間参照可能。機能によりライセンス要件が異なる。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp>

### 16. データ セキュリティ > 情報保護

- **階層**: ソリューション > データ セキュリティ > 情報保護
- **英語表記**: Solutions > Data Security > Information Protection
- **機能内容**: 機密情報の検出・分類・保護を行うソリューション。SIT・トレーニング可能な分類子・データ分類（コンテンツ/アクティビティエクスプローラー）で「データを知り」、秘密度ラベル・暗号化（Message Encryption/DKE/Customer Key）・スキャナー等で「データを保護」する。
- **主な設定値と違い**: 秘密度ラベル（スコープ、暗号化、視覚マーキング、会議/チャット保護）、ラベルポリシー（公開先、既定ラベル、必須ラベル付け）、自動ラベル付けポリシー、SITのカスタマイズ、トレーニング可能な分類子、情報保護スキャナー（オンプレミス）。
- **推奨される設定（想定）**: ラベル体系の設計→手動ラベル→自動ラベルの段階的展開が良いと想定する（Microsoftのデプロイガイダンスの流れ）。
- **備考**: 機能単位でライセンス要件が異なる（自動ラベル付け等はE5系）。詳細はMicrosoft Purviewサービス記述を参照とされている。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/information-protection>

### 17. データ セキュリティ > インサイダー リスク管理

- **階層**: ソリューション > データ セキュリティ > インサイダー リスク管理
- **英語表記**: Solutions > Data Security > Insider Risk Management
- **機能内容**: 退職者のデータ持ち出し・データ漏えい・セキュリティポリシー違反等の内部リスクをシグナル相関で検出・調査・対応するソリューション。ポリシーテンプレート、アラート/トリアージ、ケース管理（ユーザーアクティビティ/コンテンツエクスプローラー）、eDiscovery(Premium)へのエスカレーションを提供する。
- **主な設定値と違い**: ポリシー作成（データ盗難/データ漏えい/優先ユーザー/リスクユーザー/Risky AI usage/セキュリティ違反等のテンプレート、トリガーイベント、インジケーター、検出期間）。分析（ポリシーなしのリスク評価）。ユーザーは既定で仮名化表示。HRコネクタが必要なテンプレートあり。
- **推奨される設定（想定）**: まず分析（Analytics）を有効化してリスク領域を把握してからポリシーを設計し、仮名化の既定を維持するのが良いと想定する（Microsoftの推奨アクションとプライバシーバイデザイン設計）。
- **備考**: E5またはIRMアドオン等が必要。一部機能プレビュー（Patient data misuse、Risky browser usage等）。従量課金メーターもUsage centerに表示あり。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management>

### 18. データ セキュリティ > 情報バリア

- **階層**: ソリューション > データ セキュリティ > 情報バリア
- **英語表記**: Solutions > Data Security > Information Barriers
- **機能内容**: Microsoft Teams/SharePoint/OneDriveにおいて、セグメント間の双方向のコミュニケーション・コラボレーション（検索/チャット/通話/会議招待/ファイル共有/サイトアクセス等）を制限するコンプライアンスソリューション。金融等の規制業種での利益相反回避に用いられる。
- **主な設定値と違い**: セグメント定義（Microsoft Entra属性ベース）、IBポリシー（許可/ブロック）、モード（レガシー/シングルセグメント/マルチセグメント）。Plannerの検索制限の有効/無効も制御可。
- **推奨される設定（想定）**: 一方向のみの制限はサポートされないため、セグメント設計を先に確定し影響を確認の上で適用するのが良いと想定する（仕様上の制約に基づく）。
- **備考**: Exchangeメールの制限は非対応（メールフロールールで代替）。レガシーモードでは既存アドレス帳ポリシー(ABP)の事前削除が必要。E5等のライセンスが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/information-barriers>

### 19. データ セキュリティ > 特権アクセス管理

- **階層**: ソリューション > データ セキュリティ > 特権アクセス管理
- **英語表記**: Solutions > Data Security > Privileged Access Management
- **機能内容**: Microsoft 365の特権管理タスク（現在は主にExchange関連タスク）に対し、ジャストインタイムかつ時間制限付きの承認ワークフローを課すソリューション。常設特権ゼロ（zero standing privileges）の運用を実現する。
- **主な設定値と違い**: 特権アクセスポリシーの定義（タスク単位のスコープ、承認タイプ、承認者グループ）、アクセス要求と承認/拒否の処理。ポリシー数の上限は組織あたり30。ポリシー構成はMicrosoft 365管理センターまたはExchange Management PowerShellから行うとの記載。
- **推奨される設定（想定）**: Microsoft Entra PIM（ロールレベル）と併用してタスクレベルの防御層を追加するのが良いと想定する（Microsoftの多層防御ガイダンス）。
- **備考**: 管理にはGlobal Adminロールが必要。既定の有効/無効状態は概要ドキュメントでは明示されておらず未確認（組織での有効化手順が別途存在）。PurviewポータルUI上の画面詳細も未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/privileged-access-management>

### 20. データ セキュリティ > DSPM

- **階層**: ソリューション > データ セキュリティ > DSPM
- **英語表記**: Solutions > Data Security > Data Security Posture Management (DSPM)
- **機能内容**: データ中心のセキュリティ態勢管理の現行版。Microsoft 365/Azure/Fabric/サードパーティSaaS（Google Cloud、Snowflake、Databricks等）の機微データの所在・アクセス・利用・保護状況を継続スキャンし、Posture/Objectives（データセキュリティ目標）/AI observability/Asset explorer/レポートで可視化と是正を行う。
- **主な設定値と違い**: 初回セットアップタスク（分析等の有効化）、データセキュリティ目標ごとの推奨アクションとワンクリックポリシー（ラベル付け、DLP、IRM等）、データリスク評価（既定で利用上位100のSharePointサイトを週次評価。カスタム評価可）、proactive AI insights（DSI連携の自動調査、有効中は継続課金）、Sentinelデータレイク連携（プレビュー）。
- **推奨される設定（想定）**: 初回セットアップ完了後、Objectivesに提示されるリスク順の推奨アクションから対応するのが良いと想定する（Microsoftの利用手順）。
- **備考**: Entra Compliance Administrator等の権限が必要。一部機能（パートナー連携等）はプレビュー。classic版（DSPM classic/DSPM for AI classic）とは別画面。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 21. データ セキュリティ > DSPM for AI (classic)

- **階層**: ソリューション > データ セキュリティ > DSPM for AI (classic)
- **英語表記**: Solutions > Data Security > DSPM for AI (classic)
- **機能内容**: Copilot・エージェント・サードパーティ生成AIアプリの利用を可視化し、データを保護するための旧版の集中管理画面。AIアクティビティのレポート/アクティビティエクスプローラー、ワンクリックポリシー、データリスク評価（過剰共有の検出・修復）、コンプライアンス統制の適用を提供する。
- **主な設定値と違い**: ワンクリックの既定ポリシー（サードパーティAIサイトへの機密情報送信の検出等）、推奨事項（既定の秘密度ラベル一式の作成、ラベルによるCopilot処理の制限、Risky AI usage検出、ChatGPT Enterprise連携、ネットワーク経由のAIへの機密情報検出等）、データリスク評価（既定は利用上位100のSharePointサイトを週次。カスタム評価・アイテムレベルスキャンあり）。
- **推奨される設定（想定）**: Microsoftがclassic版への機能追加停止を明記しているため、新しいDSPMへの移行が良いと想定する（公式の案内）。
- **備考**: classic版（新機能は追加されない）。前提条件として監査の有効化、Purviewブラウザ拡張機能、デバイスのオンボードが必要。ポリシー作成は管理単位の制限がない管理者のみ可。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

### 22. データ セキュリティ > Data Security Posture Management (classic)

- **階層**: ソリューション > データ セキュリティ > Data Security Posture Management (classic)
- **英語表記**: Solutions > Data Security > Data Security Posture Management (classic)
- **機能内容**: 旧版DSPM。IRM分析・DLP分析・DSPM分析のオプトインにより組織内の未保護の機微データを検出し、推奨事項からDLP/IRM/Adaptive Protectionポリシーをワークフロー内で作成できる。トレンド分析レポートとSecurity Copilot（プロンプトブック）連携を含む。
- **主な設定値と違い**: 分析処理へのオプトイン（IRM analytics/DLP analytics/DSPMの分析スキャン）、推奨事項からのポリシー作成、レポートによる態勢トラッキング。
- **推奨される設定（想定）**: Microsoftがclassic版への機能追加停止を明記しているため、新しいDSPMへの移行が良いと想定する（公式の案内）。
- **備考**: classic版（新機能は追加されない）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management>

### 23. データ セキュリティ > データ セキュリティ調査

- **階層**: ソリューション > データ セキュリティ > データ セキュリティ調査
- **英語表記**: Solutions > Data Security > Data Security Investigations
- **機能内容**: 生成AIを用いてデータ侵害・リスクの高い内部関係者・データ漏えいの影響データを分析する調査ソリューション。ベクトル検索、AIによる分類（Standard/Advanced）、検査（資格情報漏えい・個人データ露出・脅威アクター痕跡の発見）、関係者とのコラボレーション、パージ等の軽減アクションを提供する。
- **主な設定値と違い**: 調査の作成（Defender XDR/IRM/DSPMからのエスカレーションまたは手動、スコープとデータソース）、AI分析オプション（Standard/Advanced）、監査検索による収集、エンドポイントDLP証拠収集連携（プレビュー）、軽減アクション（ソフトパージ/ハードパージ）、DSPMのproactive AI insights有効化。
- **推奨される設定（想定）**: 従量課金のため、追加のコンピューティングを確定する前に予備インサイトで分析要否を判断し、調査スコープを絞るのが良いと想定する（課金モデルに基づく）。
- **備考**: 専用のユーザーライセンスは不要で、従量課金+キャパシティ課金（ストレージ/AI分析）。proactive AI insights有効中は24時間ごとの自動更新により継続課金。一部機能プレビュー。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-investigations>

### 24. 関連ポータル > Microsoft Defender

- **階層**: ソリューション > 関連ポータル > Microsoft Defender
- **英語表記**: Solutions > Related portals > Microsoft Defender
- **機能内容**: Microsoft Defenderポータルへの外部リンク。脅威検出・調査・対応（XDR）を管理するポータルで、DLP/IRMアラートの調査にも利用される。
- **主な設定値と違い**: 設定項目なし（リンクのみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 25. 関連ポータル > Microsoft Entra

- **階層**: ソリューション > 関連ポータル > Microsoft Entra
- **英語表記**: Solutions > Related portals > Microsoft Entra
- **機能内容**: Microsoft Entra管理センターへの外部リンク。ID・アクセス管理（管理単位や役割の作成元）を扱う。
- **主な設定値と違い**: 設定項目なし（リンクのみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 26. 関連ポータル > Microsoft Fabric

- **階層**: ソリューション > 関連ポータル > Microsoft Fabric
- **英語表記**: Solutions > Related portals > Microsoft Fabric
- **機能内容**: Microsoft Fabricポータルへの外部リンク。データ分析基盤（Fabric）の管理・利用画面に遷移する。
- **主な設定値と違い**: 設定項目なし（リンクのみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 27. 関連ポータル > Microsoft Priva

- **階層**: ソリューション > 関連ポータル > Microsoft Priva
- **英語表記**: Solutions > Related portals > Microsoft Priva
- **機能内容**: Microsoft Privaポータルへの外部リンク。プライバシーリスク管理（旧Purviewポータル内のPrivacy Risk Management機能はPrivaポータルに移行）を扱う。
- **主な設定値と違い**: 設定項目なし（リンクのみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 28. 関連ポータル > Microsoft サービスの信頼

- **階層**: ソリューション > 関連ポータル > Microsoft サービスの信頼
- **英語表記**: Solutions > Related portals > Microsoft Service Trust
- **機能内容**: Microsoft Service Trust Portalへの外部リンク。Microsoftクラウドの監査レポート・コンプライアンス資料を参照できる。
- **主な設定値と違い**: 設定項目なし（リンクのみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 29. リソース > ナレッジ センター

- **階層**: ソリューション > リソース > ナレッジ センター
- **英語表記**: Solutions > Resources > Knowledge Center
- **機能内容**: ソリューション一覧のResourcesセクションから開く学習資料ページ。ドキュメント・ブログ・動画・チュートリアルをソリューションエリア別フィルタやキーワード検索で参照できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

---

## エージェント（Agents）

### 30. Data Loss Prevention Triage Agent

- **階層**: エージェント > Data Loss Prevention Triage Agent
- **英語表記**: Agents > Data Security Triage Agent (DLP)
- **機能内容**: DLPアラートを自動トリアージするSecurity Copilotエージェント。コンテンツと意図をリスク許容度に基づき分析し、アラートを「すべて/要対応/低緊急/未分類」に分類、優先度付けの根拠説明を提示する。DefenderポータルからもデプロイできるがPurviewポータルでのみ管理・編集・無効化できる。
- **主な設定値と違い**: 実行方法（スケジュールによる自動実行/1アラートずつ手動実行）、アラート対象期間（新規のみ/過去24時間〜30日。期間は有効化時点に固定でローリングしない）、カスタム指示（自然言語をコンテンツ分類ロジックに変換。コンテンツ条件のみ対応）、エージェントID（EntraエージェントIDの作成=推奨/自分のIDを使用）、対象ポリシーの選択。
- **推奨される設定（想定）**: エージェントIDは専用のMicrosoft EntraエージェントIDを作成して使用するのが良いと想定する（Microsoftが推奨と明記）。
- **備考**: SCU（Security Compute Units）のプロビジョニングとDLPライセンスが必要。アクティブモードのポリシーのアラートのみ対象（シミュレーションモードは対象外）。対象はExchange/Teams/OneDrive/SharePoint/デバイス（デバイスは証拠収集の有効化が必要）。2MB超のファイルは分析対象外。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/copilot-in-purview-agents-overview>

### 31. Insider Risk Management Triage Agent

- **階層**: エージェント > Insider Risk Management Triage Agent
- **英語表記**: Agents > Data Security Triage Agent (IRM)
- **機能内容**: Insider Risk Managementのアラートを自動トリアージするSecurity Copilotエージェント。アクティビティリスク（持ち出しリスクの高い行動・過去アラートのインサイト）とユーザーリスク（優先ユーザーグループ・アクティブケース数等）に基づき優先度付けする。
- **主な設定値と違い**: 実行方法（自動/手動）、アラート対象期間（新規のみ/過去24時間〜30日）、エージェントID（EntraエージェントID=推奨/自分のID）。カスタム指示はDLP版のみでIRM版は非対応。
- **推奨される設定（想定）**: エージェントIDは専用のMicrosoft EntraエージェントIDの使用が良いと想定する（Microsoftが推奨と明記）。
- **備考**: SCUのプロビジョニングが必要。プレビュー段階ではSharePointのファイルコンテンツのみ分析対象で、メール/デバイスアクティビティのみのアラートは分析されない。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/copilot-in-purview-agents-overview>

### 32. Data Security Posture Agent

- **階層**: エージェント > Data Security Posture Agent
- **英語表記**: Agents > Data Security Posture Agent
- **機能内容**: 自然言語検索でMicrosoft 365全体（ドキュメント/メール/メッセージ/Copilot対話）の機微データを探索するポスチャーエージェント（プレビュー）。LLMによる要約とリスク分析を返す。Data Security Investigationsでは資格情報スキャンの自動化とKanban形式タスクボードでの修復管理に拡張される。
- **主な設定値と違い**: エージェントID（EntraエージェントID=推奨/自分のID）。トリガー（実行方法/期間/カスタム指示）の設定はトリアージエージェントのみでポスチャーエージェントには適用されない。
- **推奨される設定（想定）**: プレビュー段階のため、評価用途から段階的に利用するのが良いと想定する（状況依存）。
- **備考**: プレビュー。SCUのプロビジョニングが必要。DSPMおよびDSIから利用。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/copilot-in-purview-agents-overview>

---

## 学習（Learn）

### 33. 学習

- **階層**: 学習
- **英語表記**: Learn
- **機能内容**: グローバル左ペインからナレッジセンター（記事・製品デモ・チュートリアル等の学習資料）へアクセスする入口。ソリューションエリア別の定義済みフィルタとキーワード検索で資料を探せる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし
- **備考**: 右上のヘルプアイコンからもナレッジセンターに到達できる。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

---

## 使用状況センター（Usage center）

### 34. 使用状況センター

- **階層**: 使用状況センター
- **英語表記**: Usage center
- **機能内容**: 従量課金（pay-as-you-go）とユーザー単位（Premium）ライセンスの使用状況を管理するページ。従量課金ページでは機能別/ワークロード別の使用ユニット合計を確認でき、Premiumページではポリシー対象ユーザーとライセンス割当の突合によりライセンス不足・未活用を特定できる。
- **主な設定値と違い**: 従量課金機能の一時停止/アクティブの切替（機能により可否が異なる: Communication Compliance Standard/Premium・監査・On-Demand Classification・情報保護・データライフサイクル管理・eDiscoveryは一時停止可、Insider Risk Management・Enterprise Data Management・Data Security Investigations等は不可）。他は表示のみ。
- **推奨される設定（想定）**: 定期的に確認してライセンスの過不足（ポリシー対象だが未ライセンスのユーザー等）を把握するのが良いと想定する（本機能の設計目的）。
- **備考**: Usage center機能はプレビュー。アクセスにはGlobal Reader/Security Reader/Global Adminのいずれかが必要（Microsoftは最小権限ロールの利用を推奨）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-billing-usage>

---

## 設定（Settings）

### 35. ポータル全体設定 > テーマ

- **階層**: 設定 > ポータル全体設定 > テーマ
- **英語表記**: Settings > Portal-wide settings > Themes
- **機能内容**: ポータルの表示テーマを切り替えるポータル全体設定。設定ペインのThemesセクションから変更する。
- **主な設定値と違い**: テーマの選択。選択肢の詳細・既定値は公式ドキュメントに個別記載がなく未確認。
- **推奨される設定（想定）**: 該当なし（表示設定のため）
- **備考**: ポータル概要ドキュメントで設定項目の存在のみ確認。詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 36. ポータル全体設定 > 言語とタイム ゾーン

- **階層**: 設定 > ポータル全体設定 > 言語とタイム ゾーン
- **英語表記**: Settings > Portal-wide settings > Language and time zone
- **機能内容**: ポータルの表示言語とタイムゾーンを設定するポータル全体設定。
- **主な設定値と違い**: 表示言語の選択、タイムゾーンの選択。既定値は未確認。
- **推奨される設定（想定）**: 利用者の地域・言語に合わせて設定するのが良いと想定する（一般的な運用観点）。
- **備考**: ポータル概要ドキュメントで設定項目の存在のみ確認。詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 37. ポータル全体設定 > パスワード

- **階層**: 設定 > ポータル全体設定 > パスワード
- **英語表記**: Settings > Portal-wide settings > Password
- **機能内容**: サインインアカウントのパスワード変更に関するポータル全体設定の入口。
- **主な設定値と違い**: パスワード変更操作。詳細は未確認（実体はアカウント管理側の機能と考えられるが断定しない）。
- **推奨される設定（想定）**: 該当なし
- **備考**: ポータル概要ドキュメントで設定項目の存在のみ確認。詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 38. ポータル全体設定 > 連絡先の設定

- **階層**: 設定 > ポータル全体設定 > 連絡先の設定
- **英語表記**: Settings > Portal-wide settings > Contact preferences
- **機能内容**: Microsoftからの連絡・お知らせ等の受信設定を行うポータル全体設定。
- **主な設定値と違い**: 連絡の受信設定。詳細は未確認。
- **推奨される設定（想定）**: 該当なし
- **備考**: ポータル概要ドキュメントで設定項目の存在のみ確認。詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 39. ロールとスコープ > 役割グループ

- **階層**: 設定 > ロールとスコープ > 役割グループ
- **英語表記**: Settings > Roles and scopes > Role groups
- **機能内容**: Purviewのロールベースアクセス制御（RBAC）を管理する画面。組込み/カスタム役割グループへのユーザー・セキュリティグループの追加/削除、カスタム役割グループの作成（ロール選択）、割当への有効期限設定、管理単位の割当ができる。Microsoft Entraロールのセクションも参照できる（メンバー管理はEntra側）。
- **主な設定値と違い**: 役割グループのメンバー追加/削除、カスタム役割グループの作成/更新/削除、割当の有効期限（1日〜2年。期限到達で自動失効）、管理単位の割当。注意点として、Entraロールとスコープ付きPurview割当が併存する場合はEntraロールが優先されスコープ制限が効かない。
- **推奨される設定（想定）**: 最小権限のロール利用とグローバル管理者数の最小化が良いと想定する（Microsoftが明記する推奨）。恒久不要な割当には有効期限の設定が良いと想定する（最小権限の実装手段として提供）。
- **備考**: 役割グループの表示・管理にはRole Managementロール（既定でOrganization Managementのみに付与）またはグローバル管理者が必要。eDiscovery Administrator/eDiscovery Managerは有効期限付き割当に非対応。PIM for Groupsによるジャストインタイム割当をサポート（反映まで最大2時間）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-permissions>

### 40. ロールとスコープ > アダプティブ スコープ

- **階層**: 設定 > ロールとスコープ > アダプティブ スコープ
- **英語表記**: Settings > Roles and scopes > Adaptive scopes
- **機能内容**: 保持ポリシー（データライフサイクル管理/レコード管理）とコミュニケーションコンプライアンスポリシーで使用する動的スコープの管理画面。指定した属性/プロパティに対するクエリが日次で実行され、対象のユーザー/サイト/グループのメンバーシップを自動更新する。
- **主な設定値と違い**: スコープ種類（ユーザー=Entra属性/SharePointサイト=サイトプロパティ/Microsoft 365グループ）、簡易クエリビルダー（等しい/等しくない/で始まる/で始まらない）または詳細クエリビルダー（ユーザー・グループはOPATH、サイトはKeyQL）、管理単位の割当（既定はFull directory）。メンバー詳細の確認とCSVエクスポート可。クエリ反映まで最大5日。
- **推奨される設定（想定）**: 組織変更への耐性やポリシー数削減の利点から、グループの手動維持よりアダプティブスコープの利用が良いと想定する（Microsoftが利点として明記）。ただしライセンス要件（E5系）を要確認。
- **備考**: Scope Managerロールを含む役割グループ（Compliance Administrator/Organization Management/Records Management等）で作成可。クエリは保存時に即時検証されないため、PowerShell/SharePoint検索での事前検証が案内されている。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-adaptive-scopes>

### 41. ロールとスコープ > 管理単位

- **階層**: 設定 > ロールとスコープ > 管理単位
- **英語表記**: Settings > Roles and scopes > Administrative units
- **機能内容**: Microsoft Entra IDで作成した管理単位のPurview側での利用を管理する画面。役割グループメンバーに管理単位を割り当てることで、担当地域・部門のユーザーのみを管理できる「制限付き管理者」を実現する。SharePointサイトをクエリで管理単位に関連付けることも可能。
- **主な設定値と違い**: 役割グループ割当時の管理単位選択（Assign admin units）、SharePointサイト関連付けクエリの編集（Site URL/サイト名/RefinableString00-99。反映まで最大5日）、メンバー詳細の確認とCSVエクスポート。管理単位自体の作成・削除・メンバー管理はEntra ID側で行う。
- **推奨される設定（想定）**: 地理・部門単位で権限分離が必要な大規模組織では、最小権限のベストプラクティスとして管理単位の活用が良いと想定する（Microsoftのガイダンス）。
- **備考**: Entra ID P1/P2とE5系Purviewライセンスが必要。割当にはRole Managementロール、サイトクエリ編集にはAdmin Unit Extension Managerロールが必要。管理単位を割り当てられた制限付き管理者は既存ポリシーや過去データ（アラート/アクティビティエクスプローラー等）を閲覧できなくなる点に注意。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-admin-units>

### 42. データ コネクタ

- **階層**: 設定 > データ コネクタ
- **英語表記**: Settings > Data connectors
- **機能内容**: サードパーティデータの取込・アーカイブ用コネクタの管理画面。ネイティブコネクタ（HR/汎用EHR医療/物理バッジ/サードパーティインサイダーリスク検出/ChatGPT Enterprise/Anthropic Claude/Bloomberg等）と、パートナー経由コネクタ（TeleMessage/17a-4/CellTrust: WhatsApp・Slack・Zoom等）を構成し、取込データにeDiscovery/保持/レコード管理/コミュニケーションコンプライアンス/IRM等のPurviewソリューションを適用できる。
- **主な設定値と違い**: コネクタの作成・構成（接続先の認証、取込対象とユーザーマッピング、スケジュール等はコネクタ種別ごとに異なる）。パートナーコネクタはパートナーアプリのサービスプリンシパルのプロビジョニングが必須（az ad sp create）。
- **推奨される設定（想定）**: 利用目的（IRMのHR/バッジデータ、CC/eDiscovery向けメッセージアーカイブ等）に対応するコネクタのみを構成するのが良いと想定する（データ最小化の観点）。
- **備考**: 取込データはHR/バッジ等を除きユーザーメールボックスに格納される。Veritas系コネクタは2024/6/30に全廃止済み。GCC環境での利用可否はコネクタごとに異なる。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/archive-third-party-data>

### 43. ソリューション設定 > Data Loss Prevention

- **階層**: 設定 > ソリューション設定 > Data Loss Prevention
- **英語表記**: Settings > Solution settings > Data Loss Prevention
- **機能内容**: DLPの共通設定画面。特にエンドポイントDLP設定として、オンボード済みデバイス上でのDLP動作を全ポリシー共通で制御する項目群を提供する。
- **主な設定値と違い**: 高度な分類スキャンと保護（クラウド送信によるSIT/分類子の高度な評価、帯域上限設定）、ファイルパス除外（Windows/macOS。既定除外パスあり）、デバイスのファイルアクティビティの証拠収集、ネットワーク共有カバレッジと除外、制限付きアプリ/アプリグループ（アクティビティごとにAudit only/Block/Block with overrideを選択）、非許可Bluetoothアプリ、非許可ブラウザー、サービスドメイン（既定モードをブロック/許可から選択しドメインリストで例外指定）、機微サービスドメイングループ、ポリシーヒントの業務上の正当性（既定は組込み選択肢+自由記述）、プリンター/リムーバブルUSB/ネットワーク共有/ファイル拡張子グループ、VPN設定、ファイルアクティビティの常時監査 等。
- **推奨される設定（想定）**: サービスドメインの既定モード（ブロック/許可）は組織方針に依存するため方針決定の上で設定し、制限アクションはまずAudit onlyで影響を把握してから強化するのが良いと想定する（DLP全般のシミュレーション優先というMicrosoftの推奨に整合。状況依存）。
- **呼び出し手順・表示条件**: 設定 > ソリューション設定 > Data Loss Prevention
- **備考**: エンドポイントDLPの利用にはデバイスのオンボードが必要。サービスドメイン設定はEdgeまたは拡張機能導入済みChrome/Firefoxにのみ適用。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dlp-configure-endpoint-settings>

### 44. ソリューション設定 > Insider Risk Management

- **階層**: 設定 > ソリューション設定 > Insider Risk Management
- **英語表記**: Settings > Solution settings > Insider Risk Management
- **機能内容**: IRMの全ポリシーに適用されるグローバル設定。プライバシー、ポリシーインジケーター、分析、検出グループ、インテリジェント検出など、テンプレートに依らない共通動作を制御する。
- **主な設定値と違い**: プライバシー（ユーザー名の匿名化表示。既定で仮名化）、ポリシーインジケーター（グローバルインジケーターは既定ですべて無効で、ポリシー作成には1つ以上の選択が必須）、分析（ポリシーなしのリスク評価）、検出グループ（組込みインジケーターのバリアント作成で誤検知低減）、インテリジェント検出（異常ダウンロードのスコアブースト、アラート量制御、Defender for Endpointアラート取込、非許可ドメイン指定）、グローバル除外、管理者通知、アラートのエクスポート（Office 365 Management Activity API）、データ共有（Defender/DLPへのリスクレベル共有）、優先ユーザーグループ、優先物理資産（プレビュー）、Power Automateフロー（プレビュー）、Teams連携（プレビュー）、ポリシー期間、インラインアラートカスタマイズ。Adaptive Protectionとフォレンジック証拠の設定も同画面系統に含まれる。
- **推奨される設定（想定）**: 仮名化の既定を維持し、分析を有効化してリスクを把握してからポリシーインジケーターを選定するのが良いと想定する（privacy by design設計とMicrosoftの推奨手順）。
- **呼び出し手順・表示条件**: 設定 > ソリューション設定 > Insider Risk Management（IRMの各ページ上部の「設定」からも到達可能）
- **備考**: 一部機能はプレビュー。フォレンジック証拠はSCU/アドオン等の追加要件がある（本調査ではフォレンジック証拠の課金詳細は未確認）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-settings>

### 45. ソリューション設定 > Communication Compliance

- **階層**: 設定 > ソリューション設定 > Communication Compliance
- **英語表記**: Settings > Solution settings > Communication Compliance
- **機能内容**: コミュニケーションコンプライアンスの共通設定。プライバシー（ユーザー名の匿名化）と通知テンプレートを管理する。
- **主な設定値と違い**: プライバシータブ: 「ユーザー名の匿名化バージョンを表示」のオン/オフ（既定で仮名化。オフにすると現在・過去のすべてのポリシー一致でユーザー名を表示）。通知テンプレートタブ: ユーザーへの警告通知用メールテンプレートの作成・管理。
- **推奨される設定（想定）**: レビュー担当者への不要な個人特定を避けるため、匿名化の既定維持が良いと想定する（privacy by design設計）。
- **呼び出し手順・表示条件**: ページ右上の「設定」 > Communication Compliance
- **備考**: 設定変更の詳細手順はGet started with Communication Compliance（communication-compliance-configure）に記載。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/communication-compliance-configure>

### 46. ソリューション設定 > Records Management

- **階層**: 設定 > ソリューション設定 > Records Management
- **英語表記**: Settings > Solution settings > Records Management
- **機能内容**: レコード管理のテナント全体設定（Retention labels）。ロック済みレコードのプロパティ編集可否と、ラベル付きアイテムの削除可否を制御する。
- **主な設定値と違い**: 「Allow editing of record properties」: ロック済みレコードのプロパティ編集は既定で許可されており、この設定でブロック可能。「Deletion of items」: SharePoint/OneDriveにおける保持ラベル付きアイテムの削除をテナント設定としてブロック可能。
- **推奨される設定（想定）**: 規制要件が厳格な場合はプロパティ編集や削除のブロックを検討するのが良いと想定する（要件依存のため状況依存。実施対応者は情報システム部門への確認と指示の上で行う想定）。
- **呼び出し手順・表示条件**: 設定 > ソリューション設定 > Records Management > Retention labels
- **参考URL**: <https://learn.microsoft.com/en-us/purview/records-management>

### 47. ソリューション設定 > Compliance Manager

- **階層**: 設定 > ソリューション設定 > Compliance Manager
- **英語表記**: Settings > Solution settings > Compliance Manager
- **機能内容**: Compliance Managerの管理設定。改善アクションの自動テストのソース制御、ユーザー履歴の管理、アセスメントへのユーザーアクセス管理、非Microsoftサービス用コネクタの有効化を行う。
- **主な設定値と違い**: Testing source（自動テスト: 初回利用時は全アクションで既定オン。全アクションでオフ/アクション単位のオンも選択可。自組織のテストデータを追加したアクションは自動テストがオフになる）、Manage user history（ユーザー別レポートのエクスポート/改善アクションの再割当/履歴の完全削除）、User access（アセスメント/規制単位のReader・Assessor・Contributorロール付与・削除）、Connectors（非Microsoftサービスのコネクタ有効化・管理）。
- **推奨される設定（想定）**: 自動テストは既定のオンを維持するのが良いと想定する（既定値であり、スコア反映の効率化に資するため）。
- **呼び出し手順・表示条件**: 設定 > ソリューション設定 > Compliance Manager（Compliance Manager画面右上の「Compliance Manager settings」からも到達）
- **備考**: 設定へのアクセスはCompliance Manager Administratorロールまたはグローバル管理者（Microsoftは最小権限ロールを推奨）。ユーザー履歴の削除は取り消し不能。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-setup>

### 48. ソリューション設定 > eDiscovery

- **階層**: 設定 > ソリューション設定 > eDiscovery
- **英語表記**: Settings > Solution settings > eDiscovery
- **機能内容**: eDiscoveryの全体設定。現在ドキュメントで確認できる主要項目はゲストユーザーアクセス（プレビュー）で、組織外のレビュー担当者をeDiscoveryケースに招待できるようにする。
- **主な設定値と違い**: Guest users: ゲストアクセスのオン/オフ（有効化しない限りゲスト招待は不可）。前提としてMicrosoft Entra IDのB2B外部コラボレーション設定が招待を許可している必要があり、構成によっては承認者にGuest Inviterロールが必要。
- **推奨される設定（想定）**: 外部レビュー担当者との協業が必要な場合のみ有効化するのが良いと想定する（最小権限・外部共有最小化の観点）。
- **呼び出し手順・表示条件**: 設定 > eDiscovery > Guest users
- **備考**: プレビュー機能。ゲストにはReviewerロールグループの権限のみ付与される。ゲストアクセス以外のeDiscovery全体設定の有無は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc-settings-guest-users>

### 49. アカウント

- **階層**: 設定 > アカウント
- **英語表記**: Settings > Account
- **機能内容**: データガバナンス系のアカウント/テナント設定。Purviewアカウントの種類（無料版/エンタープライズ版）の確認等に用いる。
- **主な設定値と違い**: アカウントの種類（Free/Enterprise）の確認。エンタープライズ版へのアップグレードに関する情報参照。その他の詳細設定項目は公式ドキュメントで個別に確認できず未確認。
- **推奨される設定（想定）**: 該当なし（データガバナンス機能を本格利用する場合はエンタープライズ版が前提となるため、利用計画に応じ判断が必要と想定する。状況依存）
- **呼び出し手順・表示条件**: 設定 > アカウント
- **備考**: 画面内の全設定項目は未確認（アカウント種類の確認手順のみFAQで確認）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-governance-purview-portal-faq>

### 50. デバイスのオンボード > デバイス / オンボード / オフボード

- **階層**: 設定 > デバイスのオンボード > デバイス / オンボード / オフボード
- **英語表記**: Settings > Device onboarding > Devices / Onboarding / Offboarding
- **機能内容**: Endpoint DLPとインサイダーリスク管理のフォレンジック証拠の前提となる、Windows/macOSデバイスをMicrosoft 365(Purview)にオンボードする管理ページ。Defender for Endpoint(MDE)とオンボード状態を共有し、MDE済みデバイスは自動で一覧に表示される。オンボード用パッケージ(Intune/GPO/ローカルスクリプト等)のダウンロードとオフボードもここで行う。
- **主な設定値と違い**: 「デバイスのオンボード」を有効化するかどうかのトグルが起点で、無効のままではEndpoint DLPポリシーがデバイスに適用されない。有効化のみ実施した場合はデバイス一覧と監視が始まり、ポリシー適用はDLP側の場所設定(デバイス)に依存する。展開方法(Intune/構成マネージャー/GPO/スクリプト)ごとに配布・更新の運用負荷が異なる。
- **推奨される設定（想定）**: Endpoint DLPやフォレンジック証拠を検討する場合のみ有効化するのが良いと想定する。MDE導入済み環境ではオンボード作業が不要となるため、先にMDE側の状態を棚卸しするのが良いと想定する。実施対応者は情報システム部門への確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル右上の歯車(設定) > 「デバイスのオンボード」を展開 > デバイス/オンボード/オフボード。左ペインの既定表示には出ないため設定画面経由でのみ到達。
- **備考**: 調査済みリストの「設定」配下に存在しない項目。日本語表記は「デバイスのオンボード」系だが実機の表記ゆれ(オンボーディング等)は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/device-onboarding-overview>

### 51. デバイスのオンボード > デバイス正常性レポート ダッシュボード

- **階層**: 設定 > デバイスのオンボード > デバイス正常性レポート ダッシュボード
- **英語表記**: Settings > Device onboarding > Device health reports dashboard
- **機能内容**: 2026年6月に追加された、Endpoint DLP向けデバイスの正常性を監視するダッシュボード。オンボード状態、ポリシー更新の準備状況(ポリシー同期)、機能の準備状況、最近のデバイスアクティビティを一覧で確認できる。2026年6月からはDefenderポータルのAdvanced Hunting(DeviceInfoテーブルのDlpInfo列)でも同等属性を大規模照会できる。
- **主な設定値と違い**: ダッシュボード自体に有効/無効の設定はなく、デバイス監視(Enable device monitoring)が有効であることが表示の前提。表示対象はオンボード済みデバイスに限られる。
- **推奨される設定（想定）**: Endpoint DLP展開後のポリシー同期不良の切り分けに定期確認するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > 設定 > デバイスのオンボード配下(デバイス一覧からの正常性ビュー)。左ペイン外のため設定経由でのみ到達。
- **備考**: 2026年6月新機能。日本語表記未確認。ダッシュボードの正確なタブ名は実機確認が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/device-onboarding-health-reports-dashboard>

### 52. ソリューション設定 > 情報保護

- **階層**: 設定 > ソリューション設定 > 情報保護
- **英語表記**: Settings > Solution settings > Information Protection
- **機能内容**: 調査済みリストのソリューション設定にはDLP/IRM/CC/RM/CM/eDiscoveryの6件のみ記載だが、情報保護(Information Protection)のソリューション設定も存在する。情報保護スキャナーの構成のほか、情報保護に関する共通設定を保持する。
- **主な設定値と違い**: 配下の設定項目(スキャナーのクラスター/コンテンツ スキャン ジョブ等)ごとに影響範囲が異なる。設定なしでもラベル機能自体は動作し、オンプレミス走査等の拡張機能を使う場合のみ構成が必要となる。
- **推奨される設定（想定）**: オンプレミスのファイルサーバー/SharePoint Serverに機微データがある場合に構成を検討するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル右上の歯車(設定) > ソリューション設定 > Information Protection。
- **備考**: 調査済みリストのソリューション設定6件から漏れている7件目。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/deploy-scanner-configure-install>

### 53. 情報保護 > 情報保護スキャナー（クラスター / コンテンツ スキャン ジョブ）

- **階層**: 設定 > 情報保護 > 情報保護スキャナー（クラスター / コンテンツ スキャン ジョブ）
- **英語表記**: Settings > Information Protection > Information protection scanner (Clusters / Content scan jobs)
- **機能内容**: オンプレミスのファイル共有やSharePoint Serverを走査し、機密情報の検出・ラベル付け・保護を行うスキャナーの管理画面。「クラスター」タブでスキャナーインスタンス(複数ノード構成可)を定義し、「コンテンツ スキャン ジョブ」タブで対象リポジトリとスケジュール等のポリシーを構成する。2026年5月時点でクラスター単位の機能制御(PowerShell)とカスタムレポート(スキャンDBへの列追加)がプレビュー。
- **主な設定値と違い**: スキャンジョブの実行モード(検出のみ/ラベル適用)により影響が大きく異なる。検出のみでは変更が発生せず、適用モードではファイルへのラベル・保護の書き込みが発生する。カスタムレポートを有効化するとスキャナーDBに追加テーブルが作成される。
- **推奨される設定（想定）**: まず検出のみモードで影響を把握してから適用モードに切り替えるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > 設定 > Information Protection > Information protection scanner。ポータル左ペインの「情報保護」ソリューション側には表示されず、設定画面経由でのみ到達。
- **備考**: 旧AIPスキャナーの後継。日本語表記未確認(旧ポータルでは「情報保護スキャナー」)。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/deploy-scanner>

---

## 上部コマンド バー（参考）（Top command bar (reference)）

### 54. グローバル検索

- **階層**: 上部コマンド バー（参考） > グローバル検索
- **英語表記**: Top command bar (reference) > Global search
- **機能内容**: ポータル上部の検索バーからPurview全体を横断検索する機能。結果は「ナビゲーション」（ソリューション・機能への導線）、「ユーザー」（組織内ユーザー。メール・ロールグループ・割当管理単位を表示）、「リソース」（関連資料）の3区分で表示される。統合検索結果ページでは区分別の絞り込みと「さらに表示」による全件表示が可能で、直近5件の検索語がクイックリンクとして保持される。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし（検索機能のため）。
- **呼び出し手順・表示条件**: 左ペインではなく画面上部の検索バーから利用する。
- **備考**: 検索結果からユーザーのロールグループを表示するには、管理単位で制限されていないRole management役割の割当が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 55. リリース ノートと更新プログラム

- **階層**: 上部コマンド バー（参考） > リリース ノートと更新プログラム
- **英語表記**: Top command bar (reference) > Release notes & updates
- **機能内容**: Purview各ソリューションのリリースノートを一元的に閲覧する画面。Message Centerのアナウンス（計画された更新・変更の概要と影響）を表示し、「詳細情報」リンクからMessage Center本体の詳細へ遷移できる。
- **主な設定値と違い**: 設定項目なし（表示のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。
- **呼び出し手順・表示条件**: 画面右上のコマンドバーの「リリース ノートと更新プログラム」アイコンから呼び出す。
- **備考**: 閲覧にはmicrosoft.office365.messageCenter/messages/read権限が必要（Message Center Reader・グローバル閲覧者・グローバル管理者ロールに含まれる）。期待するリリースノートが表示されない場合はロールを確認する。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 56. ヘルプ > ガイド付きツアー

- **階層**: 上部コマンド バー（参考） > ヘルプ > ガイド付きツアー
- **英語表記**: Top command bar (reference) > Help > Guided tours
- **機能内容**: Purviewポータルの主要な機能と特徴をダイアログ形式で順に案内する統合ツアー。初めてポータルを利用する管理者向けのオンボーディング支援機能。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし（案内機能のため）。
- **呼び出し手順・表示条件**: 画面右上のコマンドバーの「ヘルプ」アイコン＞「ガイド付きツアー」から呼び出す。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 57. ヘルプ > ナレッジ センター

- **階層**: 上部コマンド バー（参考） > ヘルプ > ナレッジ センター
- **英語表記**: Top command bar (reference) > Help > Knowledge Center
- **機能内容**: 記事・製品デモ・チュートリアル等の学習資料を集約したナレッジセンターへのショートカット。ソリューション領域別の事前定義フィルターとキーワード検索で目的の資料を探せる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし（学習資料閲覧のため）。
- **呼び出し手順・表示条件**: 画面右上のコマンドバーの「ヘルプ」アイコン＞「ナレッジ センター」から呼び出す（ホームのカードや「すべてのソリューションを表示」＞リソースからも到達可）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 58. ヘルプ > ヘルプが必要ですか?

- **階層**: 上部コマンド バー（参考） > ヘルプ > ヘルプが必要ですか?
- **英語表記**: Top command bar (reference) > Help > Need help?
- **機能内容**: ソリューション別のセルフヘルプとサポート要求の入口。ドロップダウンで対象ソリューション（例: Data Loss Prevention）を選び「Get help」で要求内容を入力すると、要求に応じたAI生成ガイダンスや関連記事が提示される。解決しない場合は「Contact support」からメール・電話でMicrosoftサポートに連絡できる。
- **主な設定値と違い**: 設定項目なし（表示・操作のみ）。
- **推奨される設定（想定）**: 該当なし（サポート導線のため）。
- **呼び出し手順・表示条件**: 画面右上のコマンドバーの「ヘルプ」アイコン＞「ヘルプが必要ですか?」から呼び出す。
- **備考**: AI提案・記事提案は一部のPurviewソリューションでは未提供の場合があるとLearnに記載。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

### 59. フィードバック

- **階層**: 上部コマンド バー（参考） > フィードバック
- **英語表記**: Top command bar (reference) > Feedback
- **機能内容**: 新Purviewポータルに関するフィードバックをMicrosoftへ送信する機能。入力後に「Submit」で送信し、ポータル体験の改善に利用される。
- **主な設定値と違い**: 設定項目なし（入力・送信のみ）。
- **推奨される設定（想定）**: 該当なし。送信時に個人情報・機微情報を含めないことがLearnで注意喚起されている。
- **呼び出し手順・表示条件**: 画面右上のコマンドバーの「フィードバック」アイコンから呼び出す。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-portal>

---

## データ損失防止（Data Loss Prevention）

### 60. 概要

- **階層**: データ損失防止 > 概要
- **英語表記**: Data Loss Prevention > Overview
- **機能内容**: DLPソリューションのホーム画面。ポリシー同期状態、デバイス状態、検出された上位アクティビティ、デバイス全体の正常性など、DLP運用の重要情報へ素早くアクセスできるダッシュボード。Adaptive Protectionの有効化カード等の導線も表示される。
- **主な設定値と違い**: 設定項目なし（表示・導線のみ）。
- **推奨される設定（想定）**: 該当なし（ダッシュボードのため）。ポリシー同期状態とデバイス正常性の定期確認が良いと想定する（運用ガバナンス観点）。
- **備考**: DLPインシデントの詳細調査はMicrosoft Defenderポータル（インシデントとアラート）でも可能。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp>

### 61. ポリシー

- **階層**: データ損失防止 > ポリシー
- **英語表記**: Data Loss Prevention > Policies
- **機能内容**: DLPポリシーの作成・管理画面。テンプレート（金融・医療・プライバシー等）またはカスタムでポリシーを作成し、場所（Exchange/SharePoint/OneDrive/Teams/デバイス/オンプレミス/Fabric・Power BI/M365 Copilot等）、条件と処理（ルール）、管理単位スコープを構成する。Edge for Businessやネットワーク経由のInline web traffic（プレビュー）向けポリシーも作成できる。
- **主な設定値と違い**: 主要設定: ポリシーの状態（シミュレーションモードで実行／ポリシーヒント付きシミュレーション／すぐに有効化／オフのまま。既定は作成時に選択）、アクション（許可[デバイスのみ]／監査のみ／上書き可能なブロック／ブロック）、場所の包含・除外スコープ（場所選択時の既定は全インスタンス）、通知・インシデントレポート（アラート生成）等。シミュレーションモードでは「以降のルールを処理しない」は機能しない。他にポリシー名・ルール名の変更（プレビュー）等。
- **推奨される設定（想定）**: 「オフのまま」で作成しレビュー後、シミュレーションモード→ポリシーヒント付きシミュレーション（パイロット集団に限定）→有効化と段階的に展開し、アクションも監査のみから制限的な設定へ順次移行するのが良いと想定する（Microsoft推奨の展開手順）。実施は情報システム部門が確認と指示の上で行うのが良いと想定する。
- **備考**: 作成にはCompliance administrator等のロールが必要。有効化後の反映は約1時間。「デバイススコープ設定（2026-06新機能）」は今回参照したLearnドキュメントでは未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dlp-create-deploy-policy>

### 62. アラート

- **階層**: データ損失防止 > アラート
- **英語表記**: Data Loss Prevention > Alerts
- **機能内容**: DLPポリシー違反のアラートを閲覧・トリアージ・調査するダッシュボード。フィルター・列カスタマイズ・並べ替えで絞り込み、詳細（概要・イベント・ユーザーアクティビティサマリー）を確認し、状態管理（解決等）・担当者割当・コメント追加・イベント共有リンク作成ができる。Security Copilotによる要約やAlert Triage Agent（プレビュー）でのトリアージにも対応する。
- **主な設定値と違い**: 設定項目なし（表示・トリアージ操作のみ。アラート生成条件は各DLPポリシー側で構成）。アラートの保持期間は監査ログ保持ポリシー設定に依存し、Purviewのダッシュボードでは30日分（Defenderポータルでは6か月）表示される。
- **推奨される設定（想定）**: 重大度の高いアラートから優先的にトリアージし、対応後に状態を「解決済み」へ更新する運用が良いと想定する（Microsoftの調査手順ガイダンス）。
- **備考**: 閲覧にはManage alertsロールとDLP Compliance Management（またはView-Only）が必要。コンテンツプレビューにはContent Explorer Content Viewerロールグループが必要。ユーザーアクティビティサマリーはIRM設定の共有有効化が前提。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dlp-alerts-dashboard-get-started>

### 63. 分類子 > 機密情報の種類

- **階層**: データ損失防止 > 分類子 > 機密情報の種類
- **英語表記**: Data Loss Prevention > Classifiers > Sensitive info types
- **機能内容**: パターンベースの分類子SIT（機密情報の種類）を管理する画面。組み込みSIT（編集不可・コピーして雛形化可）、名前付きエンティティSIT（編集・コピー不可）の一覧表示に加え、正規表現・キーワード・関数を用いたカスタムSITの作成、サンプルファイルによるテスト、一致/不一致フィードバックによる精度調整ができる。
- **主な設定値と違い**: カスタムSITの主要設定: 主要素（正規表現/キーワードリスト/キーワード辞書/関数）、補助要素（裏付け証拠）、信頼度レベル（低=65/中=75/高=85。高信頼度ほど誤検知が減り検知漏れが増える）、近接性（既定は250文字等、主要素と補助要素の距離）。
- **推奨される設定（想定）**: 高信頼度パターンは少ない件数しきい値（5〜10）と、低信頼度パターンは多い件数（20以上）と組み合わせるのが良いと想定する（Microsoftガイダンス）。未使用のカスタムSITの整理・チューニングも推奨されている（Endpoint DLPが全SITで分類するため）。
- **備考**: 資格情報スキャン系SITの利用にはE5ライセンスが必要。SITテスト機能はテナントにExchange Onlineライセンスが1つ以上ないと使用不可。旧「分類」から「分類子」に改称され各ソリューション左ペインへ移設（ポータル移行表で確認）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/sit-sensitive-information-type-learn-about>

### 64. 分類子 > トレーニング可能な分類子

- **階層**: データ損失防止 > 分類子 > トレーニング可能な分類子
- **英語表記**: Data Loss Prevention > Classifiers > Trainable classifiers
- **機能内容**: 機械学習ベースの分類子を管理する画面。Microsoft提供の事前学習済み分類子（Ready to use、多言語対応）と、自組織のサンプルで学習させるカスタム分類子を扱う。DLP・自動ラベル付け・保持ラベル・コミュニケーションコンプライアンス等の条件として利用できる。
- **主な設定値と違い**: 主要設定: カスタム分類子の作成（正例・負例サンプルの投入→予測結果の確認→精度向上→発行）。発行済みカスタム分類子の再トレーニングは不可（削除して再作成）。暗号化された項目には機能しない。
- **推奨される設定（想定）**: まずMicrosoft提供の事前学習済み分類子から利用開始するのが良いと想定する（トレーニング不要で既定提供のため）。カスタム分類子は英語のみ対応のため、日本語コンテンツ主体の環境では適用可否の事前確認が良いと想定する。
- **備考**: カスタム分類子の対応言語は英語のみ。コンテンツエクスプローラーでの分類子別件数表示はプレビュー。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/trainable-classifiers-learn-about>

### 65. 分類子 > EDM 分類子

- **階層**: データ損失防止 > 分類子 > EDM 分類子
- **英語表記**: Data Loss Prevention > Classifiers > EDM classifiers
- **機能内容**: 完全一致データ（Exact Data Match）ベースのSITを管理する画面。スキーマ（XML）定義、機密情報ソーステーブル（最大1億行、日次更新可）のハッシュ化アップロード、ルールパッケージ（主要素・補助要素・信頼度・近接性）の構成により、実データ値に一致する項目を高精度に検出する。データはソルト付きハッシュのみをアップロードするため生値は共有されない。
- **主な設定値と違い**: 主要設定: スキーマのフィールド定義（検索可能フィールド、構成可能一致=区切り記号・大文字小文字の無視、マルチトークン一致の指定）、主要素に対応付ける既存SITの選択、補助要素と信頼度・近接性。DLP・自動ラベル付け・IRM・eDiscovery等で利用可能。
- **推奨される設定（想定）**: EDM SITを高信頼度条件、その基になる組み込みSITを低信頼度条件としてDLPルールで併用する構成が良いと想定する（Microsoftのヒントとして記載）。
- **備考**: ソーステーブルの整備・定期アップロードの運用体制が必要。日本語等ダブルバイト文字セットに対応。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits>

### 66. エクスプローラー > アクティビティ エクスプローラー

- **階層**: データ損失防止 > エクスプローラー > アクティビティ エクスプローラー
- **英語表記**: Data Loss Prevention > Explorers > Activity explorer
- **機能内容**: ラベル付きコンテンツや機密情報に対する操作の履歴ビュー。M365統合監査ログ由来のデータを最大30日分表示し、DLPルール一致・上書き（DLP rule undo含む）、エンドポイントのファイル操作（コピー・印刷等）、ラベル適用・変更などを追跡できる。約50種のフィルターと定義済みフィルターセット（Endpoint DLP activities等）で絞り込む。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作のみ）。個別フィルターの組合せを独自フィルターセットとして保存可能。Security Copilot組み込み（プレビュー）で自然言語からフィルターセット生成が可能。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。ポリシーチューニングの根拠データとして定期確認するのが良いと想定する（Microsoftの運用ガイダンス）。
- **備考**: リアルタイム表示ではない（コアサービスで60〜90分程度の遅延）。閲覧にはInformation Protection系ロール等が必要。旧ポータルの独立メニューから各ソリューション左ペインへ移設（ポータル移行表で確認）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-classification-activity-explorer>

### 67. エクスプローラー > データ エクスプローラー

- **階層**: データ損失防止 > エクスプローラー > データ エクスプローラー
- **英語表記**: Data Loss Prevention > Explorers > Data explorer
- **機能内容**: 機密ラベル・保持ラベル・SITで分類された項目の現在のスナップショットを場所（Exchange/SharePoint/OneDrive/Teams）別にドリルダウンして閲覧する画面（旧コンテンツ エクスプローラー）。項目のネイティブプレビュー・添付プレビュー、CSVエクスポート、カスタムビュー保存、一致/不一致フィードバックによる分類精度改善ができる。
- **主な設定値と違い**: 設定項目なし（表示・エクスポート操作のみ）。ビュー（対象SIT・ラベル・分類子の組合せ）の保存と既定ビュー設定が可能。
- **推奨される設定（想定）**: 内容閲覧が可能な強力な画面のため、Content Explorer List Viewer（一覧のみ）とContent Explorer Content Viewer（内容閲覧）のロールグループを必要最小限の担当者に分けて付与するのが良いと想定する（Microsoftは最小権限を推奨）。付与は情報システム部門が確認と指示の上で行うのが良いと想定する。
- **備考**: 件数反映に最大7日（SharePointのファイルは最大14日）かかる。SharePoint/OneDriveのラベルデータ表示にはファイルの機密ラベル有効化が前提。暗号化ラベル付きSPO/ODファイルは表示されない。Learn上はコンテンツ エクスプローラー（クラシック）として解説されており、新名称「データ エクスプローラー」のページ（data-classification-data-explorer）も存在する。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-classification-content-explorer>

### 68. レポート

- **階層**: データ損失防止 > レポート
- **英語表記**: Data Loss Prevention > Reports
- **機能内容**: DLPの態勢レポート（プレビュー）を表示する画面。「最も多くトリガーされたDLPルールとアクティビティ」「トリガー件数が最多のDLPポリシー」「DLPポリシー違反の上位ユーザー」等の事前構築レポートを30日ローリングウィンドウで提供する。セクション・カード（メトリック/グラフ）を組み合わせたカスタム態勢レポートの作成（Add report）にも対応する。
- **主な設定値と違い**: 主要設定: カスタムレポートのカード構成（期間は最大30日、表示形式=数値/割合/複合、フィルター=ラベル・場所・ワークロード等、グラフ種類=縦棒/横棒/円/ドーナツ/折れ線）。フィルター設定の保存が可能。
- **推奨される設定（想定）**: データが30日ローリングのため、保存が必要なレポートはPDF保存する運用が良いと想定する（Learn記載）。カードは少数に絞る構成が良いと想定する（Microsoftのベストプラクティス）。
- **備考**: 態勢レポート・カスタム態勢レポートはプレビュー（GA前に変更の可能性あり）。シミュレーションモードのDLPポリシーは態勢レポートに表示されない。「2026-05プレビュー開始」という時期は未確認。閲覧にはCompliance administrator等またはInformation Protection系ロールが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-reports>

### 69. 分類子 > コレクション ポリシー

- **階層**: データ損失防止 > 分類子 > コレクション ポリシー
- **英語表記**: Data Loss Prevention > Classifiers > Collection policies
- **機能内容**: ブラウザー・ネットワーク・デバイスから、組織の信頼境界の内外にあるアプリ(生成AI含む)のイベントを収集・分類するためのポリシー。DSPM for AIのAI操作の可視化やネットワークデータセキュリティの土台となる。2026年4月に機密ラベルを条件としたスコープ指定がプレビュー追加。
- **主な設定値と違い**: 収集対象のアクティビティ(テキスト送信/ファイルアップロード等)、対象アプリ(非管理クラウドアプリ/アダプティブアプリスコープ)、コンテンツキャプチャの有無で収集量と課金が変わる。コンテンツキャプチャを有効にするとAIとの会話全文が保存されるためプライバシー影響が大きい。
- **推奨される設定（想定）**: 最初は対象アプリとアクティビティを最小限に絞り、収集量を確認してから拡大するのが良いと想定する。コンテンツキャプチャの有効化は社内合意の上で行うのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > データ損失防止 > 分類子 > コレクション ポリシー。関連する統合設定は 設定 > Data Loss Prevention > Integrations にもある。DSPM for AIの推奨事項からワンクリック作成される既定ポリシーもここに現れる。
- **備考**: 調査済みリストのDLP分類子配下に含まれていない。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/collection-policies-solution-overview>

### 70. セキュリティ ストア

- **階層**: データ損失防止 > セキュリティ ストア
- **英語表記**: Data Loss Prevention > Security Store
- **機能内容**: DLPのパートナー統合(SASE/セキュアブラウザー等)を検出・購入・有効化するストアページ。2026年3月末〜4月末にGAロールアウト。ネットワークデータセキュリティで非Microsoft SASE製品と双方向連携する際の構成起点となる。
- **主な設定値と違い**: 統合を有効化しない限り既存DLPポリシーやユーザーへの影響はない。非Microsoftパートナーと統合すると、ポリシー構成の一部(ユーザー識別子含む)がパートナー側に共有・保存され得る点が有効化時の主要な差異。
- **推奨される設定（想定）**: パートナー統合の有効化前に、共有されるデータの範囲をパートナーの利用条件とあわせて確認するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > データ損失防止 ソリューション内から到達。URL直打ちは https://purview.microsoft.com/datalossprevention/securitystore 。
- **備考**: 2026年新設ページのため調査済みリストのDLP配下に存在しない。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dlp-network-data-security-learn>

### 71. ネットワーク データ セキュリティ

- **階層**: データ損失防止 > ネットワーク データ セキュリティ
- **英語表記**: Data Loss Prevention > Network data security
- **機能内容**: Purviewの分類・DLPをネットワーク層に拡張する新領域(2026年7月時点でEntra Global Secure Access統合はプレビュー、非Microsoft SASE統合はGA/プレビュー混在)。ブラウザー・アプリ・API経由で生成AI(ChatGPT/Gemini/Claude等)や非承認クラウドストレージ、Webメール、SNSへ送られる機密データを検出・ブロックできる。単一のメニュー項目ではなく、Security Store+コレクションポリシー+DLPポリシーの組合せで構成する。
- **主な設定値と違い**: 監視のみ(コレクションポリシー、非同期)か、保護あり(DLPポリシー、リアルタイムで監査のみ/ブロック)かで構成が分かれる。E7ライセンスまたはE5+Entra Internet Access(GSA経路)か、E5+PAYG(非Microsoft SASE経路)でライセンス要件が異なり、いずれもPAYG構成が事前に必要。B2Bゲストユーザーには適用されない。
- **推奨される設定（想定）**: 先行してコレクションポリシーによる監視のみで実態を把握し、その後ブロックへ段階移行するのが良いと想定する。ライセンス経路の選択は情報システム部門への確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > データ損失防止 > Security Store で統合を構成後、コレクションポリシー(DLP > 分類子)またはDLPポリシーで対象を定義。結果は アクティビティ エクスプローラー(enforcement plane=networkでフィルター)とDSPM for AIに表示。
- **備考**: 2026年7月発表の新機能群。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dlp-network-data-security-learn>

---

## 情報保護（Information Protection）

### 72. 概要

- **階層**: 情報保護 > 概要
- **英語表記**: Information Protection > Overview
- **機能内容**: 情報保護（Information Protection）ソリューションのホーム画面。機密ラベル・ラベルポリシー・自動ラベル付け等の各機能への導線と、ラベル利用状況等のサマリー情報を表示する。
- **主な設定値と違い**: 設定項目なし（表示・導線のみ）。
- **推奨される設定（想定）**: 該当なし（ダッシュボードのため）。
- **備考**: 本画面固有の構成要素の詳細は今回参照したLearnドキュメントでは未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/information-protection>

### 73. 機密ラベル

- **階層**: 情報保護 > 機密ラベル
- **英語表記**: Information Protection > Sensitivity labels
- **機能内容**: 組織のデータを分類・保護する機密ラベルの作成・管理画面。ラベルはメタデータとして項目に永続的に付与され、暗号化・コンテンツマーキング（ヘッダー/フッター/透かし）・コンテナー保護（Teams/サイト/グループ）・既定共有リンク種別などの保護設定を実施できる。一覧の並び順がラベルの優先度となる。
- **主な設定値と違い**: 主要設定: スコープ（「ファイルとその他のデータ資産」が既定で選択。メール・会議・グループとサイト）、暗号化（ユーザー・アクセス許可・期間の指定、ユーザー割当も可）、コンテンツマーキング（透かし255文字/ヘッダー・フッター1,024文字上限等）、ラベル単位の自動/推奨ラベル付け、優先順位の変更。他にラベルグループ（親ラベルの後継）、ラベルの色等。
- **推奨される設定（想定）**: ラベル数は主要ラベル5個以内・サブラベル5個以内程度に抑え、最も制限の強いラベルを一覧の下位（高優先度）に配置する構成が良いと想定する（Microsoftのベストプラクティス。実運用でラベル過多は効果低下と記載）。
- **備考**: ユーザー定義のアクセス許可で暗号化するラベルはテナント上限500個。ラベル削除しても適用済みコンテンツの保護は残る。一覧のエクスポート（CSV）機能は今回参照したLearnドキュメントでは未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/sensitivity-labels>

### 74. ラベル ポリシー

- **階層**: 情報保護 > ラベル ポリシー
- **英語表記**: Information Protection > Label policies
- **機能内容**: 作成した機密ラベルをユーザー・グループへ発行（公開）するポリシーの管理画面。誰にどのラベルを表示するかを制御し、既定ラベル・必須ラベル付け・格下げ時の理由入力・カスタムヘルプリンク等のポリシー設定を構成する。複数ポリシーの適用時は優先度（順序番号が最大のポリシー）の設定が競合時に勝つ。
- **主な設定値と違い**: 主要設定: 発行対象（ユーザー/メール有効セキュリティグループ/配布グループ/M365グループ。既定は全ユーザー発行が一般的）、既定ラベル（ドキュメント/メール/会議/コンテナー/Power BI別に指定可）、ラベル変更時の理由入力の必須化、必須ラベル付け（保存・送信前にラベル必須）、詳細情報のカスタムURL、ポリシーの優先順位（上下移動）。
- **推奨される設定（想定）**: 既定ラベルには暗号化を適用しないラベルを指定し、必須ラベル付けは利用者教育とセットで段階導入するのが良いと想定する（暗号化既定ラベルは外部共有で問題になり得るとMicrosoftが注意喚起。教育なしでは誤ラベルの原因になる旨も記載）。
- **備考**: 発行後、ユーザーへの反映に最大24時間。「同期状態表示（2026-05プレビュー）」および「Export policies（ZIP/CSV）」は今回参照したLearnドキュメントでは未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/sensitivity-labels>

### 75. 自動ラベル付け

- **階層**: 情報保護 > 自動ラベル付け
- **英語表記**: Information Protection > Auto-labeling
- **機能内容**: SharePoint・OneDrive・Exchange内の保存済みデータにサービス側で機密ラベルを自動適用する自動ラベル付けポリシーの管理画面。SIT・トレーニング可能な分類子等の条件に一致した項目へラベルを適用（または削除）する。適用前に必ずシミュレーションを1回以上実行する必要があり、結果を「確認する項目」タブでレビューしてから有効化する。
- **主な設定値と違い**: 主要設定: 対象の場所（既定でSharePoint/OneDrive/Exchangeすべてが含まれ、保存時はシミュレーションモードで実行される）、条件（SIT/分類子）、適用ラベル、シミュレーション実行と「7日間編集がなければ自動的に有効化」オプション、手動ラベルの置換可否。上限: 1日10万ファイル/テナント、ポリシー100個/テナント、明示指定100拠点/ポリシー、シミュレーション一致400万ファイル。
- **推奨される設定（想定）**: シミュレーションモードで結果を確認・チューニングし、範囲を段階的に拡大してから有効化する運用が良いと想定する（ワークフローに組み込まれたMicrosoft推奨手順。ユーザー操作を介さないため推奨ラベルは使えず、事前検証が前提とされる）。
- **備考**: シミュレーションには監査の有効化が必要。SPO/ODでのラベル適用にはファイルの機密ラベル有効化が前提。シミュレーション結果の内容表示にはData Classification Content Viewerロール、有効化にはCompliance Administrator等が必要。「ポリシー別レビューページ（2026-05新機能）」という位置付けは未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/apply-sensitivity-label-automatically>

### 76. 分類子 > 機密情報の種類

- **階層**: 情報保護 > 分類子 > 機密情報の種類
- **英語表記**: Information Protection > Classifiers > Sensitive info types
- **機能内容**: 情報保護の左ペインから利用するSIT管理画面（DLP配下の同名画面と同一機能）。組み込み・名前付きエンティティ・カスタム・EDMの各SITを一覧し、カスタムSITの作成・コピー・テスト・精度フィードバックができる。SITは機密ラベルの自動適用条件やDLP・保持・IRM等の条件として共通利用される。
- **主な設定値と違い**: カスタムSITの主要設定: 主要素（正規表現/キーワード/辞書/関数）、補助要素、信頼度レベル（低65/中75/高85）、近接性。組み込みSITは編集不可（コピーで複製可）。
- **推奨される設定（想定）**: 高信頼度は少ない件数、低信頼度は多い件数と組み合わせるのが良いと想定する（Microsoftガイダンス）。本番利用前に想定ワークロード毎の検出テストが良いと想定する（ワークロード間で検出差があるとLearn記載）。
- **備考**: 資格情報スキャンSITはE5必要。テストにはExchange Onlineライセンスが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/sit-sensitive-information-type-learn-about>

### 77. 分類子 > トレーニング可能な分類子

- **階層**: 情報保護 > 分類子 > トレーニング可能な分類子
- **英語表記**: Information Protection > Classifiers > Trainable classifiers
- **機能内容**: 情報保護の左ペインから利用するトレーニング可能な分類子の管理画面（DLP配下と同一機能）。事前学習済み分類子の確認とカスタム分類子の作成・学習・発行を行い、機密ラベルの自動適用・DLP・保持ラベル等の条件として利用する。
- **主な設定値と違い**: 主要設定: カスタム分類子の作成（正例・負例サンプル投入、精度確認、発行）。発行後の再トレーニング不可。暗号化項目には非対応。
- **推奨される設定（想定）**: 事前学習済み分類子の利用から始めるのが良いと想定する（既定提供・学習不要のため）。カスタムは英語のみのため適用範囲の事前確認が良いと想定する。
- **備考**: カスタム分類子は英語のみ対応。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/trainable-classifiers-learn-about>

### 78. 分類子 > EDM 分類子

- **階層**: 情報保護 > 分類子 > EDM 分類子
- **英語表記**: Information Protection > Classifiers > EDM classifiers
- **機能内容**: 情報保護の左ペインから利用するEDM分類子の管理画面（DLP配下と同一機能）。スキーマ定義・機密情報ソーステーブルのハッシュ化アップロード・ルールパッケージ構成により、実データ値との完全一致検出を行うSITを管理する。自動ラベル付け（サービス側・クライアント側）の条件としても利用できる。
- **主な設定値と違い**: 主要設定: スキーマ（フィールド・検索可能設定・構成可能一致・マルチトークン）、主要素SITの対応付け、信頼度・近接性。ソーステーブルは最大1億行・日次更新可。
- **推奨される設定（想定）**: EDMを高信頼度、基のSITを低信頼度で併用する構成が良いと想定する（Microsoftのヒント）。
- **備考**: 運用にはソースデータの定期更新プロセスが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits>

### 79. エクスプローラー > データ エクスプローラー

- **階層**: 情報保護 > エクスプローラー > データ エクスプローラー
- **英語表記**: Information Protection > Explorers > Data explorer
- **機能内容**: 情報保護の左ペインから利用するデータエクスプローラー（旧コンテンツ エクスプローラー。DLP配下と同一機能）。機密ラベル・保持ラベル・SITで分類された項目のスナップショットを場所別に閲覧し、項目のプレビュー・CSVエクスポート・ビュー保存ができる。
- **主な設定値と違い**: 設定項目なし（表示・エクスポート操作のみ）。ビューの保存・既定ビュー設定が可能。
- **推奨される設定（想定）**: List Viewer/Content Viewerロールグループを必要最小限に付与するのが良いと想定する（内容閲覧が可能な画面のため。Microsoftは最小権限を推奨）。
- **備考**: 件数反映に最大7日（SharePointは最大14日）。閲覧ロールは管理単位で制限可能。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-classification-content-explorer>

### 80. エクスプローラー > アクティビティ エクスプローラー

- **階層**: 情報保護 > エクスプローラー > アクティビティ エクスプローラー
- **英語表記**: Information Protection > Explorers > Activity explorer
- **機能内容**: 情報保護の左ペインから利用するアクティビティエクスプローラー（DLP配下と同一機能）。ラベルの適用・変更・削除、保護の適用・解除、ファイル操作等のアクティビティを最大30日分表示し、ラベル運用やDLP統制の有効性を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作のみ）。フィルターセットの保存が可能。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。ラベル格下げの理由等を定期確認し、ポリシー改善につなげる運用が良いと想定する（Microsoftの運用ガイダンス）。
- **備考**: Exchangeの保持アクティビティは監視対象外。旧AIPラベルはGUID表示になる場合あり。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-classification-activity-explorer>

### 81. レポート

- **階層**: 情報保護 > レポート
- **英語表記**: Information Protection > Reports
- **機能内容**: 情報保護の態勢レポート（プレビュー）を表示する画面。「ラベルの分布と採用状況」「自動ラベル付けポリシーのカバレッジ」「機密ラベルのアクティビティ」等の事前構築レポートを30日ローリングウィンドウで提供する。カスタム態勢レポート（Add report）の作成にも対応し、アクティビティエクスプローラー等へのリンクも表示される。
- **主な設定値と違い**: 主要設定: カスタムレポートのセクション・カード構成（メトリックカード/グラフカード、期間最大30日、ラベル・場所・ワークロード等のフィルター）。フィルター設定の保存が可能。
- **推奨される設定（想定）**: 30日ローリングのため、必要なレポートはPDF保存する運用が良いと想定する（Learn記載）。
- **備考**: 情報保護の態勢レポート・カスタム態勢レポートはプレビュー。閲覧にはCompliance administrator等またはInformation Protection系ロールが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-reports>

### 82. ポリシー > 保護ポリシー (プレビュー)

- **階層**: 情報保護 > ポリシー > 保護ポリシー (プレビュー)
- **英語表記**: Information Protection > Policies > Protection policies (preview)
- **機能内容**: 機密ラベルが付いたデータ資産へのアクセスを、M365以外のデータソース(Azure Blob Storage/ADLS Gen2/Microsoft Fabric)でも自動的に制限するポリシー。Data Mapのスキャンで検出されたラベル付き資産に対し、指定したユーザー/グループ以外のアクセスを拒否する。調査済みリストの情報保護配下(機密ラベル/ラベルポリシー/自動ラベル付け)に含まれない「ポリシー > 保護ポリシー」節。
- **主な設定値と違い**: ポリシーの有効/無効、対象ラベル、対象ソース(最大10リソース)、許可ユーザーの選択で挙動が決まる。有効化すると許可リスト外の全員が対象資産へアクセス不可となるため、スキャン用サービスプリンシパルを許可リストに含めないと以後のスキャンが失敗する。M365 E5とPAYG課金(保護資産数ベース)が前提。
- **推奨される設定（想定）**: 対象リソースを限定した検証から始め、スキャン用アカウントを許可グループへ含める運用を先に整えるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > 情報保護 > ポリシー > 保護ポリシー(Information Protection > Policies > Protection policies)。データソース側で事前に Data Map > データ ソース > 対象ソースの「Data policy enforcement」トグルをOnにする必要がある。
- **備考**: プレビュー。日本語表記未確認。Data Map/データガバナンスのロール(Data Source Administrator等)も必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-gov-protection-policy>

---

## インサイダー リスク管理（Insider Risk Management）

### 83. 概要

- **階層**: インサイダー リスク管理 > 概要
- **英語表記**: Insider Risk Management > Overview
- **機能内容**: インサイダーリスク管理（IRM）のホーム画面。初期設定を支援する「推奨アクション」（権限設定・ポリシーインジケーター選択・ポリシー作成等）と、ポリシーを作成せずに組織の潜在的リスクを評価する分析（Analytics）スキャンの実行カードを表示する。
- **主な設定値と違い**: 主要設定: 推奨アクションの実施状況管理、分析スキャンの実行（Run scan）。詳細な全体設定（プライバシー/匿名化・ポリシーインジケーター・インテリジェント検出等）は設定ページ側で構成する。
- **推奨される設定（想定）**: ポリシー作成前にまず分析（Analytics）を有効化し、検出された潜在リスクを基にポリシー種別としきい値を設計するのが良いと想定する（ポリシー不要でリスク評価できるとMicrosoftが案内）。ユーザー名の匿名化（既定で有効な仮名化）は維持が良いと想定する（プライバシーバイデザインの既定値）。
- **備考**: 利用にはInsider Risk Management系ロールグループが必要。対応リージョンはAzure依存関係のある地域に限定。一部インジケーターが従量課金の有効化を要する点は本ページ以外（課金モデル文書）に記載。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management>

### 84. アラート

- **階層**: インサイダー リスク管理 > アラート
- **英語表記**: Insider Risk Management > Alerts
- **機能内容**: IRMポリシーが生成したアラートのトリアージ画面。従来の標準ダッシュボードとTriage Agent（Security Copilotエージェント）ダッシュボードを統合した単一アラート一覧（統合アラートエクスペリエンス、プレビュー）が提供され、確認してケース作成/既存ケースへ追加/却下（複数一括却下可）を行う。アラート詳細ではリスク要因・アクティビティエクスプローラー・ユーザーアクティビティ・データリスクグラフ等を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・トリアージ操作が中心。アラート量=Alert volumeや通知はIRM設定側で構成）。アラート状態は「要確認/確認済み/却下/解決済み」、重大度は「高/中/低」。フィルターセットの保存・列カスタマイズが可能。
- **推奨される設定（想定）**: 重大度の高いアラート（統合ビューではNeeds Attentionフィルター）から優先的にトリアージする運用が良いと想定する（Microsoftの調査ガイダンス）。
- **備考**: 統合アラートエクスペリエンスはプレビューで「Alerts (preview)」タブから利用。クラシック体験は2026-08-31以降サポート終了とLearnに記載（Spotlightは統合版で廃止）。Triage AgentはSecurity Copilotの有効化が前提。「2026-07プレビュー開始」という時期自体は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-activities>

### 85. ケース

- **階層**: インサイダー リスク管理 > ケース
- **英語表記**: Insider Risk Management > Cases
- **機能内容**: アラートから作成したケース（ユーザー単位）を調査・対応する画面。ケース概要・アラート・ユーザーアクティビティ・アクティビティエクスプローラー（プレビュー）・フォレンジック証拠・コンテンツエクスプローラー・ケースノート・共同作業者の各タブで調査し、通知メール送信、eDiscovery（Premium）へのエスカレーション、ServiceNow/メール共有、Power Automateフロー、Teamsチーム連携、解決（Benign/Confirmed policy violation）を実行できる。
- **主な設定値と違い**: 設定項目なし（ケース操作が中心）。担当者割当、フィルターセット保存（最大5件）、列カスタマイズ、状態変更・担当変更等で自動追記されるシステム生成ノート（プレビュー）等。
- **推奨される設定（想定）**: 解決時の分類（Benign/Confirmed policy violation）と対応理由の記録を運用ルール化するのが良いと想定する（ケースノートが監査証跡となるため。一般的なガバナンス観点）。
- **備考**: 通知メール送信ではケースは自動的にクローズされない。解決時に「関連コンテンツを即時削除」を選ぶと復元不可。管理単位でスコープされた管理者は担当範囲のケースのみ閲覧可。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-cases>

### 86. ポリシー

- **階層**: インサイダー リスク管理 > ポリシー
- **英語表記**: Insider Risk Management > Policies
- **機能内容**: IRMポリシーの作成・管理画面。「Create policy」からテンプレート（退職予定者によるデータ窃盗/データ漏えい/優先ユーザーのデータ漏えい/リスクの高いAI使用/セキュリティポリシー違反/Risky Agents等）を選択し、対象ユーザー・優先コンテンツ・トリガーイベント・リスクインジケーター・しきい値を構成する。
- **主な設定値と違い**: 主要設定: テンプレート選択、対象ユーザー/グループ（全体または限定）、トリガーイベント、ポリシーインジケーターとしきい値（分析推奨値の利用可）、優先ユーザーグループ、リスクスコアブースター。テンプレートによりHRコネクタ等の前提条件が異なる（例: 退職者テンプレートはHRコネクタ必要）。
- **推奨される設定（想定）**: テンプレートベースで少数のポリシーから開始し、しきい値は分析（Analytics）の推奨値を利用するのが良いと想定する（Microsoftの構成ガイダンス）。対象は段階的に拡大するのが良いと想定する。
- **備考**: 一部テンプレート（Patient data misuse、Risky browser usage等）はプレビュー。テンプレートごとに必要なコネクタ・前提設定あり。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management>

### 87. ユーザー

- **階層**: インサイダー リスク管理 > ユーザー
- **英語表記**: Insider Risk Management > Users
- **機能内容**: IRMポリシーのスコープに入ったユーザーを一覧するダッシュボード。アクティブなアラートを持つユーザー、トリガーイベントのみのユーザー、ポリシーへ一時追加したユーザーを表示し、アラート重大度レベル・アクティブアラート数・確認済み違反数等を確認できる。ユーザー詳細ではプロファイルと過去90日のアクティビティ履歴を閲覧し、Copilotによる要約（プレビュー）やスコアリング停止操作ができる。
- **主な設定値と違い**: 主要設定: ユーザーの一時追加時のアクティブ化ウィンドウ（グローバル設定と長い方が優先）、スコアリング停止（Stop scoring activity for users）。表示情報の匿名化はIRM全体設定に従う。
- **推奨される設定（想定）**: ユーザー名の匿名化設定（既定で有効）を維持し、実名確認は調査上必要な場合に限定する運用が良いと想定する（プライバシーバイデザインの既定値）。
- **備考**: 拡張ユーザープロファイル（Entra属性: 勤務地・従業員種別・部署・最終勤務日等）は統合アラートエクスペリエンス（プレビュー）内で提供され、仮名化有効時は表示されない。一時追加ユーザーの表示まで数時間〜24時間かかる場合あり。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-users>

### 88. フォレンジックの証拠

- **階層**: インサイダー リスク管理 > フォレンジックの証拠
- **英語表記**: Insider Risk Management > Forensic evidence
- **機能内容**: リスクの高いユーザー操作の画面キャプチャ（クリップ）を取得・確認するオプトインのアドオン機能。既定でオフであり、ポリシー作成には二重承認（デュアル認可）、対象ユーザーごとにキャプチャ要求とApproversロールによる承認が必要。取得したクリップはアラート/ユーザーアクティビティレポートのフォレンジック証拠タブで確認する。
- **主な設定値と違い**: 主要設定: キャプチャ方式（特定のアクティビティのみ／すべてのアクティビティ）、対象アプリ・Webサイトの包含/除外、キャプチャ前後の時間設定、Enhanced Phishing Protection連動（プレビュー）、ユーザーへの通知有無。デバイスのオンボーディングとMicrosoft Purviewクライアントのインストールが前提。試用容量は最大20GBで追加容量は購入。
- **推奨される設定（想定）**: 「特定のアクティビティ」のみのキャプチャとし、個人利用アプリ（私用メール・SNS等）を除外する構成が良いと想定する（ストレージ節約とユーザープライバシー保護のためとMicrosoftが記載。既定はオフのため有効化は最小範囲からが妥当と想定する）。承認フローには人事・法務等の担当を関与させる設計が良いと想定する。
- **呼び出し手順・表示条件**: 設定（Forensic evidence設定）で機能を有効化し、キャプチャ要求の承認を経て利用可能になる（既定は無効）。
- **備考**: クリップはキャプチャから120日で削除される（事前にダウンロード/転送可）。対応OSはWindows 10/11 Enterprise（Windows 365含む）でハードウェア最小要件あり。容量課金（追加容量購入）の詳細は課金モデル文書を参照。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-forensic-evidence>

### 89. Adaptive Protection

- **階層**: インサイダー リスク管理 > Adaptive Protection
- **英語表記**: Insider Risk Management > Adaptive protection
- **機能内容**: IRMの機械学習で判定したインサイダーリスクレベル（高=Elevated/中=Moderate/低=Minor）に応じて、DLP・データライフサイクル管理（プレビュー）・Entra条件付きアクセス（プレビュー）の保護を動的に適用する機能。ダッシュボード、インサイダーリスクレベル、リスクレベル割当ユーザー、DLPポリシー、条件付きアクセスポリシーの各タブで構成・確認する。
- **主な設定値と違い**: 主要設定: 有効/無効（Adaptive Protection settingsタブ。無効化でリスクレベルは全リセット）、クイックセットアップ（データ漏えいテンプレートのIRMポリシー・リスクレベル定義・テストモードのDLPポリシー2種・レポート専用の条件付きアクセスポリシー・120日保持のDLM自動ポリシーを自動作成）またはカスタムセットアップ、リスクレベル条件のカスタマイズ、過去アクティビティ検出期間（既定7日、5〜30日）、リスクレベル保持期間（既定7日、5〜30日）、自動失効（既定で有効）。
- **推奨される設定（想定）**: クイックセットアップではDLPはテストモード（監査のみ）・条件付きアクセスはレポート専用で開始されるため、影響を確認してから強制モードへ移行するのが良いと想定する（既定値がその設計になっており、MicrosoftもDLPポリシーの事前テストを推奨）。
- **備考**: 設定変更にはInsider Risk Management/同Adminsロールグループが必要（DLP・条件付きアクセス側は各ソリューションのロールが必要）。有効化後の反映に最大36時間、クイックセットアップ完了まで最大72時間。米国政府クラウドでは未提供。日本語UI名は英語表記のままの可能性があり日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection>

### 90. レポート

- **階層**: インサイダー リスク管理 > レポート
- **英語表記**: Insider Risk Management > Reports
- **機能内容**: IRMの各種レポートを表示する画面。アラートレポート（プレビュー。生成数・対応状況・部門/国別・トリアージ生産性）、分析レポート（匿名化されたリスク分析の要約とポリシー推奨）、ケースレポート（プレビュー）、ユーザーアクティビティレポート（ポリシー外ユーザーも最大90日間の期間指定で調査可能）、従量課金（Pay-as-you-go）使用状況レポートを提供する。
- **主な設定値と違い**: 主要設定: 表示レポートのカスタマイズ（Customize view）、期間・フィルター指定、エクスポート（チャート画像またはCSV）、ユーザーアクティビティレポートの作成（対象ユーザー・期間指定）。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。従量課金レポートでコストとポリシー設定の定期見直しを行うのが良いと想定する（コスト最適化に有用とLearn記載）。
- **備考**: ユーザーアクティビティのデータ反映は活動から約48時間後、レポート生成に最大10時間。閲覧権限はレポート種別で異なる（分析はAdmins等）。従量課金レポートの「2026-03 GA」という時期は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-reports>

### 91. 通知テンプレート

- **階層**: インサイダー リスク管理 > 通知テンプレート
- **英語表記**: Insider Risk Management > Notice templates
- **機能内容**: ポリシー一致でケース化したユーザーへ送るリマインダー通知メールのテンプレート管理画面。うっかりミスによる違反者への注意喚起・研修案内等に利用し、コンプライアンス教育と監査証跡の形成に役立てる。ケースからの送信時にテンプレート値を上書きすることもできる。
- **主な設定値と違い**: 主要設定: テンプレート名、送信元（Send from）、件名、本文（テキストまたはHTML。HTMLのhref属性はシングルクォートのみ対応）。作成・編集・削除が可能。
- **推奨される設定（想定）**: 研修リンクや社内規程リンクを含む定型テンプレートを事前整備し、ケース対応を標準化するのが良いと想定する（通知が教育プログラムと監査証跡の一部になるとLearn記載）。文面は人事部門等と調整するのが良いと想定する。
- **備考**: 左ペインの表示名はLearn上「Notification templates（通知テンプレート）」。送信先はケース対象ユーザーのメールアドレスのみ。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/insider-risk-management-notices>

---

## DSPM（Data Security Posture Management）

### 92. Posture

- **階層**: DSPM > Posture
- **英語表記**: Data Security Posture Management > Posture
- **機能内容**: 新版DSPMの初期表示ダッシュボード。Security Copilotの推奨プロンプト、主要な態勢メトリック、リスク基準で優先表示される上位の目標（Objectives）、データ資産全体の利用スナップショット、組織のデータセキュリティ態勢の30日トレンドグラフを表示する。
- **主な設定値と違い**: 設定項目なし（表示・導線のみ）。
- **推奨される設定（想定）**: 該当なし（ダッシュボードのため）。表示された上位の目標から対応に着手するのが良いと想定する（リスク順に提示されるため）。
- **備考**: 初回利用時に初期セットアップタスクの承諾が必要で、データ表示まで1日程度かかる（Learn記載）。閲覧にはEntraのCompliance Administratorロール相当またはPurview Compliance Administratorロールグループが必要。「新版は2026-05 GA」という時期は未確認。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 93. Objectives

- **階層**: DSPM > Objectives
- **英語表記**: Data Security Posture Management > Objectives
- **機能内容**: データセキュリティ目標をカード形式で提示する画面。「Microsoft 365 Copilot/Copilot対話でのデータ露出防止」「機微データの過剰共有防止」「危険な場所へのデータ持ち出し（流出）防止」「組織内の機微データの検出」等の目標ごとに、関連ソリューションを束ねたエンドツーエンドのワークフロー、主要メトリック、ワンクリックポリシーを含む修復プランと推奨アクションを提供する。
- **主な設定値と違い**: 主要設定: 各目標内の推奨アクションの実行（機密ラベル適用、DLPポリシー構成、調査の開始等）、ワンクリックポリシーの有効化。「危険な場所への持ち出し防止」目標ではData Security Investigations連携のプロアクティブAIインサイトを有効化できる。
- **推奨される設定（想定）**: 目標カードの修復プランに沿って優先度の高い目標から順にワンクリックポリシー・推奨アクションを適用するのが良いと想定する（組織データに合わせて優先提示されるため）。ポリシーの有効化は影響確認のうえ情報システム部門が確認と指示の上で行うのが良いと想定する。
- **備考**: AIエージェントによる自動アクションはユーザーの確認・承認を前提とし監査される。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 94. AI observability

- **階層**: DSPM > AI observability
- **英語表記**: Data Security Posture Management > AI observability
- **機能内容**: 組織内のAIアプリ・エージェント（Microsoft Agent 365を含む）のインベントリ画面。過去30日間にアクティビティのあったAIアプリ/エージェント数、高リスク数、機微な対話を含む総数を表示し、個々のエージェントの内訳と統制ポリシーを確認できる。
- **主な設定値と違い**: 設定項目なし（表示・確認が中心）。ガバナンス用ポリシーの確認・作成への導線あり。
- **推奨される設定（想定）**: 該当なし（インベントリ閲覧のため）。高リスク判定のエージェントから統制ポリシーの適用を検討するのが良いと想定する（リスクベースの一般的なガバナンス観点）。
- **備考**: Agent 365のインベントリは本画面で確認する（Discover配下のApps and agentsには含まれない）。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 95. Asset explorer > Agent タブ

- **階層**: DSPM > Asset explorer > Agent タブ
- **英語表記**: Data Security Posture Management > Asset explorer > Agent tab
- **機能内容**: Data Security Posture Agent（Security Copilotのエージェント、プレビュー）用のタブ。エージェントが分析したデータ資産の態勢情報を確認する。
- **主な設定値と違い**: 主要設定: Data Security Posture Agentの利用設定（エージェントの有効化はSecurity Copilot側の構成に依存）。詳細設定は今回参照した範囲では未確認。
- **推奨される設定（想定）**: 状況依存（Security Copilot利用有無に依存）。エージェント利用時はアクティビティの監査確認を併用するのが良いと想定する（AIアクションは監査されるとLearn記載）。
- **備考**: プレビュー機能。Security Copilotの利用が前提。タブ内の詳細仕様は未確認。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 96. Asset explorer > Standard タブ

- **階層**: DSPM > Asset explorer > Standard タブ
- **英語表記**: Data Security Posture Management > Asset explorer > Standard tab
- **機能内容**: 組織全体の未ラベル/分類済みデータをワークロード別に統合表示するタブ。Microsoftの場所（現時点ではMicrosoft 365のみ）と、パートナーソリューション連携による非Microsoftの場所でフィルターして確認できる。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。未ラベルの機微データが多いワークロードから自動ラベル付け等の対策を検討するのが良いと想定する（一般的なガバナンス観点）。
- **備考**: Microsoftの場所は現在Microsoft 365のみ。非Microsoftの場所はパートナー連携（Varonis、Cyera、BigID、OneTrust等）で実現。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 97. Discover > Apps and agents

- **階層**: DSPM > Discover > Apps and agents
- **英語表記**: Data Security Posture Management > Discover > Apps and agents
- **機能内容**: 組織で利用されたAIアプリとそのエージェントのダッシュボード。直近利用の多い上位20エージェントについて、アクセスした機微データの詳細とPurviewポリシーによる保護状況を確認できる。
- **主な設定値と違い**: 設定項目なし（表示・確認が中心）。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。保護ポリシーが未適用のエージェントを特定し、統制の追加を検討するのが良いと想定する（一般的なガバナンス観点）。
- **備考**: Agent 365は本画面に含まれないため、AI observabilityページを使用する（Learn記載）。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 98. Discover > アクティビティ エクスプローラー

- **階層**: DSPM > Discover > アクティビティ エクスプローラー
- **英語表記**: Data Security Posture Management > Discover > Activity explorer
- **機能内容**: 機微情報や機密ラベル付きコンテンツに関するアクティビティを確認する画面。「AI activities」タブでは生成AIサイトへのアクセス、プロンプトと応答の内容および機微情報の含有有無、AI対話中のDLPルール一致等、AI操作に特化したイベントを確認できる。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。AI対話での機微情報検出状況を定期確認し、DLP・ラベルポリシーの改善につなげる運用が良いと想定する（Microsoftの活用シナリオに沿う）。
- **備考**: プロンプト・応答の閲覧には対応する権限が必要（クラシック版ドキュメントの権限要件に準拠）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 99. Discover > データ リスク評価

- **階層**: DSPM > Discover > データ リスク評価
- **英語表記**: Data Security Posture Management > Discover > Data risk assessments
- **機能内容**: 機微データの過剰共有リスクを特定・修復・監視する評価機能。利用状況上位100のSharePointサイトを対象とする既定評価が週次で自動実行され、対象ユーザー・データソースを指定するカスタム評価も作成できる。サイト別の詳細で「特定（Identify）」「保護（Protect）」「監視（Monitor）」の各タブから、オンデマンド分類、ラベルによるアクセス制限、自動ラベル付けポリシー作成、保持ポリシー作成等の修復アクションを実行する。
- **主な設定値と違い**: 主要設定: カスタム評価の作成（対象ユーザー・スキャン対象・アイテムレベルスキャンの有無）、修復アクション（Restrict access by label/Restrict all items[SharePoint Restricted Content Discovery]/自動ラベル付けポリシー/保持ポリシー）、結果のエクスポート（Excel/CSV/JSON/TSV）。Fabricタブは事前にEntra登録アプリとFabric管理ポータルのAdmin API設定が必要。
- **推奨される設定（想定）**: 既定評価（週次自動実行）の結果を定期確認し、必要に応じてカスタム評価を実行する運用が良いと想定する（既定で自動実行される設計のため）。修復アクションのうち共有リンク削除は正当なアクセスも阻害し得るため慎重な適用が良いと想定する（Learnでも限定利用を推奨）。
- **備考**: 初回の既定評価は結果表示まで4日程度の遅延あり。カスタム評価の結果表示は48時間以降で、再実行は複製で行う（30日で期限切れ）。アイテムレベルスキャンはSharePoint最大10サイト・1拠点20万項目上限・OneDrive非対応（クラシック版ドキュメントの記載に準拠）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 100. Tasks and actions > Remediation actions

- **階層**: DSPM > Tasks and actions > Remediation actions
- **英語表記**: Data Security Posture Management > Tasks and actions > Remediation actions
- **機能内容**: 初期セットアップタスクやセキュリティ目標とは独立して、自動ポリシー（検出・保護用の既定ポリシー）を特定・作成する画面。作成できるポリシーの多くは旧DSPM for AIの既定ポリシー（データ検出用・機微データ保護用）に由来する。
- **主な設定値と違い**: 主要設定: 各修復アクション（既定ポリシー）の作成・有効化。個々のポリシーの編集は対応する各ソリューション（DLP・IRM等）側で行う。
- **推奨される設定（想定）**: 未設定の検出系（監査・データ収集）ポリシーから有効化し、データが蓄積された後に保護系ポリシーを段階適用するのが良いと想定する（レポート・分析がデータ収集を前提とするため）。
- **備考**: 既定ポリシーの内容はDSPM for AIのconsiderationsドキュメントに準拠。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 101. レポート

- **階層**: DSPM > レポート
- **英語表記**: Data Security Posture Management > Reports
- **機能内容**: 機微データの使用状況とラベル付け、ポリシー利用状況、ユーザーとAIエージェントのリスク行動を追跡するレポート画面。高度なフィルタリングとカスタマイズ可能なビューにより、組織のコンプライアンス要件や運用優先度に合わせた粒度の分析ができる。
- **主な設定値と違い**: 主要設定: フィルター・表示ビューのカスタマイズ。態勢レポート共通の仕様（30日ローリング等）はPurview posture reportsに準拠。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。必要なレポートは保存する運用が良いと想定する（データが30日ローリングのため。Purview態勢レポートのLearn記載）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

### 102. Setup tasks

- **階層**: DSPM > Setup tasks
- **英語表記**: Data Security Posture Management > Setup tasks
- **機能内容**: セキュリティ目標とは独立して構成手順を特定・完了するためのセットアップタスク一覧画面。プレビューとして、Microsoft Sentinelデータレイクを構成しパートナーソリューション経由でGoogle Cloud Platform・Snowflake等の非Microsoftデータソースを統合するタスクを含む。
- **主な設定値と違い**: 主要設定: 各セットアップタスクの実行（監査有効化等の前提設定、Sentinelデータレイク連携によるサードパーティ取り込み設定[プレビュー]等）。
- **推奨される設定（想定）**: 未完了のセットアップタスクを先に完了させてから各機能の評価に進むのが良いと想定する（データ反映に1日程度かかり、機能がセットアップ完了を前提とするため）。実施は情報システム部門が確認と指示の上で行うのが良いと想定する。
- **備考**: サードパーティ（GCP/Snowflake/Databricks等）取り込みはプレビュー。個々のタスクの全量は今回参照した範囲では未確認。日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about>

---

## DSPM for AI (classic)

### 103. 概要

- **階層**: DSPM for AI (classic) > 概要
- **英語表記**: DSPM for AI (classic) > Overview
- **機能内容**: DSPM for AI（クラシック）のホーム画面。「開始する」セクションで前提条件（Purview監査の有効化、Purviewブラウザー拡張機能のインストール、デバイスのPurviewオンボーディング、データ検出インサイト拡張のワンクリックポリシー）を確認・実行し、推奨事項とレポートのサマリーを表示する。
- **主な設定値と違い**: 主要設定: 開始要件の実行（監査有効化・拡張機能・デバイスオンボード）、ワンクリックポリシーの有効化（サードパーティ生成AIサイト訪問と機微情報送信の検出）。ポリシー反映とデータ表示に最低24時間必要。
- **推奨される設定（想定）**: 新版DSPMへの移行を軸に据え、クラシック版は現状運用の維持に留めるのが良いと想定する（新機能はクラシック版に追加されないとMicrosoftが明記）。新規に有効化する場合も検出系のワンクリックポリシーから始めるのが良いと想定する。
- **呼び出し手順・表示条件**: 「すべてのソリューションを表示」から「DSPM for AI (classic)」を選択して開く。
- **備考**: 新版DSPMに置き換え済みで、改善はクラシック版には追加されない。ワンクリックポリシー作成には管理単位無制限の管理者が必要。利用にはEntra Compliance Administrator相当の権限が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

### 104. 推奨事項

- **階層**: DSPM for AI (classic) > 推奨事項
- **英語表記**: DSPM for AI (classic) > Recommendations
- **機能内容**: テナントに応じた推奨事項の一覧・実行画面。データリスク評価の実行、既定の機密ラベル一式の作成、ラベル付き項目のCopilot処理からの保護（DLP）、AIアプリでの危険な対話の検出（IRMのRisky AI usage）、ChatGPT Enterprise連携、AI規制対応ガイド（Compliance Manager）、ネットワーク経由のAI共有検出等の推奨を、状態管理しながら適用できる。
- **主な設定値と違い**: 主要設定: 各推奨事項の適用（対応するポリシー・評価が自動作成される）または却下。完了・却下した推奨は概要ページに表示されなくなる。
- **推奨される設定（想定）**: 自社のAI利用状況に該当する推奨（データリスク評価、機密ラベル未整備の場合の既定ラベル作成等）から適用するのが良いと想定する（Microsoftがテナント状況に応じて提示する設計のため）。適用は情報システム部門が確認と指示の上で行うのが良いと想定する。
- **備考**: 作成されるポリシーの編集は各ソリューション側で行う。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

### 105. ポリシー

- **階層**: DSPM for AI (classic) > ポリシー
- **英語表記**: DSPM for AI (classic) > Policies
- **機能内容**: ワンクリック/既定ポリシーおよび他のPurviewソリューションのAI関連ポリシーの状態を監視する画面。ポリシーの編集は対応する管理ソリューション側（例: 「DSPM for AI - Unethical behavior in Copilot」はコミュニケーションコンプライアンス）で行う。
- **主な設定値と違い**: 設定項目なし（状態表示が中心。編集は各ソリューション側で実施）。
- **推奨される設定（想定）**: 該当なし（監視画面のため）。ポリシーの実体管理は各ソリューションの画面で行う運用が良いと想定する（Learn記載の設計）。
- **備考**: 旧「Teamsチャットと Copilot 対話」の場所を含む保持ポリシーは本画面に表示されない（分割作成が必要）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

### 106. Apps and agents

- **階層**: DSPM for AI (classic) > Apps and agents
- **機能内容**: 組織で利用されたAIアプリとエージェントのダッシュボード。各エージェントがアクセスした機微データの詳細と、Purviewポリシーによる保護状況を確認し、データセキュリティリスクの特定・管理に利用する。
- **主な設定値と違い**: 設定項目なし（表示・確認が中心）。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。保護が不足するエージェントに対するポリシー追加の検討材料とするのが良いと想定する（一般的なガバナンス観点）。
- **備考**: 日本語UI名は日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

### 107. アクティビティ エクスプローラー

- **階層**: DSPM for AI (classic) > アクティビティ エクスプローラー
- **英語表記**: DSPM for AI (classic) > Activity explorer
- **機能内容**: ポリシーで収集したAI関連アクティビティの詳細を確認する画面。アクティビティ種別（AI interaction/Sensitive info types/AI website visit等）、ユーザー、日時、AIアプリのカテゴリ（Copilot experiences and agents/Enterprise AI apps/Other AI apps）、検出された機微情報の種類、参照ファイル等を表示する。権限があればプロンプトと応答の内容も閲覧できる。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作のみ）。Web queriesフィルターでWeb検索を伴うAI対話を特定可能。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。プロンプト・応答の閲覧権限は最小限の担当者に限定するのが良いと想定する（機微内容を含み得るため。Microsoftはアクティビティ別権限を定義）。
- **備考**: プロンプト・応答の閲覧には対応する権限（permissions by activities）が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

### 108. データ リスク評価

- **階層**: DSPM for AI (classic) > データ リスク評価
- **英語表記**: DSPM for AI (classic) > Data risk assessments
- **機能内容**: データの過剰共有リスクを特定・修復・監視する評価画面。利用状況上位100のSharePointサイトに対する既定評価が週次で自動実行され（有効化不要）、カスタム評価（プレビュー）も作成できる。Microsoft 365タブ（SharePoint/OneDrive）とFabricタブ（要事前設定）で結果を確認し、Identify/Protect/Monitorタブから修復アクションを実行する。
- **主な設定値と違い**: 主要設定: カスタム評価の作成（対象ユーザー・データソース・アイテムレベルスキャン）、修復アクション（ラベルによるアクセス制限、SharePoint Restricted Content Discovery、自動ラベル付けポリシー、保持ポリシー、機密ラベル適用、所有者通知、共有リンク削除）、エクスポート（Excel/CSV/JSON/TSV）、Fabric接続設定（フェデレーション資格情報推奨またはクライアントシークレット）。
- **推奨される設定（想定）**: 既定評価の週次結果を定期確認し、過剰共有項目には共有リンク削除より先にラベル・アクセス制御による是正を検討するのが良いと想定する（共有リンク削除は正当な利用も阻害し得るためLearnでも限定利用を推奨）。
- **備考**: 初回の既定評価は表示まで4日遅延。カスタム評価は48時間後に結果表示・30日で期限切れ（再実行は複製）。アイテムレベルスキャンの上限: 1拠点20万項目・SharePoint最大10サイト・OneDrive非対応。Fabricタブは事前のEntraアプリ登録とFabric Admin API設定が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

### 109. レポート

- **階層**: DSPM for AI (classic) > レポート
- **英語表記**: DSPM for AI (classic) > Reports
- **機能内容**: 既定ポリシーで収集したAI利用状況のレポート画面。「Copilot experiences and agents」「Enterprise AI apps」「Other AI apps」のカテゴリ別に、AIアプリの利用と機微情報の共有状況を可視化する。
- **主な設定値と違い**: 設定項目なし（表示・カテゴリ選択のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面のため）。
- **備考**: レポートへのデータ反映にはポリシー有効化から最低1日必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/dspm-for-ai>

---

## Data Security Posture Management (classic)

### 110. Data Security Posture Management (classic)

- **階層**: Data Security Posture Management (classic)
- **機能内容**: 旧版DSPMのダッシュボード。組織内の保護されていない機密データ資産と潜在的にリスクのあるユーザーアクティビティを迅速に特定する。処理済みデータから推奨事項を生成し、そこからDLP/Insider Risk Managementポリシーを直接作成できるほか、Security Copilotでの深掘り調査、分析トレンド/レポートの確認が可能。新版DSPMへの置き換えが進んでおり、classic版への機能追加は行われない。
- **主な設定値と違い**: 分析処理へのオプトイン（有効化するとInsider Risk Management分析とDLP分析が未有効なら自動的に有効化される。逆に両分析を有効化するとDSPMが自動有効化。初回スキャン完了まで最大3日）。推奨事項からのDLP/IRMポリシー作成、Security Copilot利用には組織のSecurity Copilot構成が必要。他にレポート表示期間等。
- **推奨される設定（想定）**: 新版のData Security Posture Managementへの移行がMicrosoftの案内どおり良いと想定する（classic版には今後の改善が追加されないとLearnに明記）。継続利用する場合は分析オプトインを有効化し、推奨事項を定期確認する運用が良いと想定する。実施対応者は情報システム部門が確認と指示の上で行う。
- **呼び出し手順・表示条件**: 左ペイン既定非表示。「すべてのソリューションを表示」から「Data Security Posture Management (classic)」を選択。
- **備考**: Microsoft 365 E5またはMicrosoft Purview Suiteライセンスが必要。Data Security Management/Data Security Viewerロールグループ等が必要で、管理単位で制限されたユーザーはアクセス不可。classic版の内部メニュー構成の網羅一覧はLearn上で未確認。日本語表記未確認（英語表記のまま表示される想定）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-get-started>

---

## データ セキュリティ調査（Data Security Investigations）

### 111. 調査

- **階層**: データ セキュリティ調査 > 調査
- **英語表記**: Data Security Investigations > Investigations
- **機能内容**: データセキュリティインシデント調査の一覧・作成・管理を行うダッシュボード。名前/説明/作成日時/最終更新日時（UTC）を列表示し、列のカスタマイズが可能。調査はDefender XDRインシデント、Insider Risk Managementケース、DSPMインサイト、フルドラフトモード（手動）の4方法で作成でき、AI分析の焦点を絞る「AIの追加コンテキスト」を設定できる。
- **主な設定値と違い**: 調査作成時: 名前（組織内で一意・必須）/説明/スコープ/AIの追加コンテキスト（自然言語、変更後はカテゴリ化・検査の再実行が必要）。DSPM連携の「プロアクティブAIインサイト」（プレビュー）トグル: オンにすると5つの固定リスクカテゴリでテナントに1つの調査が自動作成され24時間ごとに更新、オンの間はストレージ/AI分析の従量課金が継続発生。オフ（既定）は手動作成のみ。他に調査設定・アクセス許可設定等。
- **推奨される設定（想定）**: インシデント発生時に作成する運用画面のため基本は状況依存。プロアクティブAIインサイトは費用が継続発生するため、課金影響を確認の上で有効化を判断するのが良いと想定する（Learnの課金注意記載に基づく）。実施対応者は情報システム部門が確認と指示の上で行う。
- **呼び出し手順・表示条件**: 左ペイン既定非表示。「すべてのソリューションを表示」>「データ セキュリティ」>「Data Security Investigations」を選択し、左ナビの「調査」を開く（初回は従量課金・容量課金の設定が必要）。
- **備考**: 専用ライセンス不要だが従量課金（ストレージ/AI計算容量）の設定が必須。Data Security Investigations Admins未所属の場合は自分が割り当てられた調査のみ表示。プロアクティブAIインサイトはプレビューでカスタムカテゴリ・項目単位削除は非対応。XDR/IRM由来で約3,000項目超は結果が不完全になる場合あり。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-investigations-investigation>

### 112. 調査 > 検索

- **階層**: データ セキュリティ調査 > 調査 > 検索
- **英語表記**: Data Security Investigations > Investigations > Search
- **機能内容**: 調査内でインシデントに関連するMicrosoft 365コンテンツ（Exchange Online/Teams/SharePoint/OneDrive/Copilot対話/エンドポイントDLP証拠）を検索する画面。クエリビルダー・監査検索・エンドポイントDLP（プレビュー）の3方式があり、統計（Review estimates）とサンプルでクエリを調整して結果を調査スコープに追加する。
- **主な設定値と違い**: クエリビルダー: キーワード/日付/サイズ等のフィルター+AND・OR・サブグループ（KeyQL構文対応）。監査検索: 日時範囲（必須）/対象アクティビティ（ファイルアクセス・コピー・ダウンロード・ラベル変更・メール送信等10種）/ユーザー/ObjectID/キーワード。エンドポイントDLP検索: 日付範囲（必須）/ユーザー（省略時は全ユーザー）。監査検索は1ユーザー同時10件、約3,000項目超は結果が不完全になる場合あり。
- **推奨される設定（想定）**: 後段のAI分析で絞り込む前提のため、検索スコープは広めに設定して関連コンテンツの除外を防ぐのが良いと想定する（Learnの推奨記載）。大量結果は時間スライスで分割取り込みする手順がLearnに記載。
- **呼び出し手順・表示条件**: 調査を開き、上部ナビの「Summary」>Identifyページの「Search」タブから利用。
- **備考**: 監査検索はGA（監査ログ有効化とAudit Logs系ロールの要件を継承）。エンドポイントDLP証拠コレクション検索はプレビューで、DSI権限に加えInsider Risk Managementロールグループ+View-Only DLP Compliance Managementロール、証拠コレクションのMicrosoft管理ストレージ構成が必要。コンプライアンス境界が構成済みの場合は検索結果がその境界に従う。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-investigations-search>

### 113. 調査 > AI 分析

- **階層**: データ セキュリティ調査 > 調査 > AI 分析
- **英語表記**: Data Security Investigations > Investigations > AI analysis
- **機能内容**: 調査スコープに追加したデータへの生成AI分析機能。意味ベースで検索するベクター検索（関連度スコア付き）、データを自動分類するカテゴリ化（Standard/Advanced）、項目単位で深掘りする検査（Examination）を提供する。JPEG/PNG/スキャンPDFはOCRで自動的にテキスト抽出されてからベクター化される。
- **主な設定値と違い**: カテゴリ化: Standard=関連度スコアで既定13カテゴリ/AI提案/カスタムカテゴリに分類、Advanced=各カテゴリ内をさらにトピック単位に細分化（追加処理）。カテゴリは後から差分追加可能。検査: 焦点領域を選択（資格情報/リスク/軽減/個人データ/カスタム=自然言語プロンプト最大2,000文字）。選択カテゴリ数は処理時間とコンピューティングユニット費用に影響。
- **推奨される設定（想定）**: 大量データの優先度付け・トリアージにはカテゴリ化、確定したデータ集合の網羅的な項目単位分析には検査、という使い分けがLearnで推奨されている。カテゴリは必要なものに絞りコストを抑えるのが良いと想定する。
- **呼び出し手順・表示条件**: 調査内でスコープ追加後に自動ベクター化され、「Analysis」等の調査内タブから利用。
- **備考**: AI生成結果は不正確・不完全な場合がある旨の免責がLearnに明記。Search with AI（RAG対応検索）と提案検索はプレビュー。処理はAI計算容量の従量課金。カテゴリ化は全項目の網羅分析ではなく関連度上位の優先表示である点に注意。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-investigations-ai>

### 114. 調査 > 軽減アクション

- **階層**: データ セキュリティ調査 > 調査 > 軽減アクション
- **英語表記**: Data Security Investigations > Investigations > Mitigation actions
- **機能内容**: インシデント影響の低減アクションを管理する画面。軽減計画（Mitigation plan）にリスク項目を追加してステータス（In-progress/Complete）を管理・CSV出力し、パージ（削除）クエリを保存してパージキューから実行することでExchangeメールボックス/Teamsのアイテムを組織から削除できる。
- **主な設定値と違い**: パージ方式の選択: ソフトパージ=回復可能アイテムフォルダーへ移動し保持設定に基づき保持（Exchangeメールボックスアイテムのみ・復元可能）/ハードパージ=データソースから完全削除（Exchange+Teamsメッセージ・取り消し不可）。1検索あたり最大10,000項目。訴訟ホールド/eDiscoveryホールド/保持ポリシー対象アイテムは保持が優先され完全削除不可。SharePoint/OneDriveファイルはパージ非対応。
- **推奨される設定（想定）**: 既定はソフトパージとし、ハードパージは項目の特定に高い確信があり完全削除が明確に必要な場合に限定するのが良いと想定する（Learnのガイダンス）。保存済みパージクエリは実行直前に再レビューすることが推奨されている。
- **呼び出し手順・表示条件**: 調査内の「Mitigation」タブ（軽減計画/パージキュー）から利用。
- **備考**: パージ実行にはData Security Investigation AdminまたはData Security Investigation Investigatorロールグループが必要。パージ処理量に応じた従量課金（コンピューティングユニット）。パージしてもDSI内のスコープコピーは残るため、完全に消すには調査自体の削除が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-investigations-mitigation-actions>

---

## 情報バリア（Information Barriers）

### 115. 概要

- **階層**: 情報バリア > 概要
- **英語表記**: Information Barriers > Overview
- **機能内容**: 情報バリア（IB）ソリューションのトップページ。IBはMicrosoft Teams/SharePoint/OneDriveにおけるグループ・ユーザー間の双方向のコミュニケーションとコラボレーションを制限するソリューションで、概要ページから構成状況の確認とセグメント/ポリシー/ポリシー適用の各画面への導線を提供する。Exchangeメールの通信制限には非対応。
- **主な設定値と違い**: 設定項目なし（表示のみ）。
- **推奨される設定（想定）**: 該当なし。
- **備考**: E5等のIB対応ライセンスと、Compliance Administrator/IB Compliance Management等のロールが必要。IBモード（Legacy/SingleSegment/MultiSegment）により機能差あり（Legacyは250セグメント・1ユーザー1セグメント等）。Overviewタブに表示される画面要素の詳細はLearn上で未確認。ソリューションの配置はLearn上「リスクとコンプライアンス」セクション配下と記載。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/information-barriers>

### 116. セグメント

- **階層**: 情報バリア > セグメント
- **英語表記**: Information Barriers > Segments
- **機能内容**: IBポリシーの適用単位となるセグメントを定義する画面。Microsoft Entra ID/Exchange Onlineのユーザー属性（Department、MemberOf等）を条件に「New segment」からセグメントを作成する（名前→ユーザーグループフィルター→確認の順）。
- **主な設定値と違い**: セグメント名（作成後は変更不可）。ユーザーグループフィルター: 属性を選択し「Equal/Not equal」+値で条件を定義、条件・属性の複数追加可。上限: 非Legacyモードで組織あたり5,000セグメント・1ユーザー最大10セグメント、Legacyモードは250セグメント・1ユーザー1セグメント。
- **推奨される設定（想定）**: 事前にディレクトリの属性値を整備し、IBポリシー対象ユーザーが必ずいずれかのセグメントに属するように設計するのが良いと想定する（Learnの前提条件記載）。1セグメントに適用できるポリシーは1つのため、ポリシー設計と対で計画する。
- **備考**: 前提としてTeamsのスコープ付きディレクトリ検索の有効化（有効化後24時間待機）と監査ログ有効化が必要。グループはMicrosoft 365グループのみサポート（配布リスト/セキュリティグループは非IBグループ扱い）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/information-barriers-policies>

### 117. ポリシー

- **階層**: 情報バリア > ポリシー
- **英語表記**: Information Barriers > Policies
- **機能内容**: IBポリシーの作成・管理画面。割り当てセグメント（1つのみ選択可）に対し、対象セグメントとの通信・コラボレーションを「Blocked（ブロック）」または「Allowed（許可）」とするポリシーを定義し、ポリシー状態（アクティブ/非アクティブ）を設定する。
- **主な設定値と違い**: ポリシー種別: Blocked=指定セグメントとの通信を禁止/Allowed=指定セグメントとのみ通信を許可（作成後にAllowed/Blockedは変更不可。変更するには削除して再作成）。対象セグメントは複数指定可。双方向の制限には方向ごとに2ポリシーが必要。ポリシー状態トグル（定義中は非アクティブのままにし、適用準備後にアクティブ化）。1セグメントに複数ポリシーを割り当てないこと。
- **推奨される設定（想定）**: ユーザー体験の一貫性の観点から、多くのシナリオでBlockedポリシーの使用がLearnで推奨されている（Tip記載）。内部規程・法令要件を満たす最小限のポリシー数とするのが良いと想定する。
- **備考**: LegacyモードではAllowポリシーで非IBユーザー・グループがIB対象ユーザーから不可視になる等の挙動差あり（SingleSegment/MultiSegmentモードでは可視）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/information-barriers-policies>

### 118. Policy application

- **階層**: 情報バリア > Policy application
- **英語表記**: Information Barriers > Policy application
- **機能内容**: 定義済みのIBポリシーを組織に一括適用する画面。「Apply all policies」で組織内の全IBポリシーの適用を開始し、適用状況を確認する。ポリシーはアクティブ化して適用するまで効力を持たない。
- **主な設定値と違い**: 設定項目なし（適用の実行と状況確認のみ）。
- **推奨される設定（想定）**: 全ポリシーの定義とアクティブ化が完了してからまとめて適用する手順が良いと想定する（Learnの構成手順）。適用開始まで約30分、処理速度は毎時約5,000ユーザーである点を考慮して計画する。
- **備考**: 日本語表記未確認。適用状況の詳細はPowerShell（Get-InformationBarrierPoliciesApplicationStatus等）でも確認可能。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/information-barriers-policies>

---

## 特権アクセス管理（Privileged Access Management）

### 119. 特権アクセス管理

- **階層**: 特権アクセス管理
- **英語表記**: Privileged Access Management
- **機能内容**: Microsoft 365の特権管理タスク（現状はExchange Online管理タスク）に対するジャストインタイムアクセス制御。常設の管理者権限をなくし（ゼロスタンディング特権）、タスク単位でスコープ・時間制限付きの承認ワークフローを経てから昇格タスクを実行させる。承認要求の管理と機能の有効化・ポリシー構成を行う。
- **主な設定値と違い**: 特権アクセスポリシー（組織あたり最大30、タスク単位で定義、承認タイプは手動承認/自動承認）、承認者グループの指定、機能の有効化設定。Entra PIM（ロール単位）と補完関係にあり、PAMはタスク単位で制御する。
- **推奨される設定（想定）**: 常設管理者権限を減らす観点から、Entra PIMと併用しつつ重要タスクには手動承認を要求する構成が良いと想定する（Microsoftの多層防御ガイダンス）。実施対応者は情報システム部門が確認と指示の上で行う。
- **呼び出し手順・表示条件**: 左ペイン既定非表示。「すべてのソリューションを表示」から選択。なおLearn上の構成手順はMicrosoft 365管理センター（設定>組織設定>セキュリティとプライバシー>特権アクセス）またはExchange Online PowerShell経由の記載。
- **備考**: E5または対応アドオンライセンスが必要。管理にはGlobal Adminロールが必要（M365管理センターでの要求・承認にはExchange Administratorロール）。Purviewポータル内の内部メニュー詳細はLearn上に網羅一覧なし=未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/privileged-access-management>

---

## 監査（Audit）

### 120. 検索

- **階層**: 監査 > 検索
- **英語表記**: Audit > Search
- **機能内容**: 統合監査ログの検索ジョブを作成・管理する画面。日時範囲・アクティビティ・ユーザー等の条件で検索ジョブを実行し、ジョブはバックグラウンドで継続実行（ブラウザーを閉じても可）、完了ジョブは30日間保持される。詳細ダッシュボードで結果のフィルター・並べ替え・CSVエクスポートが可能。
- **主な設定値と違い**: 検索条件: 日時範囲（既定=直近7日、最大180日/UTC）、キーワード（共通スキーマの索引対象のみ）、管理単位、アクティビティ（フレンドリ名/操作名。操作名は完全一致入力）、レコードの種類、検索名、ユーザー（空欄=全ユーザー）、ファイル・フォルダー・サイト、ワークロード。同時実行は1ユーザー10ジョブ（未フィルター検索は1件）。エクスポートはAudit (Standard)最大5万行/Audit (Premium)最大100万行。
- **推奨される設定（想定）**: 監査ログ検索は既定で有効（UnifiedAuditLogIngestionEnabled=True）であり、無効化しない運用が良いと想定する（既定値・ガバナンス観点）。閲覧専用の担当者にはView-Only Audit Logsロールを割り当てる最小権限運用が良いと想定する。
- **備考**: 検索にはAudit LogsまたはView-Only Audit Logsロールが必要。ログ保持はStandard 180日/E5系（E5・Purview Suite・eDiscovery and Auditアドオン）1年。イベントの検索反映は主要サービスで通常60〜90分以降、大規模テナントの広範囲検索は完了まで最大48時間。管理単位で制限された管理者はスコープ内のユーザー生成ログのみ検索可。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/audit-search>

### 121. ポリシー

- **階層**: 監査 > ポリシー
- **英語表記**: Audit > Policies
- **機能内容**: 監査ログ保持ポリシー（Audit Premium機能）の作成・管理ダッシュボード。レコードの種類/アクティビティ/ユーザー別に監査ログの保持期間を指定し、優先度で複数ポリシーの適用順を制御する。既定ポリシー（変更不可・ダッシュボード非表示）はE5系ユーザーのExchange/SharePoint/OneDrive/Entra IDレコードを1年保持し、その他は180日保持。
- **主な設定値と違い**: ポリシー名（作成後変更不可）/説明/ユーザー（空欄=全ユーザー）/レコードの種類（単一選択時のみアクティビティ個別指定可、複数選択時は全アクティビティ）/期間（7日・30日・6か月・9か月・1年・3年・5年・7年。10年保持アドオンで10年も選択可）/優先度（1〜10000、小さいほど高優先）。組織あたり最大50ポリシー。カスタムポリシーは既定ポリシーより常に優先。
- **推奨される設定（想定）**: 規制・内部統制要件に応じ、重要ワークロードの保持を1年（必要に応じアドオンで最長10年）とする設計が良いと想定する。E5系以外のユーザーのログは180日保持である点を考慮する（既定値）。実施対応者は情報システム部門が確認と指示の上で行う。
- **備考**: 作成・変更にはOrganization Configurationロールが必要。7日/30日の期間指定はE5サブスクリプション必須、3/5/7年と10年は10-Year Audit Log Retentionアドオン必須。PowerShellで作成したポリシー（UI非対応のレコード種類等を含む場合）はポータルで編集不可（表示・削除のみ）。ポリシー削除の反映まで最大30分。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/audit-log-retention-policies>

---

## コミュニケーション コンプライアンス（Communication Compliance）

### 122. 概要

- **階層**: コミュニケーション コンプライアンス > 概要
- **英語表記**: Communication Compliance > Overview
- **機能内容**: 推奨アクション（権限割当、検出対象ユーザーの配布グループ作成、最初のポリシー作成、アラートのレビュー、レポート確認等）を表示し、初期セットアップと展開をガイドするページ。各アクションには必須/推奨/任意の区分と推定所要時間が表示され、構成済みのものは完了としてマークされる。
- **主な設定値と違い**: 設定項目なし（推奨アクションの実施・完了マーク操作のみ）。
- **推奨される設定（想定）**: 初期導入時は推奨アクションの手順に沿って権限→監査ログ→グループ→ポリシーの順に構成するのが良いと想定する（Learnのセットアップ手順）。
- **備考**: プライバシーバイデザイン設計で、ユーザー名は既定で仮名化。日本語UIでは「通信コンプライアンス」表記の版もあり。非Microsoft 365 AIデータ（Fabric/Security Copilot/Copilot Studio等）の検出には従量課金の有効化が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/communication-compliance-configure>

### 123. ポリシー

- **階層**: コミュニケーション コンプライアンス > ポリシー
- **英語表記**: Communication Compliance > Policies
- **機能内容**: 通信検出ポリシーの作成・管理画面。テンプレート（不適切なテキスト/画像/コンテンツ、利益相反、Copilot対話、金融規制コンプライアンス、機密情報の7種）またはカスタムポリシーで、対象ユーザー・レビュー担当者・検出場所（Exchange/Teams/Viva Engage/生成AIチャネル/サードパーティコネクタ）・条件・レビュー率を構成する。
- **主な設定値と違い**: 主要設定: 対象ユーザー（全ユーザー/選択ユーザー/アダプティブスコープ）、通信方向（受信/送信/内部）、条件（トレーニング可能な分類子・機密情報の種類・キーワード辞書等。新規ポリシーは条件ビルダーでAND/OR/NOT複合条件可）、レビュー率（テンプレートにより10%または100%。全件レビューは100%に設定）、OCRによる画像内テキスト抽出チェックボックス、メールブラストフィルター（新規ポリシーで既定オン）。条件テスト（プレビュー）で分類子/SIT条件を作成前に検証可。他にIRM連携インジケーター等。
- **推奨される設定（想定）**: 最も広い保護として対象は「全ユーザー」がLearnで推奨表記。新規作成はテンプレート起点+条件ビルダーの利用が良いと想定する（Learn推奨）。誤検知低減のためメールブラストフィルターは有効のままが良いと想定する（既定値）。
- **備考**: ポリシー名は作成後変更不可。PowerShellでのポリシー作成・管理は不可。非Microsoft 365 AIデータの検出には従量課金の有効化が必要（Microsoft 365 Copilotデータは追加課金なし）。ポリシーごとのスコープメールボックスは100GB/100万メッセージ上限。管理単位スコープのロールではテンプレートからの作成不可（カスタムのみ）。レビュー担当者はExchange Onlineメールボックス必須。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/communication-compliance-policies>

### 124. アラート

- **階層**: コミュニケーション コンプライアンス > アラート
- **英語表記**: Communication Compliance > Alerts
- **機能内容**: ポリシー一致で生成されたアラートを確認し、調査・修復を行う画面。ポリシー別に保留中（Pending）/解決済み（Resolved）タブでメッセージ本文・添付・ユーザーアクティビティ履歴等を確認し、修復アクションを実行する。Copilot in Microsoft Purviewによる長文メッセージの要約にも対応。
- **主な設定値と違い**: 修復アクション: 解決（誤分類マーク可）/ユーザーへの通知（通知テンプレート利用）/タグ付け（準拠・非準拠・疑わしい・カスタムタグ）/別レビュー担当者へのエスカレート/調査のためのエスカレート（eDiscoveryケース作成）/Power Automateフロー実行/解決取り消し（Unresolve）等。アラートポリシーの既定トリガー値はしきい値4アクティビティ・ウィンドウ60分で、「アラートポリシー」ページから変更可。
- **推奨される設定（想定）**: 運用画面のため基本は状況依存。アラート量が多い場合はLearnの「アラート管理のベストプラクティス」に沿ってしきい値・条件を調整するのが良いと想定する。
- **備考**: 閲覧・対応にはCommunication Compliance Analysts/Investigatorsロールグループ、および該当ポリシーのレビュー担当者指定が必要。メールのポリシー処理反映まで約24時間、Teams/Viva Engage/サードパーティは約48時間。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/communication-compliance-investigate-remediate>

### 125. レポート

- **階層**: コミュニケーション コンプライアンス > レポート
- **英語表記**: Communication Compliance > Reports
- **機能内容**: 全レポートの中央ダッシュボード。ウィジェット（最近のポリシー一致/ポリシー別解決済み項目/一致最多ポリシー/一致最多ユーザー/エスカレーション）と詳細レポート（ポリシー設定と状態、ポリシー別・場所別・ユーザー別の項目とアクション、場所別の機密情報の種類（プレビュー）、メールブラスト送信者）を表示・エクスポートできる。
- **主な設定値と違い**: 詳細レポートのフィルター・グループ化・並べ替え・CSVエクスポート（ファイルサイズ最大3MB。ウィジェットはエクスポート不可）。メッセージ詳細レポート: 対象ユーザー（全員/選択）/頻度（1回・毎日・毎週・毎月）/期間/送付先レビュー担当者を指定してスケジュール作成可（ポリシーごと最大5スケジュール）。
- **推奨される設定（想定）**: 該当なし（閲覧・エクスポート画面）。
- **備考**: 閲覧にはCommunication Compliance Viewersロールグループが必要。管理単位（admin units）のスコープはレポートには適用されず組織全体分が表示される。日時はUTC表記。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/communication-compliance-reports-audits>

### 126. 通知テンプレート

- **階層**: コミュニケーション コンプライアンス > 通知テンプレート
- **英語表記**: Communication Compliance > Notice templates
- **機能内容**: ポリシーアラートへの対応としてユーザーに送るリマインダー通知のテンプレートを作成・管理する画面。作成したテンプレートは修復アクション「通知」で利用され、送信前に各フィールドを編集できる。
- **主な設定値と違い**: テンプレート名（必須）/送信元（必須）/CcおよびBcc（任意）/件名（必須）/メッセージ本文（必須）。
- **推奨される設定（想定）**: Communication Complianceポリシーごとにカスタマイズした通知テンプレートを作成することがLearnで推奨されている。通知運用を行う場合は最低1つ作成しておくのが良いと想定する。
- **呼び出し手順・表示条件**: 左ペインではなく、画面右上の「設定」>「Communication Compliance」>「通知テンプレート」タブから「Create notice template」で作成。
- **備考**: 同じ設定画面の「プライバシー」タブでユーザー名の仮名化表示を構成可能。メッセージ本文の書式（HTML可否）はLearn上で未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/communication-compliance-configure>

---

## コンプライアンス マネージャー（Compliance Manager）

### 127. 概要

- **階層**: コンプライアンス マネージャー > 概要
- **英語表記**: Compliance Manager > Overview
- **機能内容**: コンプライアンス スコアをページ上部に表示し、主要な改善のための処置、スコアに影響するソリューション、カテゴリ別/評価別のスコア内訳を一覧するダッシュボード。初回スコアはMicrosoft 365データ保護ベースライン評価に基づいて算出される。フィルター適用でスコアと表示内容を規制・ソリューション等の条件に絞り込める。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作のみ）。フィルターは規制/ソリューション/アクション種別/評価グループ/カテゴリで適用でき、サインアウト後も保持される。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **備考**: アクセスにはCompliance Manager Reader以上またはEntraのグローバル閲覧者等のロールが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-setup>

### 128. 改善のための処置

- **階層**: コンプライアンス マネージャー > 改善のための処置
- **英語表記**: Compliance Manager > Improvement actions
- **機能内容**: 組織側が管理する改善のための処置を一覧する画面。各処置の詳細ページで実装ガイダンスの確認、所有者の割り当て、実装状態・テスト状態の更新、証拠（ファイル/リンク）の保管、テスト履歴や全処置のExcelエクスポートができる。多くの処置は自動テスト・監視に対応する。
- **主な設定値と違い**: 主要設定＝テストの種類（手動/自動。自動テスト対象は既定でオン、Defender for Cloud経由の処置は変更不可）、実装状態（未実装/実装済み/代替実装/計画済み/対象外）、テスト状態（合格/失敗（低・中・高リスク）/対象外 他）、所有者割り当て、証拠の追加・削除、処置更新の受け入れ（Accept update）等。
- **推奨される設定（想定）**: 自動テストは既定のオンを維持し、処置の更新通知は内容を確認の上で受け入れるのが良いと想定する（Microsoftは最新ガイダンス反映のため更新の受け入れを推奨）。
- **備考**: 処置割り当て時の通知メールはGCC High/DoDでは送信されない。合格/失敗/対象外になった処置の証拠は削除不可。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-improvement-actions>

### 129. ソリューション

- **階層**: コンプライアンス マネージャー > ソリューション
- **英語表記**: Compliance Manager > Solutions
- **機能内容**: ソリューション別に獲得ポイント/獲得可能ポイントとスコア寄与、残りの改善処置数を表示する画面。どのソリューションに改善余地が集中しているかを把握し、「開く」から該当ソリューションの管理画面へ直接移動できる。
- **主な設定値と違い**: 設定項目なし（表示・フィルター・ソリューションを開く操作のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-setup>

### 130. 評価

- **階層**: コンプライアンス マネージャー > 評価
- **英語表記**: Compliance Manager > Assessments
- **機能内容**: 規制テンプレートに基づく評価の一覧・作成・管理画面。1つの評価でMicrosoft 365/Azure/AWS/GCP等の複数サービスを対象化でき、詳細ページでコントロールと改善処置の進捗をサービス別に追跡する。既定でデータ保護ベースライン評価が全サブスクリプション レベルに含まれる。
- **主な設定値と違い**: 評価作成ウィザード＝規制の選択/評価名（テナント内で一意）/グループ（既存または新規作成。既存グループからの実装・テストデータのコピー可）/対象サービスとサブスクリプション（既定で全選択）。その他＝評価単位のユーザーアクセス管理（Reader/Assessor/Contributor）、評価の編集・削除、Excelレポートのエクスポート、評価更新の受け入れ。
- **推奨される設定（想定）**: グループ化戦略を事前に計画し、評価単位のロール付与で最小権限のアクセスにするのが良いと想定する（Microsoftは最小権限ロールの利用を推奨）。
- **備考**: 利用可能な規制はライセンス契約に依存し、Premium評価は追加ライセンスまたは試用版（最大25テンプレート・90日）が必要。評価の作成にはCompliance Manager Administration/Assessor等のロールが必要。評価の削除は復元不可で、グループは削除不可。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-assessments>

### 131. 規制

- **階層**: コンプライアンス マネージャー > 規制
- **英語表記**: Compliance Manager > Regulations
- **機能内容**: 360超の規制テンプレートを一覧する画面。テンプレートを基に評価を作成でき、ページ上部のカウンターで無償/購入済み規制ライセンスの使用数を確認する。規制単位でユーザーアクセスを付与することも可能。
- **主な設定値と違い**: 主要操作＝規制詳細の表示、評価の作成、ユーザーアクセス管理（Reader/Assessor/Contributor）、カスタム規制テンプレートの作成。プレミアム規制は購入（アクティブ化から1年有効・自動更新）またはトライアルで利用。規制はアクティブ（評価で使用中）/非アクティブの状態を持つ。
- **推奨される設定（想定）**: ライセンス カウンターが上限超過（例: 5/2）にならないよう使用状況を定期確認するのが良いと想定する（超過時は追加購入が必要になるため）。
- **備考**: 既定で使用可能な規制はライセンス契約に依存。データ保護ベースラインは全サブスクリプションで利用可。プレミアムAIテンプレート（EU AI Act等）の使用は購入済みプレミアム ライセンス枠を消費。同一規制ファミリのテンプレートは1テンプレートとしてカウント。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-regulations>

### 132. アラート

- **階層**: コンプライアンス マネージャー > アラート
- **英語表記**: Compliance Manager > Alerts
- **機能内容**: アラート ポリシーが生成したアラートの一覧画面。重要度・トリガーとなったイベント（スコア変更等）・検出日を表示し、フライアウトでイベント ログを確認できる。担当者への割り当て、関係ユーザーへのメール送信、状態変更が可能。
- **主な設定値と違い**: 主要操作＝アラート状態の変更（アクティブ〔既定〕/調査中/解決済み/無視）、担当ユーザーへの割り当て、フィルター（イベント種別/重要度/状態/割り当て先/検出日/ポリシー名）。
- **推奨される設定（想定）**: 生成されたアラートは状態を更新して対応履歴を残すのが良いと想定する（一般的な運用ガバナンス観点）。
- **備考**: 閲覧にはEntra IDのSecurity readerロールが必要。1分以内に発生した同一ポリシー条件のイベントは既存アラートに集約される（アラート集約）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-alert-policies>

### 133. ポリシー

- **階層**: コンプライアンス マネージャー > ポリシー
- **英語表記**: Compliance Manager > Policies
- **機能内容**: 改善のための処置の変更を検知してアラートを生成するアラート ポリシーの一覧・作成・管理画面。条件（スコア変更/割り当て変更/実装状態変更/テスト状態変更/証拠変更）と重要度・通知先・通知頻度を定義する。
- **主な設定値と違い**: ポリシー作成＝名前と説明/条件（5種から複数選択）/重要度（低・中・高）/通知頻度（毎回、または3件以上の一致件数＋時間枠のしきい値）/受信者（作成者が既定）。作成後は有効化/無効化・編集（名前以外）・削除が可能。既定の「スコア変更ポリシー」（60分集約・重要度中・グローバル管理者宛）は大半の設定が編集不可かつ削除不可で、受信者の追加のみ可能。
- **推奨される設定（想定）**: 既定のスコア変更ポリシーに情報システム部門の担当者を受信者として追加するのが良いと想定する（Microsoftが受信者追加を推奨）。
- **備考**: ポリシーの作成/更新にはEntraのCompliance Administrator/Security Administrator等が必要（Compliance Manager Readerは不可）。ポリシー作成・更新の反映まで最大24時間。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-alert-policies>

### 134. レポート

- **階層**: コンプライアンス マネージャー > レポート
- **英語表記**: Compliance Manager > Reports
- **機能内容**: 過去7日間のコンプライアンス マネージャーの活動履歴とスコア推移を表示するレポート画面。詳細履歴レポートでは過去1か月にスコア変動のあった改善処置を一覧し、日付範囲フィルターで最長6か月前まで遡ってデータを参照できる。
- **主な設定値と違い**: 設定項目なし（表示・フィルター〔日付範囲・規制・クラウド サービス〕操作のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **備考**: 処置の変更がレポートに反映されるまで約24時間かかる。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-setup>

### 135. Compliance Manager 設定 > テスト ソース

- **階層**: コンプライアンス マネージャー > Compliance Manager 設定 > テスト ソース
- **英語表記**: Compliance Manager > Compliance Manager settings > Testing source
- **機能内容**: 改善のための処置の自動テストを制御する設定画面。自動テスト対象の処置について、全処置でオン/全処置でオフ/処置単位でオンの3方式から選択する。自動テストは組み込み・Secure Score・Defender for Cloud等の信号を利用する。
- **主な設定値と違い**: 「すべての処置で自動テストをオン」（初回利用時の既定）/「すべての処置でオフ」/「処置単位でオン」（対象一覧は既定で全チェック、除外したい処置のチェックを外す）。自組織でテストデータや証拠を投入済みの処置は自動テストが自動的にオフになる。Defender for Cloud経由の処置はテスト ソースを変更不可。
- **推奨される設定（想定）**: 既定どおり自動テストをオンのまま運用するのが良いと想定する（既定値であり、スコアの継続的な自動評価が得られるため）。
- **呼び出し手順・表示条件**: コンプライアンス マネージャーのページ右上「Compliance Manager settings」、またはポータル上部の設定アイコン >「Compliance Manager」>「テスト ソース」。
- **備考**: 設定変更はCompliance Manager Administratorまたはグローバル管理者のみ可能で、変更は監査ログに記録される。初回のデータ収集とスコア反映に約7日かかる。Priva信号の検出はプレビュー。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-setup>

### 136. Compliance Manager 設定 > ユーザー履歴の管理

- **階層**: コンプライアンス マネージャー > Compliance Manager 設定 > ユーザー履歴の管理
- **英語表記**: Compliance Manager > Compliance Manager settings > Manage user history
- **機能内容**: 改善のための処置に関与したユーザーの履歴データを管理する画面。処置に割り当てられたユーザーをメールアドレスで一覧し、ユーザー別レポートの出力、処置の一括再割り当て、履歴の削除ができる。
- **主な設定値と違い**: ユーザーごとの「選択」メニュー＝レポートのエクスポート（割り当て中の処置と証拠の一覧をExcel出力）/改善処置の再割り当て（別ユーザーへ一括移管）/履歴の削除（処置の所有者・氏名表示を除去。完全削除で取り消し不可）。
- **推奨される設定（想定）**: 退職・異動時は履歴削除より先に処置の再割り当てを行うのが良いと想定する（削除は恒久的で、処置が所有者未割り当てになるため）。
- **呼び出し手順・表示条件**: コンプライアンス マネージャーのページ右上「Compliance Manager settings」>「ユーザー履歴の管理」。
- **備考**: 設定はCompliance Manager Administrator/グローバル管理者のみアクセス可能。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-setup>

### 137. Compliance Manager 設定 > ユーザー アクセス

- **階層**: コンプライアンス マネージャー > Compliance Manager 設定 > ユーザー アクセス
- **英語表記**: Compliance Manager > Compliance Manager settings > User access
- **機能内容**: 評価または規制へのアクセス ロールを持つ全ユーザーを一覧・編集する画面。評価単位/規制単位のロール（Reader/Assessor/Contributor）の追加・削除を一括で行える。
- **主な設定値と違い**: 「評価ロールの編集」/「規制ロールの編集」＝アクセス許可の追加または削除（ロールのタブ毎に対象の評価/規制を選択）。変更は監査ログに記録される。
- **推奨される設定（想定）**: 規制単位の付与は当該規制で作成される将来の評価にも及ぶため、付与範囲を確認した上で設定するのが良いと想定する（最小権限の観点）。
- **呼び出し手順・表示条件**: コンプライアンス マネージャーのページ右上「Compliance Manager settings」>「ユーザー アクセス」。
- **備考**: Entra ID側でロールを付与された管理者（グローバル管理者、Compliance Administrator等）はこの一覧に表示されない。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-setup>

### 138. Compliance Manager 設定 > コネクタ

- **階層**: コンプライアンス マネージャー > Compliance Manager 設定 > コネクタ
- **英語表記**: Compliance Manager > Compliance Manager settings > Connectors
- **機能内容**: Salesforce・Zoom・Corporate Sustainability等の非Microsoftサービスを評価対象に組み込むためのCompliance Manager専用コネクタのアクティブ化・管理画面。アクティブ化後は評価作成時に対象サービスとして選択でき、24時間毎に信号が更新されて処置のテスト状態に反映される。
- **主な設定値と違い**: コネクタのアクティブ化（利用規約への同意、一意のコネクタ名、サービスの資格情報入力と接続検証）、コネクタの編集（名前・資格情報）。同一サービスの複数アカウント（本番/開発等）はサービス インスタンスとして個別にアクティブ化が必要。削除は左ペインの「データ コネクタ」から行う。
- **推奨される設定（想定）**: アカウントを識別できるコネクタ名（例: Salesforce Prod）を付けるのが良いと想定する（Microsoftの設定ガイダンスに沿うため）。
- **呼び出し手順・表示条件**: ポータル上部の設定アイコン >「Compliance Manager」>「コネクタ」。
- **備考**: 左ペインの「データ コネクタ」とは別物で、Compliance Managerとは非互換。設定にはData Connector Administratorまたはグローバル管理者ロールが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/compliance-manager-connectors>

---

## データ ライフサイクル管理（Data Lifecycle Management）

### 139. 概要

- **階層**: データ ライフサイクル管理 > 概要
- **英語表記**: Data Lifecycle Management > Overview
- **機能内容**: データ ライフサイクル管理の入口となるページ。保持ポリシーと保持ラベルにより「必要なコンテンツの保持」と「不要なコンテンツの削除」を管理するソリューションで、Exchange/SharePoint/OneDrive/Teams/Viva Engageを対象とする。
- **主な設定値と違い**: 設定項目なし（表示のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **備考**: ポータル上のOverviewタブに表示される具体的な項目の詳細はLearnで確認できず未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-lifecycle-management>

### 140. ポリシー > 保持ポリシー

- **階層**: データ ライフサイクル管理 > ポリシー > 保持ポリシー
- **英語表記**: Data Lifecycle Management > Policies > Retention policies
- **機能内容**: Exchangeメールボックス/SharePointサイト/OneDrive/Microsoft 365グループ/Teams/Viva Engage/Copilot・AIアプリ等のコンテナー単位で保持・削除設定を一括適用する保持ポリシーの一覧・作成画面。保持のみ/保持後削除/削除のみを構成できる。
- **主な設定値と違い**: 主要設定＝スコープ種別（アダプティブ/静的。作成後変更不可）、対象の場所（静的ポリシーではTeams/Viva Engageの場所を選ぶと他の場所と併用不可）、場所全体への適用（既定）または包含/除外の指定、保持期間と起点、保持・削除動作。管理単位は現状「フル ディレクトリ」固定。保持設定は保持期間以外は作成後変更不可。
- **推奨される設定（想定）**: コンテナー全体には静的ポリシーによる場所全体適用を基本とし、項目単位の例外は保持ラベルで扱うのが良いと想定する（コンテナー継承で効率的に統制できるため。部門別要件が多い場合はアダプティブ スコープの利用が考えられ、状況依存）。
- **備考**: Teams通話ログ用の保持ポリシー（2026年4月末以降）はPowerShell（New-AppRetentionCompliancePolicy等）でのみ作成・変更でき、ポータルでは読み取り専用表示。ポリシーの適用完了まで最大7日。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/create-retention-policies>

### 141. ポリシー > ラベル ポリシー

- **階層**: データ ライフサイクル管理 > ポリシー > ラベル ポリシー
- **英語表記**: Data Lifecycle Management > Policies > Label policies
- **機能内容**: 作成済みの保持ラベルをユーザーが適用できるように発行するラベル ポリシーの一覧・作成画面。発行ポリシーによりOutlook/SharePoint/OneDrive/Teams接続サイト等でユーザーが手動適用でき、既定ラベルとしての適用も可能になる。
- **主な設定値と違い**: 発行＝対象ラベルの選択、スコープ（アダプティブ/静的）、場所（Exchange/SharePoint/OneDrive/Microsoft 365グループ）。ポリシー名は保存後変更不可。Preservation Lockによるポリシー変更禁止も設定可能。
- **推奨される設定（想定）**: まず発行（手動適用）から開始し、要件が明確な範囲で自動適用を検討するのが良いと想定する（誤適用リスクを抑える一般的なガバナンス観点）。
- **備考**: 発行後ユーザーに表示されるまでSharePoint/OneDriveは通常1日（最大7日）、Exchangeは最大7日で、メールボックスに10MB以上のデータが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/create-apply-retention-labels>

### 142. 保持ラベル

- **階層**: データ ライフサイクル管理 > 保持ラベル
- **英語表記**: Data Lifecycle Management > Retention labels
- **機能内容**: アイテム（ドキュメント/メール）単位で保持・削除の例外を実現する保持ラベルの一覧・作成画面。保持ポリシーより長い保持期間や異なる削除期間を特定アイテムに適用する用途で使用する。
- **主な設定値と違い**: ラベル作成＝名前（保存後変更不可。ダブルクォーテーション不可）、保持期間と起点、保持期間終了時の動作。作成後に「今はラベルを保存」/発行/自動適用を選択。作成済みラベルは説明と保持期間等の一部のみ編集可能。
- **推奨される設定（想定）**: レコード宣言・イベントベース保持・廃棄レビューが必要な高価値アイテムには、データ ライフサイクル管理ではなくレコード管理のファイル プランでラベルを作成するのが良いと想定する（Microsoftの使い分けガイダンスに沿うため）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/create-retention-labels-data-lifecycle-management>

### 143. Exchange (レガシ)

- **階層**: データ ライフサイクル管理 > Exchange (レガシ)
- **英語表記**: Data Lifecycle Management > Exchange (legacy)
- **機能内容**: Exchangeの従来型コンプライアンス機能であるMRM（メッセージング レコード管理）の保持ポリシー・保持タグ、ジャーナル ルールを管理する画面。新しいExchange管理センターには引き継がれていないレガシ機能で、Microsoft 365保持ポリシー/保持ラベルと並行して動作する。
- **主な設定値と違い**: 保持タグの作成（既定ポリシータグ〔DPT〕/フォルダー別の保持ポリシータグ〔RPT〕/ユーザーが適用する個人タグ）と保持ポリシーへの割り当て。既定のMRMポリシーは全メールボックスに自動割り当てされ、2年経過アイテムのアーカイブ移動等を行う。
- **推奨される設定（想定）**: 新規の保持・削除要件にはMRMでなくMicrosoft 365の保持ポリシー/保持ラベルを使うのが良いと想定する（Microsoftが新機能の利用を推奨。ただしアーカイブ メールボックスへの移動は引き続きMRMを使用）。
- **参考URL**: <https://learn.microsoft.com/en-us/exchange/security-and-compliance/messaging-records-management/messaging-records-management>

### 144. インポート

- **階層**: データ ライフサイクル管理 > インポート
- **英語表記**: Data Lifecycle Management > Import
- **機能内容**: 組織のPSTファイルをExchange Onlineメールボックスへ一括インポートする画面。ネットワーク アップロード（無料）とドライブ発送（有償・EA契約のみ）の2方式があり、インポート ジョブ作成後にフィルター（Intelligent Import）でインポートするデータを絞り込める。
- **主な設定値と違い**: 主要設定＝インポート ジョブの作成（方式の選択、AzCopy/WAImportExportツールとアクセス キーの取得、マッピングCSVの指定、対象＝プライマリ/アーカイブ/非アクティブ メールボックス）、インポート前のデータ フィルター（アイテムの経過期間・メッセージ種別等）。
- **推奨される設定（想定）**: 継続的または中小規模のインポートにはネットワーク アップロードが良いと想定する（無料で、Microsoftの比較表でも継続的インポート向けとされているため）。
- **備考**: Exchange OnlineのMailbox Import Exportロール（既定でどのロール グループにも未割り当て）とMail Recipientsロールが必要。150MB超のアイテムはスキップされる。インポート後は対象メールボックスの保持ホールドが無期限で有効化されるため解除の計画が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/pst-import-overview>

### 145. アーカイブ

- **階層**: データ ライフサイクル管理 > アーカイブ
- **英語表記**: Data Lifecycle Management > Archive
- **機能内容**: ユーザーのアーカイブ メールボックス（In-Place Archiving）の有効化/無効化を管理する画面。有効化するとプライマリとは別に最大100GBの追加保存域が作成され、コンテンツ検索・保持・訴訟ホールドの対象にも含まれる。
- **主な設定値と違い**: アーカイブ メールボックスの有効化/無効化。既定のMRMポリシーにより2年超のアイテムがアーカイブへ、14日超の回復可能アイテムがアーカイブ側の回復可能アイテムへ自動移動（保持タグでカスタマイズ可）。しきい値ベースの自動アーカイブは既定でクォータの96%超過時に発動し、100に設定するとテナントで無効。100GB超が必要な場合は自動拡張アーカイブ（最大1.5TB）を有効化。
- **推奨される設定（想定）**: メールの保持・訴訟ホールド要件やメールボックス容量逼迫があるユーザーにはアーカイブを有効化するのが良いと想定する（保持領域の確保というMicrosoftの位置付けに沿うため。ライセンス要件の確認が前提）。
- **備考**: 有効化に必要なライセンス・ロールの詳細は今回のLearn確認範囲では未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/archive-mailboxes>

---

## 電子情報開示（eDiscovery）

### 146. ケース > 検索

- **階層**: 電子情報開示 > ケース > 検索
- **英語表記**: eDiscovery > Cases > Searches
- **機能内容**: ケース内で検索を作成・実行する画面。条件ビルダーまたはKQL（オートコンプリート対応）でクエリを作成し、統計（Statistics）ダッシュボードとサンプルで結果の件数・場所・ヒット状況を評価してから、エクスポートまたはレビュー セットへの追加を行う。
- **主な設定値と違い**: 主要設定＝クエリ（条件ビルダー/KQL）、対象データ ソースの選択、統計・サンプルの表示、クエリの修正と再実行。検索は不変ではなく、レビュー セット追加後もいつでも更新できる。
- **推奨される設定（想定）**: エクスポート前に統計とサンプルで件数・対象範囲を確認してクエリを絞り込むのが良いと想定する（過剰収集を避ける一般的なプラクティス）。
- **備考**: 旧「コレクション」は統計に置き換えられた。部分インデックス項目の高度なインデックス再作成は検索・レビューセット追加・エクスポート時に自動実行される。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc-features-components>

### 147. ケース > データ ソース

- **階層**: 電子情報開示 > ケース > データ ソース
- **英語表記**: eDiscovery > Cases > Data sources
- **機能内容**: ケースの調査対象となるデータ ソースを追加・管理する画面。ユーザー・グループを選択またはSMTPアドレス/URLを一括追加すると、関連するメールボックス・OneDrive・SharePointサイト等の場所が自動的に特定・整理される。
- **主な設定値と違い**: ソースの追加（ユーザー/グループ/一括追加）、階層内の場所の選択・除外によるスコープ調整、頻繁な共同作業者（frequent collaborators）の探索。
- **推奨される設定（想定）**: 調査対象の場所は必要最小限に絞るのが良いと想定する（プライバシー保護と過剰収集回避の一般的観点）。
- **備考**: 旧エクスペリエンスの「カストディアン」中心の構成から、ケースを中心とする構成に変更された。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc-features-components>

### 148. ケース > ホールド

- **階層**: 電子情報開示 > ケース > ホールド
- **英語表記**: eDiscovery > Cases > Holds
- **機能内容**: 調査に関連するコンテンツを保全するホールド ポリシーの作成・管理画面。Exchangeメールボックス・OneDriveのほか、Teams/Microsoft 365グループ/Viva Engageに関連するメールボックスとサイトを保持対象にできる。ホールド管理ダッシュボードで状態確認・変更、ホールド レポートで組織全体の状況を確認する。
- **主な設定値と違い**: ホールドの作成（対象の場所の指定）、ホールドの変更・削除、ホールド レポートの表示。ホールド中の場所はホールドから外すか削除するまでコンテンツが保全される。
- **推奨される設定（想定）**: 調査開始時に関係者のコンテンツの場所を速やかにホールドするのが良いと想定する（意図的・偶発的な削除からの保全というMicrosoftの位置付けに沿うため）。
- **備考**: メールボックス全体の保全にはLitigation Hold（訴訟ホールド）も併用可能。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc-features-components>

### 149. ケース > レビュー セット

- **階層**: 電子情報開示 > ケース > レビュー セット
- **英語表記**: eDiscovery > Cases > Review sets
- **機能内容**: 検索結果をMicrosoft提供のセキュアなAzure Storage領域にコピーし、静的なデータセットとして分析・レビューする画面。フィルター・タグ付け・分析（近重複検出/メール スレッド化/テーマ）・予測コーディング・エクスポートに対応するPremium機能。
- **主な設定値と違い**: 主要設定＝レビュー セットへの追加オプション（クラウド添付ファイル・SharePointバージョンの包含、OCR、会話スレッド収集）、フィルターとクエリの保存、タグ構成、分析の実行、外部データのインポート、Advanced review set explorerによるKQLクエリ（プレビュー）、Security Copilotによる要約。
- **推奨される設定（想定）**: 大量データはまず分析（近重複・スレッド化・テーマ）でレビュー対象を削減するのが良いと想定する（レビュー効率化というMicrosoftの位置付けに沿うため）。
- **備考**: Premium機能（E5系ライセンスで解放）。「ケースあたり上限100（2026-04拡大）」は今回のLearn確認範囲では確認できず未確認。KQLクエリとクエリ レポートはプレビュー。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc>

### 150. ケース > エクスポート

- **階層**: 電子情報開示 > ケース > エクスポート
- **英語表記**: eDiscovery > Cases > Exports
- **機能内容**: 検索結果またはレビュー セットの内容をダウンロード パッケージとしてエクスポートする画面。プレミアム/非プレミアムで統一されたエクスポート構造、高速化されたエクスポート、詳細レポート、柔軟なオプションを提供する。
- **主な設定値と違い**: 主要設定＝エクスポート対象（選択したドキュメントのみ/フィルター済み全件/レビュー セット全件）、メールボックス アイテムの形式（PSTまたは個別メッセージ）等。SharePoint/OneDriveはネイティブ形式のコピーを出力。
- **推奨される設定（想定）**: エクスポート パッケージは作成後14日で自動削除されるため、速やかにダウンロードするのが良いと想定する（既定の動作に基づく）。
- **備考**: CMK暗号化（プレビュー）対応は今回のLearn確認範囲では確認できず未確認。一部機能は従量課金（pay-as-you-go）の構成が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc-features-components>

### 151. ケース > プロセス

- **階層**: 電子情報開示 > ケース > プロセス
- **英語表記**: eDiscovery > Cases > Processes
- **機能内容**: ケース・検索・レビュー セット・ホールドに関連する長時間実行タスク（旧「ジョブ」から改称）の状態を追跡する画面。プロセス レポートで、同時実行数や日次上限にカウントされる活動を期間指定で一覧できる。
- **主な設定値と違い**: 設定項目なし（表示・状態追跡・レポート閲覧が中心）。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **備考**: 「プロセス（プレビュー）」との表記あり。プロセス レポートはeDiscovery AdministratorとeDiscovery Manager（プレビュー）がアクセス可能。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc-features-components>

### 152. ケース > ケース設定

- **階層**: 電子情報開示 > ケース > ケース設定
- **英語表記**: eDiscovery > Cases > Case settings
- **機能内容**: ケース単位の設定画面。メンバーの追加・削除によりケースへのアクセスと内容の閲覧範囲を制御する。外部レビュアーとの共同作業のためのゲスト ユーザー招待（プレビュー、Reviewerロール権限）にも対応する。
- **主な設定値と違い**: メンバー（ユーザー/ロール グループ）の追加・削除、ゲスト ユーザー アクセス（プレビュー）。
- **推奨される設定（想定）**: ケースの内容は機微なため、メンバーは調査に必要な担当者に限定するのが良いと想定する（最小権限の観点）。
- **備考**: ゲスト ユーザー アクセスはプレビューかつPremium機能。ケース設定画面のその他の設定項目の網羅的な詳細は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc-features-components>

### 153. コンテンツ検索

- **階層**: 電子情報開示 > コンテンツ検索
- **英語表記**: eDiscovery > Content Search
- **機能内容**: 旧コンテンツ検索がシステム生成の単一ケース「Content search」としてeDiscoveryに統合されたもの。組織内の既存・新規のすべてのコンテンツ検索を1つのケースで管理し、サブスクリプションに応じてホールドやレビュー セット等、他のケースと同等の機能を利用できる。
- **主な設定値と違い**: 主要操作＝コンテンツ検索の作成・管理。アクセス制限はケース設定のメンバー管理で行う。
- **推奨される設定（想定）**: 既定でeDiscovery Manager/Administratorロール グループの全員がアクセスできるため、必要に応じてケース設定のメンバー管理でアクセスを絞るのが良いと想定する（Microsoftがアクセス制限の方法として案内しているため）。
- **備考**: クラシック エクスペリエンスの「コンテンツ検索」オプションは廃止済み。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/edisc>

---

## レコード管理（Records Management）

### 154. 概要

- **階層**: レコード管理 > 概要
- **英語表記**: Records Management > Overview
- **機能内容**: レコード管理ソリューションの入口ページ。管理者は保留中の廃棄（ペンディング ディスポジション）の全体像を確認でき、「すべての保留中の廃棄を表示」から廃棄ページへ移動できる。
- **主な設定値と違い**: 設定項目なし（表示のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **備考**: E5系ライセンスが必要。Overviewタブに表示される項目の網羅的な詳細はLearnで確認できず未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/records-management>

### 155. ファイル プラン

- **階層**: レコード管理 > ファイル プラン
- **英語表記**: Records Management > File plan
- **機能内容**: 保持ラベルを一元管理する高度な管理画面。CSVテンプレートによる保持スケジュール（ラベル）の一括インポート/エクスポート、ファイル プラン記述子（参照ID/部門/カテゴリ/引用等）の付与、レコード/規制レコードを宣言するラベルの作成ができる。DLMで作成したラベルも自動的に表示される。
- **主な設定値と違い**: ラベル作成（名前〔保存後変更不可〕、保持期間・起点〔作成時/最終更新時/ラベル付け時/イベント〕、期間終了時の動作〔何もしない/自動削除/レビュー必須〕、レコード化/規制レコード化のマーク、再ラベル付け）、記述子の設定、インポート/エクスポート、列のカスタマイズ。
- **推奨される設定（想定）**: 既存の保持スケジュールがある場合はCSVインポートで一括作成するのが良いと想定する（大量ラベルの整合的な管理に有効なため）。
- **備考**: アクセスにはRetention ManagerまたはView-only Retention Managerロールが必要。規制レコード オプションの表示は事前にPowerShellでの有効化が必要。複数段階の廃棄レビューはインポート非対応でポータルから構成する。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/file-plan-manager>

### 156. ラベル ポリシー

- **階層**: レコード管理 > ラベル ポリシー
- **英語表記**: Records Management > Label policies
- **機能内容**: レコード管理で作成した保持ラベルを発行または自動適用するポリシーの管理画面。発行によりユーザーが手動でラベルを適用できるようになり、自動適用では機密情報・キーワード・コンテンツの種類等の条件で自動付与する。
- **主な設定値と違い**: 発行ポリシー（対象ラベルの選択、アダプティブ/静的スコープ、場所〔Exchange/SharePoint/OneDrive/Microsoft 365グループ〕）、自動適用ポリシー。規制レコードのラベルは自動適用ポリシー非対応で、発行（ラベル ポリシー）による適用のみ。
- **推奨される設定（想定）**: レコード宣言ラベルは対象範囲を明確にして発行し、自動適用は精度検証後に展開するのが良いと想定する（レコード宣言は取り消しが困難なため。一般的なガバナンス観点）。
- **備考**: 発行後の反映はSharePoint/OneDriveで通常1日（最大7日）、Exchangeで最大7日。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/create-apply-retention-labels>

### 157. イベント

- **階層**: レコード管理 > イベント
- **英語表記**: Records Management > Events
- **機能内容**: イベント ベースの保持を開始するイベントの作成・管理画面。イベントの種類（退職・契約満了・製品ライフタイム等）に関連付けた保持ラベルに対し、イベント発生日を起点として保持期間を開始させる。「イベントの種類の管理」からイベントの種類の作成もできる。
- **主な設定値と違い**: イベント作成＝イベントの種類（または既存ラベル）の選択、SharePoint/OneDrive用のアセットID（property:value）、Exchange用のキーワード/KeyQLクエリ、イベント発生日（過去・未来も指定可）。テナントあたり最大100万イベント。PowerShell/Graph APIによる自動化も可能。
- **推奨される設定（想定）**: イベント作成時はアセットIDまたはキーワードを必ず指定するのが良いと想定する（未指定の場合、同じイベントの種類のラベルが付いた全コンテンツで保持期間が開始されてしまうため）。
- **備考**: イベントは作成（トリガー）後に取り消し不可。ラベル付きコンテンツへの同期に最大7日。イベント作成後に新たにラベル付けされたコンテンツには同一内容のイベントを再作成する必要がある。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/event-driven-retention>

### 158. 廃棄

- **階層**: レコード管理 > 廃棄
- **英語表記**: Records Management > Disposition
- **機能内容**: 保持期間終了時の廃棄レビュー（最大5段階の多段レビュー）の実施と、レコード/規制レコードとして自動削除されたアイテムのメタデータ（廃棄の証明）を確認する画面。レビュアーはミニプレビューと詳細・履歴タブでアイテムを確認しアクションを実行する。
- **主な設定値と違い**: レビューでのアクション＝廃棄の承認（最終段階の承認後15日以内に完全削除）/再ラベル付け/延長/レビュアーの追加。自動承認（7〜365日、既定14日）はラベル側で設定。表示のフィルターとCSVエクスポートに対応。
- **推奨される設定（想定）**: 管理者が全レビュー項目を確認できるよう、設定でメール対応セキュリティ グループを有効化するのが良いと想定する（既定ではレビュアーは自分に割り当てられた項目しか表示されないため）。
- **備考**: アクセスにはDisposition Managementロールが必要（グローバル管理者にも既定で未付与。Records Management既定ロール グループに含まれる）。監査の有効化が前提。内容のプレビューにはContent Explorer Content Viewerロール グループが必要。メールボックスは10MB以上のデータが必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/disposition>

### 159. レコード管理設定

- **階層**: レコード管理 > レコード管理設定
- **英語表記**: Records Management > Records Management settings
- **機能内容**: レコード管理のテナント全体設定。ロック済みレコードのプロパティ編集の許可/禁止、SharePoint/OneDriveでのラベル付きアイテム削除のブロック、廃棄レビュー用の管理者セキュリティ グループの有効化、廃棄レビュー通知メールのカスタマイズを構成する。
- **主な設定値と違い**: 保持ラベル設定＝「レコード プロパティの編集を許可」（ロック済みレコード。既定は許可で、無効にすると編集ブロック）/「アイテムの削除」（SharePoint/OneDriveでのラベル付きアイテム削除のブロック設定）。廃棄設定＝メール対応セキュリティ グループの有効化（有効化後はポータルから変更不可。変更はEnable-ComplianceTagStorageコマンドで実施）、通知メールへのカスタム テキスト追加。
- **推奨される設定（想定）**: 削除ブロックの要否は規制・業務要件により判断が分かれるため、要件を確認の上で設定するのが良いと想定する（状況依存。実施対応者は確認と指示の上で行う）。
- **呼び出し手順・表示条件**: ポータルの「設定」>「ソリューション設定」>「Records Management」から構成する。
- **備考**: レコード管理設定はレコード管理の管理者にのみ表示される。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/records-management>

---

## データ マップ（Data Map）

### 160. データ ソース

- **階層**: データ マップ > データ ソース
- **英語表記**: Data Map > Data sources
- **機能内容**: スキャン対象データ ソースの登録・管理画面。ソースをドメイン/コレクションに紐づけて登録し、マップ ビューまたはテーブル ビューで一覧表示し、各ソースから新規スキャンを作成・実行する。
- **主な設定値と違い**: ソースの登録（種類の選択、ドメイン/コレクションへの割り当て）、スキャンの作成（名前/資格情報/メタデータ格納先コレクション/スコープ〔フォルダー等の絞り込み〕/スキャン ルール セット/トリガー〔1回・毎日・毎週・毎月のスケジュール〕）、フル スキャン/増分スキャンの実行、スキャンの編集・削除。
- **推奨される設定（想定）**: 登録ソースが多い場合はテーブル ビューを使用し、ドメイン/コレクション単位でアクセス制御を設計するのが良いと想定する（Microsoftのガイダンスと最小権限の観点）。
- **備考**: 無料版では機能が制限される（ライブ ビュー対応ソースのみ等）。登録・スキャンに必要なロールの正確な名称・割り当て単位は今回のLearn確認範囲では未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-map-scan-data-sources>

### 161. スキャン > スキャン ルール セット

- **階層**: データ マップ > スキャン > スキャン ルール セット
- **英語表記**: Data Map > Scans > Scan rule sets
- **機能内容**: スキャンで収集・分類する情報の種類を定義するスキャン ルール セットの作成・管理画面。ソース種別ごとに対象ファイルの種類と適用する分類ルールをまとめ、スキャンに関連付けて再利用する。Microsoft定義のシステム スキャン ルール セットも利用できる。
- **主な設定値と違い**: ソース種別、名前（最大63文字・スペース不可）とドメイン（作成したドメイン内でのみ使用可）、ファイル種類の有効/無効（既定は全て有効。無効化してもインジェスト自体は行われ、スキーマ抽出と分類のみ対象外）、カスタム ファイル種類（拡張子・区切り文字）、分類ルールの選択（システム ルールは既定で全選択。カテゴリ/個別ルール単位で除外可）、無視パターン（正規表現、最大10件）。システム ルール セットのバージョン更新。
- **推奨される設定（想定）**: 誤検知の多い分類ルール（自組織に無関係な国別ID等）を除外したルール セットを標準として使い回すのが良いと想定する（分類ノイズの削減という一般的観点）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-map-scan-rule-set>

### 162. スキャン > 統合ランタイム

- **階層**: データ マップ > スキャン > 統合ランタイム
- **英語表記**: Data Map > Scans > Integration runtimes
- **機能内容**: スキャンを実行するコンピューティング基盤である統合ランタイム（IR）の管理画面。Azure IR（既定・作成不要）、マネージド仮想ネットワークIR、セルフホステッドIR（SHIR）、Kubernetes対応SHIR、AWS IRから選択して構成する。
- **主な設定値と違い**: IRの作成・管理（種類の選択）。Azure IR＝フルマネージドでパブリック エンドポイントのソース向け。マネージドVNet IR＝プライベート エンドポイント経由の安全な接続（90日間未使用で休止状態になり、再開に最大15分）。SHIR＝オンプレミス/プライベート ネットワーク向けで自動更新対応。Kubernetes対応SHIR＝スケール可能だが手動更新。
- **推奨される設定（想定）**: パブリックにアクセス可能なソースは既定のAzure IR、オンプレミスやプライベート ネットワークのソースはSHIRを使うのが良いと想定する（Microsoftの選択ガイダンスに沿うため）。
- **備考**: 対応IRはデータ ソースの種類により異なる（例: オンプレミスSQL ServerはSHIR系のみ）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-map-integration-runtime-choose>

### 163. 分類子

- **階層**: データ マップ > 分類子
- **英語表記**: Data Map > Classifiers
- **機能内容**: スキャン時の自動分類に使用する分類（クレジット カード番号・氏名等、200種超のシステム分類）とカスタム分類・分類ルールを管理する画面。正規表現または辞書ベースのカスタム ルールを作成し、スキャン ルール セット経由でスキャンに適用する。
- **主な設定値と違い**: カスタム分類の作成、分類ルールの作成（正規表現パターン/辞書）。分類はスキャン時に自動適用されるほか、スキャン後にガバナンス ポータルで手動編集も可能。
- **推奨される設定（想定）**: まずシステム分類で運用を開始し、独自パターン（社員ID等）のみカスタム分類を追加するのが良いと想定する（既定機能の活用が保守負荷を抑えるため）。
- **備考**: 秘密度ラベルとは別概念（分類はビジネス文脈による分類、秘密度ラベルは機密度による分類）。ポータル上の正確なメニュー配置（下位配置）は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-map-classification>

### 164. データ マップ履歴

- **階層**: データ マップ > データ マップ履歴
- **英語表記**: Data Map > Data Map history
- **機能内容**: データ マップ上の資産（アセット）に対する更新を記録・表示する監査機能。誰がいつ資産を追加・編集したか、どのような編集が行われたかを確認できる。
- **主な設定値と違い**: 設定項目なし（表示のみ）。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **備考**: プレビュー段階。ソリューション内の表示は30日分、Audit（監査）ソリューションでは180日分参照可能。無料版・エンタープライズ版の両方で利用可。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-map-history>

### 165. ドメイン

- **階層**: データ マップ > ドメイン
- **英語表記**: Data Map > Domains
- **機能内容**: Data Map内の組織的責任分界を構成する「ドメイン」と、その配下の「コレクション」を管理するページ。ドメイン管理者はコレクション・データソース・スキャン・ロール割り当てを分離して管理できる。テナントレベルアカウントのPurviewでのみ利用でき、既定ドメインが必ず1つ存在する。
- **主な設定値と違い**: ドメイン/コレクションの階層設計とロール割り当てにより、データソース登録やスキャンの管理範囲が決まる。単一ドメイン運用は管理が簡素、複数ドメインは部門分離が可能だがロール設計の負担が増える。
- **推奨される設定（想定）**: 小規模ではまず既定ドメイン+少数コレクションで開始するのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > データ マップ > ドメイン。調査済みリストのデータ マップ配下(データ ソース/スキャン/分類子/履歴)に含まれていない。
- **備考**: テナントレベルアカウント以外では表示されない可能性がある。日本語表記は「ドメイン」想定だが実機未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-map-domains>

---

## 統合カタログ（Unified Catalog）

### 166. Discovery > Data assets

- **階層**: 統合カタログ > Discovery > Data assets
- **英語表記**: Unified Catalog > Discovery > Data assets
- **機能内容**: 統合カタログでデータ資産を検索・参照する画面。旧「カタログ」の検索/参照機能の移設先で、キーワード検索、ガバナンス ドメインやデータ プロダクトによる参照、AI搭載コパイロットでの検索により、データ資産・メタデータ・系列（リネージ）を発見できる。
- **主な設定値と違い**: 設定項目なし（検索・参照・アクセス要求等の操作が中心）。
- **推奨される設定（想定）**: 該当なし（検索・参照画面）。
- **備考**: 新Unified Catalog体験はリージョンごとに順次展開。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog>

### 167. Discovery > Data products

- **階層**: 統合カタログ > Discovery > Data products
- **英語表記**: Unified Catalog > Discovery > Data products
- **機能内容**: 公開されたデータ プロダクト（テーブル・ファイル・Power BIレポート等の資産をユースケース単位でまとめたもの）を検索・参照し、セルフサービスでアクセス申請する画面。1回の要求で関連データ一式へのアクセスを申請できる。
- **主な設定値と違い**: 設定項目なし（検索・参照・アクセス要求の操作が中心）。
- **推奨される設定（想定）**: 該当なし（検索・参照画面）。
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog>

### 168. Discovery > エンタープライズ用語集

- **階層**: 統合カタログ > Discovery > エンタープライズ用語集
- **英語表記**: Unified Catalog > Discovery > Enterprise glossary
- **機能内容**: 公開済みの用語集の用語を参照する画面。旧用語集の移設先で、業務用語の定義や関連するポリシー・データ プロダクトを確認し、データ理解の共通言語として利用する。
- **主な設定値と違い**: 設定項目なし（参照が中心。用語の作成・管理はCatalog management側で行う）。
- **推奨される設定（想定）**: 該当なし（参照画面）。
- **備考**: クラシック用語集からの移行手順の詳細は今回のLearn確認範囲では未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog>

### 169. Catalog management > ガバナンス ドメイン

- **階層**: 統合カタログ > Catalog management > ガバナンス ドメイン
- **英語表記**: Unified Catalog > Catalog management > Governance domains
- **機能内容**: データ資産をマーケティング・財務等の業務概念で区分するガバナンス ドメインの作成・管理画面。ドメイン配下にデータ プロダクト・用語集の用語・OKR・重要データ要素を編成し、所有権を分散するフェデレーテッド ガバナンスの単位となる。ドメイン詳細ではロール、集計データ品質スコア、ヘルス アクション等も確認できる。
- **主な設定値と違い**: ドメインの作成・編集（名前・説明・ロール割り当て）と公開。ドメイン配下のデータ プロダクト・用語・OKR・重要データの管理。
- **推奨される設定（想定）**: 組織の業務区分に合わせて少数のドメインから開始し、段階的に拡張するのが良いと想定する（フェデレーテッド ガバナンスというMicrosoftの考え方に沿うため）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog-governance-domains>

### 170. Catalog management > Data products

- **階層**: 統合カタログ > Catalog management > Data products
- **英語表記**: Unified Catalog > Catalog management > Data products
- **機能内容**: テーブル・ファイル・Power BIレポート等のデータ資産をユースケース単位でまとめるデータ プロダクトの作成・管理画面。資産の追加/削除、説明・所有者の設定、アクセス ポリシーの構成、公開を行い、利用者の発見・理解を容易にする。
- **主な設定値と違い**: データ プロダクトの作成（名前・説明・所属ガバナンス ドメイン・所有者）、データ資産のマッピング（追加/削除）、セルフサービス アクセス ポリシーの設定、公開/非公開の管理。
- **推奨される設定（想定）**: 説明・所有者・用語などのメタデータを十分に整備して公開するのが良いと想定する（ヘルス コントロールのスコア算定対象であり、発見性の向上に直結するため）。
- **備考**: 一括インポート（プレビュー、2026-04）は今回のLearn確認範囲では確認できず未確認。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog-data-products-create-manage>

### 171. Catalog management > 用語集の用語

- **階層**: 統合カタログ > Catalog management > 用語集の用語
- **英語表記**: Unified Catalog > Catalog management > Glossary terms
- **機能内容**: 業務用語（用語集の用語）の作成・管理画面。用語は静的な説明にとどまらず、データの管理・ガバナンス・発見方法を定めるポリシーを持つアクティブなオブジェクトとして機能し、データ プロダクトに適用すると配下のデータ資産にポリシーが波及する。
- **主な設定値と違い**: 用語の作成（名前・定義・所属ドメイン・所有者）、ポリシーの添付、データ プロダクトへの適用、公開状態の管理。
- **推奨される設定（想定）**: 全社で意味の揺れが大きい業務用語から優先的に定義するのが良いと想定する（データ理解の標準化というMicrosoftの位置付けに沿うため）。
- **備考**: クラシック用語集からの移行プロセス（プレビュー）・一括操作（プレビュー）は今回のLearn確認範囲では確認できず未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog-glossary-terms>

### 172. Catalog management > 重要データ要素

- **階層**: 統合カタログ > Catalog management > 重要データ要素
- **英語表記**: Unified Catalog > Catalog management > Critical data elements
- **機能内容**: 複数テーブルに分散する重要データ（例: 「CustID」と「CID」を「Customer ID」という1つの論理コンテナーに統合）をグループ化して管理する画面。データ品質ルールやアクセス ポリシーを付与し、データ エステート横断で標準化・統制する。
- **主な設定値と違い**: 重要データ要素の作成（名前・説明・所属ドメイン）、対象列のマッピング、データ品質ルール・アクセス ポリシーの関連付け。
- **推奨される設定（想定）**: 機密性や業務影響の大きいデータ項目に限定して定義するのが良いと想定する（「重要」の対象が広がり過ぎることを避ける一般的観点）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog>

### 173. Catalog management > OKR

- **階層**: 統合カタログ > Catalog management > OKR
- **英語表記**: Unified Catalog > Catalog management > OKRs
- **機能内容**: ガバナンス ドメインの目標と主要な成果（OKR）を作成・管理し、データ プロダクトを事業目標に紐づける画面。データ活用と経営目標の対応関係を可視化し、データからの価値創出を追跡する。
- **主な設定値と違い**: OKRの作成（目標・主要な成果・所属ドメイン）、データ プロダクトの関連付け、進捗の追跡。
- **推奨される設定（想定）**: 該当なし（設定内容は事業目標に依存する）。
- **備考**: 日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog>

### 174. Health management > データ品質

- **階層**: 統合カタログ > Health management > データ品質
- **英語表記**: Unified Catalog > Health management > Data quality
- **機能内容**: ノーコード/ローコードのルールでデータ品質を評価・監視する画面。AI支援のプロファイリング、6つの業界標準品質ディメンション（完全性・一貫性・準拠性・正確性・鮮度・一意性）のOOBルールやAI生成ルールを列レベルで適用し、資産・データ プロダクト・ガバナンス ドメインの各レベルで品質スコアを算出する。
- **主な設定値と違い**: 主要設定＝データ ソース接続の構成（認証はManaged Identityのみ）、プロファイリングの実行、品質ルール（OOB/カスタム/自動生成。1資産あたり最大200ルール）、品質スキャンのスケジュール（毎時・毎日・毎週・毎月等）、しきい値未達時のアラート通知（メール エイリアス/配布グループ）、ジョブ監視。
- **推奨される設定（想定）**: データ品質ステュワード権限を割り当てた上で、プロファイリング→ルール設定→スキャン→スコア確認の順で段階導入するのが良いと想定する（Microsoftが示すライフサイクル手順に沿うため）。
- **備考**: DGPU（Data Governance Processing Unit）による従量課金。Purviewアカウントとデータ ソースは同一Azureリージョンである必要がある。「単独資産スキャン/増分スキャン/しきい値の2026-05 GA」「オンプレミスOracle/SQL Server対応プレビュー」は今回のLearn確認範囲では確認できず未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog-data-quality>

### 175. Health management > Health controls

- **階層**: 統合カタログ > Health management > Health controls
- **英語表記**: Unified Catalog > Health management > Health controls
- **機能内容**: データ ガバナンスの成熟度をスコアで測定するヘルス コントロールの管理画面。「アクセスと利用」「発見可能性」「エステートのキュレーション」「価値創出」「信頼できるデータ」「メタデータ品質管理」のグループ配下のコントロールを、ガバナンス ドメイン別のスコアと目標値で表示する。
- **主な設定値と違い**: コントロールの編集（所有者・説明・対象ドメイン）、アクティブ/非アクティブの切り替え、しきい値の構成（目標スコア、Healthy/Fair/Not healthy/Critical等の状態条件）、ルールの追加と重大度の構成、コントロール更新スケジュール（開始日時・頻度・終了日）。カスタム コントロールの作成は不可。
- **推奨される設定（想定）**: まず既定のしきい値で運用を開始し、実績を見て目標値を調整するのが良いと想定する（段階的導入の一般的観点）。
- **備考**: 閲覧にはdata health reader、編集にはdata health owner権限が必要。DGPU従量課金（Basic SKU）。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog-controls>

### 176. Health management > Health actions

- **階層**: 統合カタログ > Health management > Health actions
- **英語表記**: Unified Catalog > Health management > Health actions
- **機能内容**: データ ガバナンスの状態を改善するための具体的なアクションを一覧・追跡する画面。ヘルス コントロールのスコア算定に対応するチェックからアクションが生成され、対応を進めることでスコアとデータの品質・発見性が向上する。
- **主な設定値と違い**: アクションの表示・対応状況の管理が中心（詳細な設定項目は未確認）。
- **推奨される設定（想定）**: 各ガバナンス ドメインの所有者にアクションの対応を分担させ、定期的に消化するのが良いと想定する（ガバナンス所有権の分散というMicrosoftの位置付けに沿うため）。
- **備考**: 画面の詳細仕様は今回のLearn確認範囲では未確認。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/unified-catalog>

### 177. Health management > レポート

- **階層**: 統合カタログ > Health management > レポート
- **英語表記**: Unified Catalog > Health management > Reports
- **機能内容**: データ エステートの健全性とガバナンスの進捗を可視化するレポート画面。旧Data Estate Insightsの移設先で、資産・用語集・分類・秘密度ラベル・データ スチュワードシップ・カタログ利用状況等のクラシック レポートは「統合カタログ > Health management > レポート」から利用する。
- **主な設定値と違い**: 設定項目なし（表示・フィルター操作が中心）。
- **推奨される設定（想定）**: 該当なし（閲覧画面）。
- **備考**: 各レポートの詳細仕様は個別のLearnページに分かれており、本調査では網羅確認していない（未確認部分あり）。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-health-reports>

---

## データ損失防止 / 情報保護（Data Loss Prevention / Information Protection）

### 178. 分類子 > オンデマンド分類

- **階層**: データ損失防止 / 情報保護 > 分類子 > オンデマンド分類
- **英語表記**: Data Loss Prevention / Information Protection > Classifiers > On-demand classification
- **機能内容**: 作成後に変更・アクセスされていない保存済み(at rest)ファイルを、管理者が手動でスキャンして分類・ラベル付けする機能。SharePoint/OneDrive対象は2025年6月頃GA、Windowsデバイス対象は2025年11月頃GA。リアルタイムの継続分類を補完し、過去データやSIT追加後の再分類に用いる。
- **主な設定値と違い**: スキャン対象(サイト/アカウント/デバイス範囲)の指定粒度と実行タイミングを都度選択する方式。従量課金(pay-as-you-go)であり、対象範囲を広げるほど費用が増える。未構成でも既存の継続分類には影響しない。
- **推奨される設定（想定）**: Copilot導入前の既存データ棚卸し等、目的を絞って小範囲から実行するのが良いと想定する。課金設定(PAYG)が前提のため、費用見込みを情報システム部門へ確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > データ損失防止 (または 情報保護) > 分類子 > オンデマンド分類。調査済みリストの分類子配下(SIT/トレーニング可能/EDM)に含まれていない4つ目の項目。
- **備考**: PAYG課金前提のため未設定テナントでは開始画面のみ表示される場合がある。日本語表記は「オンデマンド分類」(Learn ja-jp準拠)だが実機未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/on-demand-classification>

---

## 情報保護 / データ損失防止（Information Protection / Data Loss Prevention）

### 179. レポート > カスタム態勢レポート (プレビュー)

- **階層**: 情報保護 / データ損失防止 > レポート > カスタム態勢レポート (プレビュー)
- **英語表記**: Information Protection / Data Loss Prevention > Reports > Custom posture reports (preview)
- **機能内容**: 組み込みの態勢(ポスチャー)レポートに加え、メトリックカードとグラフカードを組み合わせて独自レポートを作成できる機能(2026年5月プレビュー)。ラベル採用状況やDLPポリシー効果を組織固有の切り口で可視化する。データは30日ローリングウィンドウのため長期保存にはPDF保存が必要。
- **主な設定値と違い**: カード種別(メトリック/グラフ)、期間(最大30日)、表示形式(数値/割合/複合)、フィルター(ラベル/場所/ワークロード)で表示内容が変わる。シミュレーションモードのDLPポリシーはレポートに表示されない。
- **推奨される設定（想定）**: 経営報告用は目的を絞った少数カード構成にするのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: Purviewポータル > 情報保護 > レポート > Add report、または データ損失防止 > レポート > Add report。既存「レポート」メニュー内の新規タブ/ボタンで、既定表示からは気付きにくい。
- **備考**: プレビュー。日本語表記未確認。閲覧にはInformation Protection系ロールまたはコンプライアンス管理者等が必要。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-reports>

### 180. エクスプローラー > コンテンツ エクスプローラー (クラシック)

- **階層**: 情報保護 / データ損失防止 > エクスプローラー > コンテンツ エクスプローラー (クラシック)
- **英語表記**: Information Protection / Data Loss Prevention > Explorers > Content explorer (classic)
- **機能内容**: 機密情報種類・ラベル別にアイテム件数と実コンテンツを閲覧できる旧来のエクスプローラー。新ポータルではデータ エクスプローラーに置き換えられ左ペインには表示されないが、クラシック版はレポートページ内のリンク等から引き続き到達できる。実コンテンツ閲覧には専用ロール(データ分類コンテンツビューアー)が必要。
- **主な設定値と違い**: 閲覧専用のため設定値はないが、付与ロールにより挙動が変わる。件数のみ閲覧(list viewer)と実コンテンツ閲覧(content viewer)で必要ロールが分かれる。
- **推奨される設定（想定）**: 新規運用はデータ エクスプローラーへ寄せ、クラシック版は差分確認の補助に留めるのが良いと想定する。実施対応者は確認と指示の上で行う。
- **呼び出し手順・表示条件**: 情報保護/DLPの「レポート」ページ内リンクから遷移(左ペイン外)。旧URL直打ちでも到達できる場合がある。
- **備考**: クラシック扱いだがLearnドキュメントは現存(2026年時点)。将来の廃止時期は未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-classification-content-explorer>

---

## データ ライフサイクル管理 / レコード管理（Data Lifecycle Management / Records Management）

### 181. ポリシーの検索

- **階層**: データ ライフサイクル管理 / レコード管理 > ポリシーの検索
- **英語表記**: Data Lifecycle Management / Records Management > Policy lookup
- **機能内容**: 特定のユーザー・サイト・Microsoft 365グループにどの保持ポリシー/保持ラベルポリシーが適用されているかを逆引きできる検索機能。データライフサイクル管理とレコード管理の両ソリューションから利用できる。保持の適用状況調査やトラブルシューティングで使う。
- **主な設定値と違い**: 検索対象の場所種別(ユーザー/サイト/グループ)を指定して照会する読み取り専用機能のため、設定変更は発生しない。
- **推奨される設定（想定）**: 保持ポリシーが期待通り適用されない際の一次切り分けに使うのが良いと想定する。
- **呼び出し手順・表示条件**: Purviewポータル > データ ライフサイクル管理(またはレコード管理)内のタブ/ページとして表示。調査済みリストの両ソリューション配下に記載がなく、概要ページ付近のタブのため見落としやすい。正確な配置は実機確認が必要。
- **備考**: 日本語表記未確認(旧ポータルでは「ポリシーの検索」)。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/retention>

---

## 上部コマンド バー（Top command bar）

### 182. 通知（Purview 通知センター）

- **階層**: 上部コマンド バー > 通知（Purview 通知センター）
- **英語表記**: Top command bar > Notifications (Purview Notification Center)
- **機能内容**: ポータルヘッダーからアクセスする通知センター。データ セキュリティ調査(DSI)のセットアップ完了・調査準備完了などの通知がポータル内通知とメールで届く(2026年6月GA)。調査済みリストの上部コマンドバー(検索/リリースノート/ヘルプ/フィードバック)に含まれていない。
- **主な設定値と違い**: 通知の発生元は各ソリューション側の処理(例: DSIのセットアップ)に依存し、通知センター自体の設定項目は限定的。
- **推奨される設定（想定）**: DSI等の長時間処理を使う場合は通知センターを確認先として運用に組み込むのが良いと想定する。
- **呼び出し手順・表示条件**: Purviewポータル右上ヘッダーの通知アイコンから開く。
- **備考**: 日本語表記未確認。通知アイコンの正確な配置・名称は実機確認が必要(LearnではMicrosoft Purview Notification Centerと記載)。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/data-security-investigations-workflow>

### 183. 従量課金 (pay-as-you-go) セットアップ入口（ロケット アイコン）

- **階層**: 上部コマンド バー > 従量課金 (pay-as-you-go) セットアップ入口（ロケット アイコン）
- **英語表記**: Top command bar > Pay-as-you-go setup entry (rocket icon / Get started)
- **機能内容**: ヘッダー右上(設定アイコン付近)のロケットアイコンから開始する、Purview従量課金(pay-as-you-go)の有効化ウィザード。オンデマンド分類・ネットワークデータセキュリティ・保護ポリシー・IRMの一部インジケーター等、多数の新機能の課金前提となる。設定 > アカウント詳細からも同じ手続きに到達できる。
- **主な設定値と違い**: 有効化には同一テナントのアクティブなAzureサブスクリプションとリソースグループの選択が必要で、課金リソースがそのリソースグループ配下に作成される。有効化しない場合、PAYG前提の機能は開始画面のみで利用できない。消費・課金情報はAzureポータルのCost Management + Billingで確認する。
- **推奨される設定（想定）**: PAYG前提機能の検証前に、課金上限の考え方と対象サブスクリプションを情報システム部門へ確認と指示の上で有効化するのが良いと想定する。有効化はグローバル管理者のみ実施できる点に留意が必要。
- **呼び出し手順・表示条件**: Purviewポータル右上ヘッダーのロケットアイコン > Get Started、または 設定 > アカウント(アカウント詳細)。
- **備考**: 調査済みリストの上部コマンドバーに未記載。日本語表記未確認。
- **参考URL**: <https://learn.microsoft.com/en-us/purview/purview-payg-subscription-based-enablement>
