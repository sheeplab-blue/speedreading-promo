# プロモ動画メガライブラリ（全100本・10言語＆全SNSフォーマット完全網羅）総合カタログ＆投稿テンプレート

**シュントレ - 速読基礎・脳トレ・ビジョントレ / OpticDrill: Schulte Table** のプロモーション用動画 **全100本**（既存28本＋新規拡張72本）の完全カタログ、プラットフォーム別仕様、コピペ用SNS投稿キャプション、運用スケジュールをまとめたマスターガイドです。

- **公開リポジトリ（原本MP4直リンク）**: `https://github.com/sheeplab-blue/speedreading-promo`
- **ブランド名（App Store v1.0.3 準拠）**:
  - 日本語: `シュントレ - 速読基礎・脳トレ・ビジョントレ`（SNS検索訴求: `App Storeで「シュントレ」`）
  - 英語: `OpticDrill: Schulte Table`
  - 他8言語: `OpticDrill: 슐테 테이블` (`ko`) / `OpticDrill: 舒尔特方格` (`zh-Hans`) / `OpticDrill: 舒爾特方格` (`zh-Hant`) / `OpticDrill: Tabla de Schulte` (`es-ES`) / `OpticDrill: Tableau Schulte` (`fr-FR`) / `OpticDrill: Schulte-Tabelle` (`de-DE`) / `OpticDrill: Tabela Schulte` (`pt-BR`) / `OpticDrill: Tabella Schulte` (`it`)
- **共有・投稿時の注意**: 原本MP4をそのままアップロードしてください（スマホ写真アプリ経由の再圧縮を避け、画質・60fps・音量を維持するため）。

---

## 全100本の構成サマリー

| カテゴリ | 配置フォルダ | 本数 | 解像度 / fps | 主な配信先 |
| --- | --- | ---: | --- | --- |
| **既存コア（全8種目＋4企画＋日英App Preview）** | `promo/`（ルート直下） | 28本 | `1080×1920 @ 60fps` / App Preview `30fps` | TikTok / Reels / Shorts / App Store（JP・US） |
| **パックA-1：視聴者参加型クイズ＆リアルタイム競争** | `promo/interactive/` | 10本 | `1080×1920 @ 60fps` | TikTok / Reels / Shorts（コメント＆保存最大化） |
| **パックA-2：未紹介モード・文字種バリエーション** | `promo/variants/` | 8本 | `1080×1920 @ 60fps` | TikTok / Reels / Shorts（漢字・英単語・仮名・30秒チェック・週次ベンチマーク） |
| **パックB：ターゲット悩み別フック A/Bテスト** | `promo/hooks/` | 16本 | `1080×1920 @ 60fps` | TikTok / Reels / Shorts / 広告クリエイティブ検証 |
| **パックC-1：グローバル8言語 SNS縦型ショート** | `promo/global/` | 24本 | `1080×1920 @ 60fps` | 各国語 TikTok / Reels / Shorts / 小紅書 / YouTube |
| **パックC-2：グローバル8言語 App Store 公式 App Preview** | `promo/app-previews/` | 8本 | `886×1920 @ 30fps` | App Store Connect（8言語すべてのiPhone 6.9"枠） |
| **パックD：YouTube / X / LP 横長16:9 ＆ 正方形1:1** | `promo/wide-square/` | 6本 | `1920×1080` & `1080×1080 @ 60fps` | YouTube本編 / X（旧Twitter）固定ポスト / IGフィード / Threads / LP |
| **合計** | — | **100本** | — | **全10言語・全主要SNS＆App Store完全網羅** |

---

## 1. 既存コア（28本・ルート直下）

詳細は `promo/promo-series-scripts.md` および `promo/short-a-schulte-script.md` を参照。
- 全8種目ショート（16本）：`schulte-challenge`, `line-search`, `speed-check`, `target-hunt`, `flash-memory`, `logic-quiz`, `mental-path`, `pair-memory` × `{ja,en}`
- 切り口・世界観ショーケース（8本）：`teaser-digest`, `stats-benchmark`, `difficulty-ladder`, `ipad-promo` × `{ja,en}`
- 日英 App Store 公式 App Preview（4本）：`app-preview-iphone-{ja,en}.mp4`, `app-preview-ipad-{ja,en}.mp4`

