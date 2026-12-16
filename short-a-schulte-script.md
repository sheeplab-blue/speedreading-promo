# ショート動画 企画A：シュルテテーブル挑戦型（v4 最終決定版・台本＆SNS投稿テンプレート）

- **公開前提**: **v1.0.3（新ブランド名 `シュントレ` / `OpticDrill: Schulte Table` 反映版）が App Store で公開された後に投稿すること**。
- **フォーマット**: 縦型 9:16（**1080×1920 / 60fps** / H.264 / AAC 48kHz）
- **尺**: 約 19.4 秒（プレイ 10.4秒 ＋ リザルト 4.2秒 ＋ エンドカード 4.8秒）
- **v4 での仕上げポイント（Museさん・Grok・Claude 全指摘対応済み）**:
  - **終了ボタンアイコン**: アプリ本体（`GameChrome.swift`）の `house.fill` → `checkmark`（`✓ 終了` / `✓ Finish`）へ修正して実機再録画済み（v1.0.2 でアプリ側も反映予定）
  - **カウンター同期**: 実録画の5×5盤面25セルの色変化をピクセル検出し、HUDカウンター＆SEを **0フレームズレで完全同期**
  - **エンドカード検索窓**: 公式ストア名に完全一致（JP：`App Storeで「シュントレ」` ／ EN：`OpticDrill: Schulte Table`）
  - **音量強化（SEのみ方針維持）**: 正しい正規化＋音圧マスタリングで平均 **-18.5 dB / 最大 -0.5 dB** まで大幅強化（旧 -33.0 dB から +14.5 dB 改善）。SNS投稿時にトレンドBGMを 15〜25% 程度で重ねると最も映えます。
  - **SNSセーフゾーン**: エンドカード全要素を Y=240〜1118（下端 42%・右端 135px 完全クリア）に配置
  - **アプリ内タイトル**: 日本語版は実アプリ・動画とも「**順番タッチ**」（「瞬読」表記は一切なし）
- **書き出し原本ファイル（1080×1920・無圧縮劣化なし）**:
  - 日本語版: `promo/schulte-challenge-ja.mp4`
  - 英語版: `promo/schulte-challenge-en.mp4`

---

## タイムライン台本（日本語版・19.4秒）

| 時間 | 画面・モーション演出 | メインテロップ | サブテロップ | 音響演出 |
| --- | --- | --- | --- | --- |
| 0.0〜3.6秒 | 0秒目から即 5×5 盤面タップ開始（1→9）＋ `3.5× SPEED` ライブHUD（0フレーム同期）・タップ波紋 | 5×5の数字、1→25 | 順番に目で追える？ | ソフトサブ＋強化ペンタトニックSE |
| 3.6〜7.8秒 | 中盤（10→18 タップ）＋ 排他フェーズ見出し切替 | 視線は中央に固定 | 目の端で次をキャッチ | 極薄エアスウッシュ＋上昇ペンタトニックSE |
| 7.8〜10.4秒 | 終盤（19→25 スパート） | ラスト 20 → 25 | 最後までついてこられた？ | 極薄エアスウッシュ＋高音ペンタトニックSE |
| 10.4〜14.6秒 | クリア結果画面（4.2秒ホールド：37.4秒 / 反応時間 1.50 / ミス0 / `✓ 終了`）＋ パーティクルバースト＋HUD `COMPLETE` | あなたなら37.4秒切れる？ | 1日10分で視覚・処理速度を鍛える | Cmaj9 シマー・アルペジオ |
| 14.6〜19.4秒 | セーフゾーン完全対応エンドカード（4.8秒：アイコンシマー→タイトル→3連ガラスカード→App Store検索バー2回シマー） | シュントレ | 速読基礎・脳トレ・ビジョントレ ／ App Storeで「シュントレ」 ／ 無料で今すぐ挑戦 → 記録をコメントで！ | スウッシュ＋シマーベル |

### 日本語 SNS 投稿キャプション案（v1.0.3 公開後・TikTok / Reels / Shorts / X）
> あなたなら 37.4 秒を切れる？👀（動画は 3.5 倍速デモ）
>
> 怪しい速読テクニックじゃなく、
> 「見る・見分ける・覚える」の基礎スピードを
> 1日10分の数字ドリルで鍛えるアプリを作りました。
>
> ・全8種目（順番タッチ／一行サーチ／スピードチェック／瞬間記憶など）
> ・反応時間まで記録＆レベル自動調整
> ・広告なし・無料プランで毎日6種目のメニューや順番タッチを遊べます（上級解放等はプレミアム）
>
> App Store で「シュントレ」で検索、またはプロフィールリンクから挑戦してみてください！
> 自分のタイムが出たらコメントで教えてください👇
>
> #脳トレ #速読 #資格勉強 #集中力 #シュルテテーブル #勉強法 #個人開発 #iPhoneアプリ

---

## Timeline Script (English Version · 19.4s)

| Time | Visual & Motion | Top Headline | Subtitle | Audio |
| --- | --- | --- | --- | --- |
| 0.0–3.5s | Instant 5×5 Schulte Table tap start at 0.0s (1→9) + `3.5× SPEED` live HUD (0-frame synced) & shockwaves | Track 1 to 25 | without losing focus | Soft sub + mastered pentatonic SE |
| 3.5–7.7s | Mid-game (10→18) + exclusive headline transition | Keep your gaze centered | Spot the next number peripherally | Subtle air whoosh + ascending pentatonic SE |
| 7.7–10.4s | Final sprint (19→25) | Final stretch — 20 to 25 | Still keeping up? | Subtle air whoosh + high-register SE |
| 10.4–14.6s | Result screen (4.2s hold: 37.5s, reaction time 1.50s, 0 misses, `✓ Finish`) + particle burst + `COMPLETE` HUD | Can you beat 37.5s? | Sharpen visual speed in 10 min a day | Cmaj9 shimmer arpeggio |
| 14.6–19.4s | Safe-zone staggered end card (4.8s: icon shimmer → title → 3 glass cards `Free to Play` → `SEARCH ON THE APP STORE` / `OpticDrill: Schulte Table`) | OpticDrill: Schulte Table | Focus, Memory & Visual Speed · Search on the App Store · Try it free — drop your best time in the comments | Soft whoosh + shimmer bell |

### English Social Caption (Post after v1.0.3 goes live · TikTok / Reels / Shorts / X)
> Think you can beat 37.5 seconds? 👀 (3.5× speed preview)
>
> I built an ad-free iPhone & iPad app for structured visual speed, focus, and memory drills — including Schulte Table, Line Search, Same or Different, Flash Memory, and 4 more drills with reaction-time tracking.
>
> Free daily 6-drill routine & Schulte Table practice included (advanced levels & all standalone drills via optional Pro).
> Search **"OpticDrill: Schulte Table"** on the App Store (link in bio) and try it yourself — drop your best time in the comments 👇
>
> #schultetable #braintraining #focus #visualspeed #productivity #studytips #iosapp #indiedev
