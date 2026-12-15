# フルリモートFDEジョブエイド（閉域ローカルLLM導入編）

## 概要（30秒で読めます）

- **問い**：外部の支援者が現場のネットワークに直接入れない閉域環境の案件で、閉域ローカルLLMの導入をどう進め、どう確かめるか。生成AIは、約款型クラウドAI・専用環境・ローカルLLMのどこに置くのが妥当か。
- **方法**：現場に入れない前提での確認手順を、6フェーズ・24項目のジョブエイド（チェックリスト）にまとめました。内容は [local-llm-record](https://github.com/takashi-101/local-llm-record) の実測記録（機材構成の同等性の検証、出力と原典の照合、非送信の証跡）に基づいています。あわせて、デジタル庁 DS-920「生成AIの調達・利活用に係るガイドライン」（2025年5月）の公開基準に沿って配置を判定するツールを作りました。
- **結果**：チェックリスト（jobaid.html）は単一のHTMLファイルで、ブラウザで開くだけで使えます。外部リソースの読み込みや外部への送信はなく、オフラインで動きます。配置判定（cloud-or-local.html）も単一HTMLのツールで、データの中身・契約条件・実行環境の3問に答えると、妥当な配置を根拠とあわせて示します。ネットワークを分離している自治体向けには、職員の端末から生成AIをどの経路で使えるかを示す利用経路判定（network-ai-route.html）を加えました。
- **私の役割**：local-llm-record の測定記録を土台に、このチェックリストと判定ツールを作成しました。

もとは local-llm-record の `fde/` フォルダにあったものを、このリポジトリに移しました。

FDE（Forward Deployed Engineer）は、顧客の現場に入り、要件のヒアリングから導入・定着までを一貫して担うエンジニア職です。

FDEは「現場に入る」ことが前提の職種ですが、閉域環境（インターネットに接続しない環境）の案件では、外部の支援者が現場のネットワークに直接入れないことがよくあります。このリポジトリのジョブエイド（作業時に手元で参照するチェックリスト）は、**現場に入れない前提で閉域ローカルLLMの導入を進める**ための確認手順を、6フェーズ・24項目にまとめたものです。内容は、[local-llm-record](https://github.com/takashi-101/local-llm-record) の実測記録（機材構成の同等性の検証、出力と原典の照合、非送信の証跡）に基づいています。

## 使い方

[jobaid.html](jobaid.html) をブラウザで開くだけで使えます。

- 単一のHTMLファイルです。外部リソースの読み込みや外部への送信はなく、オフラインで動きます
- チェック状態とメモは、そのブラウザのlocalStorageにのみ保存されます
- 「印刷」ボタンからPDFにして、案件の記録として残せます

## フェーズ構成

0. 案件開始前 — 契約・条項（生成AIの利用可否に関する条項、データ区分の確定）
1. リモートヒアリング — 環境の同等性（メモリ割り当て、モデルサイズ、閉域の条件）
2. 手元での同等環境の検証（文書の同一性確認、方式の実測による選定）
3. 導入 — 導入先の担当者が実行する前提の手順書
4. 検収 — 出力の照合と、外部に送信していないことの証明
5. 引き渡し・運用

## 生成AI配置判定エイド（cloud-or-local.html）

[cloud-or-local.html](cloud-or-local.html) は、扱うデータの中身・契約条件・実行環境の3問に答えると、「約款型クラウドAI／専用環境（ガバメントクラウド・オンプレミス）／ローカルLLM」のどれが妥当かを、根拠とあわせて示す単一HTMLのツールです。

判定は、デジタル庁 DS-920「生成AIの調達・利活用に係るガイドライン」（2025年5月）の公開基準に基づいています。ガバメントクラウドの対象クラウド事業者（AWS・Microsoft Azure・Google Cloud・Oracle Cloud・さくらのクラウド）を前提に、クラウドを最初から除外せず、「クラウドで良い場合」と「ローカルしかない場合」を分けて示します。機密性区分の番号の付け方は組織によって逆になる場合があるため、区分の名称ではなく、データの中身で選ぶ形にしています。

## 生成AI利用経路判定エイド（network-ai-route.html）

[network-ai-route.html](network-ai-route.html) は、ネットワークを分離している自治体（総務省の「三層の対策」）で、職員の端末から生成AIをどの経路で使えるかを示す単一HTMLのツールです。自団体のネットワーク構成モデル（α・α'・β・β'）と、入力したい情報の機密性（1・2・3C・3B・3A）の2問に答えると、次の4つの経路を「使える／条件付き／使えない」に分け、理由とあわせて示します。

- LGWAN-ASPの生成AIサービス
- インターネット上の生成AIサービス（αモデルでは画面転送の仮想デスクトップ経由）
- ローカルブレイクアウトでクラウドの生成AIに直接（α'モデルのみ。接続先はISMAP登録のサービスに限る）
- 庁内・閉域のローカルLLM

なぜ作ったか：配置判定（cloud-or-local.html）は「どこに置くか」を決めますが、自治体ではその前に「職員の端末からそこまで、どの経路で届くか」がネットワーク構成で決まります。置き場所が正しくても、経路が規程に合わなければ使えません。この2つを分けて判定できるようにしました。

判定は、総務省「自治体におけるAI活用・導入ガイドブック＜導入手順編＞」（令和7年12月・第4版）の機密性ごとのクラウド利用の条件（同書の表は情報セキュリティポリシーガイドラインの令和7年3月28日改定版に基づく）と、「地方公共団体における情報セキュリティポリシーに関するガイドライン」（令和8年3月27日改定）のネットワーク構成モデルに基づいています。α'モデルの接続先は、総務省の検討会中間報告（令和6年3月）のとおり、ISMAPに登録されたクラウドサービスに限っています。公開資料で整理されていない組み合わせ（例：機密性3Bをインターネット接続系で扱う、機密性3の情報をα'モデルの経路に載せる）は、より厳しい側に倒して「使えない」としています。総務省の検討会ではゼロトラスト基盤のワーキンググループ設置が議題になっており（2026年9月）、三層の対策が見直された場合は判定も見直します。

## AIエージェント開発研修の技術支援ジョブエイド（academy-support.html）

[academy-support.html](academy-support.html) は、社内研修で受講者がAIエージェントを作る場面を、外部の支援者がリモート中心で支えるための確認手順です。研修開始前の取り決め、ユースケース選び、設計、試作の確認、業務で使い始めてよいかの判定、研修後の引き継ぎの6段階と、受講者からよく出る質問の確かめ方（つまずき集）をまとめています。

- 確認項目は特定のツールに依らない言葉で書き、Microsoft Copilot Studio で作る研修の場合に見る場所を対応表で添えています。
- 支援はリモート中心（チャットでの質問、週1回のオンライン相談、提出物のレビュー）とし、現地での対応が要る場面は事前に相談して決める前提です。
- 答えられないときは答えを作らずに人へ渡す、という設計の考え方は、[窓口一次対応エージェントの設計書](https://github.com/takashi-101/madoguchi-kaito/blob/main/docs/first-response-design.md) と共通です。

## 生成AI研修 ADDIE設計キット（training-design.html）

[training-design.html](training-design.html) は、業務で生成AIを使う研修を、分析・設計・開発・実施・評価（ADDIE）の順に組み立てる記入用シートです。研修で扱う道具を「Microsoft 365 Copilot」と「Claude Cowork」で切り替えると、記入例と確認項目が入れ替わります。

- **分析**：受講者・業務上の困りごと・使える環境・扱ってよい情報の区分を書き出します。研修の仕様書が事前のニーズ把握を求めていなくても、ここを空けずに設計に入るための段階です。
- **設計**：到達目標を、受講者を主語にした「〜できる」の形で、AI Fluency Framework の4つのD（任せる・伝える・見極める・責任を持つ）ごとに書きます。受講者の意欲の設計（ARCSモデル）の確認もあります。
- **開発**：各回の実施日を入れると、研修計画書・研修資料・アンケート結果の提出期限が並びます。日数の初期値は、福岡市の研修委託の提案仕様書の例（計画書は最初の研修の30日前、資料は遅くとも開講の2週間前、アンケート結果は研修実施後1週間以内）で、このキットでは資料とアンケートの期限を各回に当てはめています。契約に合わせて書き換えます。
- **実施**：研修の間の質問の受け方と、各回の記録（出た質問・次回への直し）を残します。
- **評価**：カークパトリックの4段階（反応・学習・行動・成果）ごとに、何を・いつ・誰が測るかを決めます。演習の提出物は、設計と同じ4つの観点で3段階のルーブリックにより採点します。
- 「見本を読み込む」で、架空の市の係長級向け研修（全3回）が入ります。記入した内容はMarkdownで書き出せます。

[AIエージェント開発研修の技術支援ジョブエイド](academy-support.html) が「受講者が作るエージェントを支える側」の確認手順なのに対して、このキットは「研修そのものを設計する側」のシートです。

## チェックリストの構成について

本チェックリストと関連ツールは、導入支援の工程（業務理解・課題特定 → 設計 → 実装 → 定着 → 成果）に沿って整理しています。あわせて、第三者が同じ手順で結果を確かめられること（再現性）を重視し、各工程の成果物を検証できる形で残すようにしています。

表の rag.py・model-check/・genai/・check.py・evidence.py は [local-llm-record](https://github.com/takashi-101/local-llm-record) にあります。

| 工程 | 対応するツール・記録 |
|---|---|
| 1. 業務理解・課題特定 | ジョブエイドのフェーズ0〜1（契約条項・データ区分・環境の同等性のヒアリング） |
| 2. 設計 | 配置判定（cloud-or-local.html）、利用経路判定（network-ai-route.html）、kの値を変えた実測による方式選定（rag.py）、モデルの受け入れ検査（model-check/） |
| 3. 実装 | WSLのメモリ割り当て7.6GBで動く構成（genai/）、導入先の担当者が実行する前提の手順書（フェーズ3） |
| 4. 定着（教育・指導） | 技術職以外の利用者向けのブラウザUI、運用の引き渡し（フェーズ5）、AIエージェント開発研修の技術支援（academy-support.html）、研修の設計（training-design.html） |
| 5. 成果（KPI） | 原典との照合による検収（check.py）、非送信の証跡（evidence.py）、実測値の記録 |
| 再現性 | コード・手順・実測値の公開、SHA-256による文書・モデルの同一性確認、ハッシュチェーンの再検証（誰でも verify を再実行できる） |

## 根拠（学習）

| 求められる力 | 機能 | 裏付けになる学習（発行元・名称・発行日） | 照会先（Credly） |
|---|---|---|---|
| クラウドと閉域の基盤 | 生成AIの配置判定（`cloud-or-local.html`） | Amazon Web Services Training and Certification「Well-Architected Proficient」2025年5月7日 | https://www.credly.com/badges/02e7928f-cf12-4e2e-83c3-d47b12386eb8 |
| セキュリティ・ガバナンス | 検収：外部に送信していないことの確認（フェーズ4） | Amazon Web Services Training and Certification「AWS Knowledge: Security Champion - Training Badge」2025年11月10日 | https://www.credly.com/badges/ddab077d-58eb-4807-bec1-69e5c6aeb9a5 |
| クラウドと閉域の基盤 | 利用経路判定：画面転送（仮想デスクトップ）経由の経路と確認点（`network-ai-route.html`） | Amazon Web Services Training and Certification「AWS Knowledge: AWS End User Computing - Training Badge」2026年12月14日 | https://www.credly.com/badges/59d75524-8d9a-4600-accb-6d0016850d1b |
| クラウドと閉域の基盤 | 同上 | Amazon Web Services Training and Certification「AWS Knowledge: Amazon WorkSpaces Operations at Scale - Training Badge」2026年12月14日 | https://www.credly.com/badges/9114fe89-415a-4eb9-9d57-8551db8e167f |
| クラウドと閉域の基盤 | 同上 | Amazon Web Services Training and Certification「AWS Knowledge: Amazon WorkSpaces Migrations - Training Badge」2026年12月14日 | https://www.credly.com/badges/4843b0ce-6691-429c-b34e-c7521bdb27a0 |
| 生成AIの業務活用 | 研修支援：ユースケース選びのレビュー（`academy-support.html`） | Coursera（認定：IBM）「GenAI for Execs & Business Leaders: Formulate Your Use Case」2026年11月11日 | https://www.credly.com/badges/6fb163c1-9c3a-4219-86ad-1d61202751cb |
| 生成AI・LLMの実装（RAG・エージェント・MCP） | 研修支援：設計のレビュー（指示・知識源・外部への操作・人への引き渡し） | Coursera（認定：IBM）「Agentic AI with LangGraph, CrewAI, AutoGen and BeeAI」2026年11月2日 | https://www.credly.com/badges/218564c5-d9a2-4684-b1a6-6a31517a7677 |
| 生成AI・LLMの実装（RAG・エージェント・MCP） | 研修支援：知識源から答えないときの確かめ方（つまずき集） | Coursera（認定：IBM）「AI Agents Using RAG and LangChain」2026年11月1日 | https://www.credly.com/badges/84ee7915-f9bc-472c-9439-a7e28d7a0731 |
| 生成AI・LLMの実装（RAG・エージェント・MCP） | 同上 | Coursera（認定：IBM）「Advanced RAG with Vector Databases and Retrievers」2026年11月1日 | https://www.credly.com/badges/7c64d545-bd2a-41f1-8162-d2375bc131b2 |
| ソフトウェア開発（テスト・CI・コンテナ） | 研修支援：設計から引き継ぎまでの段階の分け方 | Amazon Web Services Training and Certification「AWS Knowledge: AI Driven Development Lifecycle Foundations – Training Badge」2026年11月20日 | https://www.credly.com/badges/3801d63c-ba24-465d-a2ef-ecf568b07dad |
| 業務改革・AX推進（課題の整理から定着まで） | 研修設計：受講者と業務の分析、人材育成の目標（`training-design.html`） | Coursera（認定：IBM）「Generative AI for Human Resources Specialization」2026年11月12日 | https://www.credly.com/badges/4d289c83-158e-42c8-aca3-debc4f182d11 |
| 業務改革・AX推進（課題の整理から定着まで） | 研修設計：組織の目標と研修の効果の測り方を結ぶ（分析・評価） | Coursera（認定：IBM）「GenAI for Executives & Business Leaders: An Introduction」2026年11月11日 | https://www.credly.com/badges/acae2f38-38fa-41dd-95b5-6d14cbafb5be |
| 業務改革・AX推進（課題の整理から定着まで） | 同上 | Coursera（認定：IBM）「GenAI for Execs & Business Leaders: Integration Strategy」2026年11月11日 | https://www.credly.com/badges/aacbf110-1ba4-49aa-954a-6104a4c0df7c |
| 生成AIの業務活用 | 研修設計：到達目標と教材の組み立て（設計・開発） | Coursera（認定：IBM）「Generative AI for Education Professionals Specialization」2026年11月11日 | https://www.credly.com/badges/ad54eb90-54f3-4b9c-b549-33d2a83596fc |
| 生成AIの業務活用 | 同上 | Coursera（認定：IBM）「Generative AI: Empowering Modern Education」2026年11月11日 | https://www.credly.com/badges/6580eed5-d259-4699-9d2d-d4193d394f71 |
| セキュリティ・ガバナンス | 研修設計：扱ってよい情報の区分（分析）と、責任を持つの到達目標 | Coursera（認定：IBM）「Generative AI Essentials for Cybersecurity」2026年11月9日 | https://www.credly.com/badges/24838694-d93a-4a2c-a1ee-d5e2647724c9 |

研修設計キットの裏付けは、Credly の外にもあります。

| 段階 | 発行元・名称・発行日 | 照会先 |
|---|---|---|
| 設計・開発 | Anthropic（Claude Academy）「Teaching AI Fluency」2026年3月28日 | https://academy.claude.com/verify/ea2484e74e24961d875ddd534051935d |
| 設計・開発 | Anthropic（Claude Academy）「AI Fluency for educators」2026年3月28日 | https://academy.claude.com/verify/f9c87795c600940d68b35910d73230ce |
| 設計 | Anthropic（Claude Academy）「AI Fluency: Framework and foundations」2026年3月20日 | https://academy.claude.com/verify/df694ff5dad7aba9f7d32675b17478cc |
| 実施（道具の切り替え） | Anthropic（Claude Academy）「Introduction to Claude Cowork」2026年4月9日 | https://academy.claude.com/verify/13ddc0674267d4bff3823759ec53e7c2 |
| 設計（見極める） | Anthropic（Claude Academy）「AI capabilities and limitations」2026年4月10日 | https://academy.claude.com/verify/0e36649b0118e2a3a97d0cfa8e86e53c |
| 分析 | OpenAI Academy「Scope AI Solutions」2026年12月1日 | https://oaiacademy.credential.net/4a3d003a-4803-41a0-b487-52da03aebac8 |
| 評価（演習の提出物で、AIの出力の確かめ方を採点する観点） | OpenAI Academy「Evaluate AI Applications」2026年12月1日 | https://oaiacademy.credential.net/6137e93d-e84b-4d69-aa0c-009dbad726b6 |
| 設計・開発 | OpenAI Academy「AI for Educators」2026年12月2日 | https://oaiacademy.credential.net/a02d0ff9-c211-493c-92eb-5a73eed9e519 |

Microsoft 365 Copilot 側の記入例と確認項目は、Microsoft Learn のラーニングパス「MS-4007: Discover how to drive enablement of Microsoft 365 Copilot in your organization」「Prepare security and compliance to support Microsoft 365 Copilot」「Explore Microsoft 365 Copilot Chat」に基づいています。教材の設計・開発には、教える準備のラーニングパス「Prepare to teach」10件（AI-900・SC-900 ほか）の学習も使っています。

研修の実施の記録：NPO法人関西イー・エルダー スキルアップ講座「公金キャッシュレス」講師（2026年9月26日・オンライン）。デジタル庁「デジタル推進委員」（2025年12月任命）。

Copilot Studio の対応表は、Microsoft Learn のラーニングパス「Microsoft Copilot Studio を使用したエージェントの作成と公開」（2025年12月3日完了）の学習と、Microsoft Learn の公式ドキュメント（2026年12月時点）で確かめています（Microsoft Learn は Credly の外にあるため、上の表には載せていません）。

「求められる力」の分け方は、[プロフィール](https://github.com/takashi-101) の「FDE・AXで求められる力と、その根拠」と同じです。

## ライセンス

ライセンス：MIT（[LICENSE](LICENSE)）