---

## 2. パックA-1：視聴者参加型クイズ＆リアルタイム競争（10本・`promo/interactive/`）

動画右上にフローティングの `3→2→1` カウントダウンリングとティックSEを搭載し、**視聴完了率・一時停止率・コメント率**を最大化する設計です。

| # | 日本語版 | 英語版 | 企画内容・仕掛け |
| --- | --- | --- | --- |
| 1 | `interactive/realtime-schulte-ja.mp4` | `interactive/realtime-schulte-en.mp4` | **等倍〜実ペース 1→25 目で追う競争**：「動画より速く目で追える？」で視聴者とガチ競争 |
| 2 | `interactive/quiz-flash-digits-ja.mp4` | `interactive/quiz-flash-digits-en.mp4` | **瞬間記憶3秒クイズ（4問連続）**：一瞬光る数字を見て3秒カウントダウン中に答えを当てさせる |
| 3 | `interactive/quiz-speed-check-ja.mp4` | `interactive/quiz-speed-check-en.mp4` | **同じ？違う？3秒スポットクイズ**：上下7桁の数字が完全一致か1桁違いかを3秒で見抜く |
| 4 | `interactive/quiz-logic-vol2-ja.mp4` | `interactive/quiz-logic-vol2-en.mp4` | **3秒ロジッククイズ Vol.2（3問）**：2文の条件からA・B・Cの順位を3秒で即答 |
| 5 | `interactive/quiz-mental-vol2-ja.mp4` | `interactive/quiz-mental-vol2-en.mp4` | **イメージ移動 3秒ルートクイズ Vol.2**：0から頭の中で矢印移動してゴールを当てる |

### コピペ用キャプション（参加型シリーズ）

**日本語（TikTok / Reels / Shorts / X）**
> あなたは全問クリアできた？👀⏱️
>
> 3秒カウントダウンが終わる前に頭の中で答えてみてください！
> 何問正解できたか・どこで迷ったか、ぜひコメントで教えてください👇
>
> ・全8種目の視覚・記憶・論理ドリル（広告なし・iPhone / iPad対応）
> ・App Store で「シュントレ」と検索して無料からプレイできます
>
> #脳トレ #クイズ #集中力 #瞬間記憶 #視覚トレーニング #速読 #スマホ脳リセット #iPhoneアプリ

**English (TikTok / Reels / Shorts / X)**
> Did you beat the 3-second countdown? 👀⏱️
>
> Drop your score in the comments — no pausing allowed! 👇
>
> Train visual speed, focus, flash memory & rapid logic in 10 minutes a day (ad-free, iPhone & iPad).
> Search **"OpticDrill: Schulte Table"** on the App Store to try it for free.
>
> #brainteaser #braingame #focuschallenge #schultetable #visualspeed #memorygame #iosapp #indiedev

---

## 3. パックA-2：未紹介モード・文字種バリエーション（8本・`promo/variants/`）

数字だけでなく**漢字・英単語・ひらがな・アルファベット**、さらにアプリ初回起動の**30秒実力チェック**と**週1回の同条件ベンチマーク**を訴求します。

| # | 日本語版 | 英語版 | テーマ・差別化ポイント |
| --- | --- | --- | --- |
| 1 | `variants/variant-kanji-words-ja.mp4` | `variants/variant-kanji-words-en.mp4` | **JA=激ムズ漢字の文字探し / EN=似ている英単語（sheet/shift/sweet）の高速探索** |
| 2 | `variants/variant-kana-alpha-ja.mp4` | `variants/variant-kana-alpha-en.mp4` | **JA=ひらがな 5×5（あ→の）/ EN=アルファベット 5×5（A→Y）順番タッチ** |
| 3 | `variants/variant-30s-check-ja.mp4` | `variants/variant-30s-check-en.mp4` | **アプリを入れたらまず30秒実力チェック**：オンボーディングの即体験→診断結果を紹介 |
| 4 | `variants/variant-benchmark-ja.mp4` | `variants/variant-benchmark-en.mp4` | **週1回の同条件ベンチマーク**：毎週同じ条件の5種目で自分の成長を数値証明 |

### コピペ用キャプション（漢字/英単語・30秒チェック）

**日本語（漢字／ひらがな／30秒チェック）**
> 数字だけじゃない！漢字の海から一瞬で指定文字を探し出せますか？👀
>
> 「シュントレ」は数字・ひらがな・英字・漢字まで収録。アプリを入れたらまず30秒の実力チェックから始められます。
> 広告ゼロで集中できる視覚・脳トレ8種目。App Store で「シュントレ」と検索してみてください👇
>
> #漢字クイズ #脳トレ #速読 #資格勉強 #視覚トレーニング #集中力 #iPhoneアプリ

**English (Lookalike Words / Alphabet / 30-Sec Check)**
> Not just numbers — can your eyes spot "sweet" inside a wall of lookalikes like "sheet", "shift", and "swift"? 👀
>
> Start with a 30-second speed check right on first launch, then track weekly progress under identical benchmark conditions. Ad-free on iPhone & iPad.
> Search **"OpticDrill: Schulte Table"** on the App Store 👇
>
> #visualspeed #wordsearch #schultetable #focus #studytips #braintraining #iosapp

---

## 4. パックB：ターゲット悩み別フック A/Bテスト（16本・`promo/hooks/`）

冒頭コピーを4つの明確な悩み軸（**資格・勉強 / 仕事・資料 / スマホ脳・集中力 / 広告疲れ**）に差し替え、どの訴求が最もインストールに効くかを検証するA/Bテスト用セットです。

| 切り口 | 日本語版（各2本） | 英語版（各2本） | ターゲット層 |
| --- | --- | --- | --- |
| **資格・受験勉強** | `hooks/hook-study-schulte-ja.mp4`<br>`hooks/hook-study-digest-ja.mp4` | `hooks/hook-study-schulte-en.mp4`<br>`hooks/hook-study-digest-en.mp4` | 受験生・資格勉強（TOEIC/簿記/公務員/MCAT/LSAT等） |
| **仕事・資料処理** | `hooks/hook-work-linesearch-ja.mp4`<br>`hooks/hook-work-digest-ja.mp4` | `hooks/hook-work-linesearch-en.mp4`<br>`hooks/hook-work-digest-en.mp4` | ビジネスパーソン・コンサル・エンジニア・管理職 |
| **スマホ脳・集中力リセット** | `hooks/hook-focus-speedcheck-ja.mp4`<br>`hooks/hook-focus-flash-ja.mp4` | `hooks/hook-focus-speedcheck-en.mp4`<br>`hooks/hook-focus-flash-en.mp4` | ショート動画疲れ・集中力低下を感じている層 |
| **広告ゼロ・硬派設計** | `hooks/hook-noads-schulte-ja.mp4`<br>`hooks/hook-noads-digest-ja.mp4` | `hooks/hook-noads-schulte-en.mp4`<br>`hooks/hook-noads-digest-en.mp4` | 既存脳トレアプリの30秒広告や誇大IQ広告に疲れた層 |

---

## 5. パックC：グローバル8言語（計32本：`promo/global/` 24本 ＋ `promo/app-previews/` 8本）

v1.0.3 で新規対応した全8言語すべてについて、**実機シミュレータ上で各言語に完全ローカライズされたUI**を収録し、各国語フォント（AppleSDGothicNeo / PingFang SC / PingFang TC / SF Pro）で書き出しています。

| 言語（Locale） | 5×5 シュルテ | 難易度階段 3×3→6×6 | 全8種目ダイジェスト | Apple公式 App Preview（886×1920 / 30fps） |
| --- | --- | --- | --- | --- |
| **韓国語 (`ko`)** | `global/schulte-ko.mp4` | `global/difficulty-ladder-ko.mp4` | `global/teaser-digest-ko.mp4` | `app-previews/app-preview-iphone-ko.mp4` |
| **簡体字中国語 (`zh-Hans`)** | `global/schulte-zh-Hans.mp4` | `global/difficulty-ladder-zh-Hans.mp4` | `global/teaser-digest-zh-Hans.mp4` | `app-previews/app-preview-iphone-zh-Hans.mp4` |
| **繁体字中国語 (`zh-Hant`)** | `global/schulte-zh-Hant.mp4` | `global/difficulty-ladder-zh-Hant.mp4` | `global/teaser-digest-zh-Hant.mp4` | `app-previews/app-preview-iphone-zh-Hant.mp4` |
| **スペイン語 (`es-ES`)** | `global/schulte-es-ES.mp4` | `global/difficulty-ladder-es-ES.mp4` | `global/teaser-digest-es-ES.mp4` | `app-previews/app-preview-iphone-es-ES.mp4` |
| **フランス語 (`fr-FR`)** | `global/schulte-fr-FR.mp4` | `global/difficulty-ladder-fr-FR.mp4` | `global/teaser-digest-fr-FR.mp4` | `app-previews/app-preview-iphone-fr-FR.mp4` |
| **ドイツ語 (`de-DE`)** | `global/schulte-de-DE.mp4` | `global/difficulty-ladder-de-DE.mp4` | `global/teaser-digest-de-DE.mp4` | `app-previews/app-preview-iphone-de-DE.mp4` |
| **ブラジルポルトガル語 (`pt-BR`)** | `global/schulte-pt-BR.mp4` | `global/difficulty-ladder-pt-BR.mp4` | `global/teaser-digest-pt-BR.mp4` | `app-previews/app-preview-iphone-pt-BR.mp4` |
| **イタリア語 (`it`)** | `global/schulte-it.mp4` | `global/difficulty-ladder-it.mp4` | `global/teaser-digest-it.mp4` | `app-previews/app-preview-iphone-it.mp4` |

### 各国語コピペ用キャプション（代表ハッシュタグ付き）

- **한국어 (`ko`)**: `5×5 슐테 테이블, 1부터 25까지 몇 초 만에 찾으시나요? 👀 하루 10분 광고 없는 시각·집중력·기억력 8종 드릴! App Store에서 "OpticDrill: 슐테 테이블"을 검색해 무료로 도전해 보세요 👇 #슐테테이블 #집중력훈련 #두뇌트레이닝 #속독 #공부법 #아이폰앱`
- **简体中文 (`zh-Hans`)**: `5×5 舒尔特方格，你能几秒内从1点到25？👀 每天10分钟，无广告8项视觉搜索·瞬时记忆·逻辑训练！在 App Store 搜索“OpticDrill: 舒尔特方格”免费挑战 👇 #舒尔特方格 #专注力训练 #大脑训练 #记忆力 #学习效率 #iPhone应用`
- **繁體中文 (`zh-Hant`)**: `5×5 舒爾特方格，你幾秒內能從1點到25？👀 每天10分鐘，無廣告8項視覺搜尋・瞬時記憶・邏輯訓練！在 App Store 搜尋「OpticDrill: 舒爾特方格」免費挑戰 👇 #舒爾特方格 #專注力訓練 #腦力訓練 #記憶力 #學習方法 #iPhoneApp`
- **Español (`es-ES`)**: `¿En cuántos segundos completas la Tabla de Schulte 5×5 del 1 al 25? 👀 10 minutos al día, 8 ejercicios visuales y de memoria sin anuncios. Busca "OpticDrill: Tabla de Schulte" en la App Store 👇 #tabladeschulte #concentracion #entrenamientomental #lecturarapida #memoria #appios`
- **Français (`fr-FR`)**: `En combien de secondes finis-tu le Tableau Schulte 5×5 de 1 à 25 ? 👀 10 min par jour, 8 exercices visuels & mémoire sans publicité. Cherche « OpticDrill: Tableau Schulte » sur l'App Store 👇 #tableauschulte #concentration #entrainementcerebral #lecturerapide #memoire #appios`
- **Deutsch (`de-DE`)**: `Wie schnell schaffst du die 5×5 Schulte-Tabelle von 1 bis 25? 👀 10 Minuten täglich, 8 werbefreie Fokus- & Gedächtnis-Übungen. Suche „OpticDrill: Schulte-Tabelle“ im App Store 👇 #schultetabelle #konzentration #gehirnjogging #schnelllesen #fokus #iosapp`
- **Português (`pt-BR`)**: `Em quantos segundos você completa a Tabela Schulte 5×5 de 1 a 25? 👀 10 min por dia, 8 treinos de visão, foco e memória sem anúncios. Busque "OpticDrill: Tabela Schulte" na App Store 👇 #tabelaschulte #foco #treinocerebral #leituradinamica #memoria #appios`
- **Italiano (`it`)**: `In quanti secondi completi la Tabella Schulte 5×5 da 1 a 25? 👀 10 min al giorno, 8 esercizi visivi e di memoria senza pubblicità. Cerca "OpticDrill: Tabella Schulte" su App Store 👇 #tabellaschulte #concentrazione #allenamentomentale #letturaveloce #memoria #appios`

---

## 6. パックD：横長16:9 ＆ 正方形1:1 フィード動画（6本・`promo/wide-square/`）

縦型ショートだけでなく、**YouTube本編・公式LP・X（旧Twitter）固定ポスト・Instagram正方形フィード・Threads・Product Hunt** に最適化された2カラム・プレミアムレイアウトです。

| # | 日本語版 | 英語版 | 規格 | 推奨用途 |
| --- | --- | --- | --- | --- |
| 1 | `wide-square/trailer-wide-16x9-ja.mp4` | `wide-square/trailer-wide-16x9-en.mp4` | `1920×1080 / 60fps` | YouTube公式トレーラー・LPヒーロー動画・X固定ポスト・Product Hunt |
| 2 | `wide-square/feed-square-1x1-schulte-ja.mp4` | `wide-square/feed-square-1x1-schulte-en.mp4` | `1080×1080 / 60fps` | Xタイムライン・Instagramフィード・Threads・LinkedIn（5×5シュルテ特化） |
| 3 | `wide-square/feed-square-1x1-digest-ja.mp4` | `wide-square/feed-square-1x1-digest-en.mp4` | `1080×1080 / 60fps` | Xタイムライン・Instagramフィード・Threads（全8種目ダイジェスト） |

### コピペ用ポスト文（X / LinkedIn / Threads 向け）

**日本語（X 固定ポスト向け・`trailer-wide-16x9-ja.mp4` 添付）**
> 「本を読むのが遅い」「資料に目が追いつかない」「スマホ見すぎで集中が切れる」
>
> 1日10分で“見る・見分ける・覚える・判断する”を鍛える、広告ゼロの視覚＆処理速度ドリルアプリ **「シュントレ」** を作りました。
>
> ✅ シュルテテーブル・一行サーチ・瞬間記憶など全8種目
> ✅ 30秒実力チェック＆週1回の同条件ベンチマークで成長を数値化
> ✅ 30秒動画広告ゼロ・iPhone / iPad対応・無料から開始可能
>
> App Store で「シュントレ」と検索、またはリプ欄のリンクからどうぞ👇

**English (X / Product Hunt / LinkedIn — attach `trailer-wide-16x9-en.mp4`)**
> Tired of brain-training apps packed with 30-second video ads and fake IQ scores?
>
> Meet **OpticDrill: Schulte Table** — an ad-free iPhone & iPad app built around 8 structured drills for visual search, flash memory, verification speed & rapid logic.
>
> - 10-minute daily routine + instant 30-second speed check
> - Weekly identical-condition benchmark to measure real speed gains
> - Zero video ads, zero gimmicks — free to start
>
> Search **"OpticDrill: Schulte Table"** on the App Store 👇

---

## 7. 推奨・初月30日ローテーション運用プラン

1. **Week 1（ローンチ・認知獲得）**: X固定ポストに `trailer-wide-16x9`、App Store Connect 10言語すべてに `app-preview-iphone-*` を登録。ショートは `teaser-digest` → `realtime-schulte` → `difficulty-ladder` の順で投下。
2. **Week 2（コメント・保存ブースト）**: `interactive/`（3秒カウントダウンクイズ4種）を隔日投稿し、コメント欄で正答率・タイム報告を回してアルゴリズムを回す。
3. **Week 3（ターゲット悩みA/Bテスト）**: `hooks/` の4切り口（資格・仕事・集中力・広告なし）を同時間帯に投下し、再生完了率とプロフィール遷移率トップ2を特定。
4. **Week 4（差別化＆海外展開）**: `variants/`（漢字/英単語・30秒チェック・ベンチマーク）と `global/` 8言語を各国アカウント・多言語ハッシュタグで展開。
