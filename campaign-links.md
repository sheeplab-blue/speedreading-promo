# App Store キャンペーン計測リンク ＆ シュルテ特化カスタムプロダクトページ（CPP）運用ガイド

**シュントレ / OpticDrill: Schulte Table**（App ID: `6845072444`）の SNS 流入（TikTok / YouTube Shorts / Instagram Reels / X）から App Store への転換率（CVR）を最大化し、どのSNS・どの企画からインストールと課金が発生したかを **App Store Connect（Appアナリティクス）** で正確に計測するための公式リンク集です。

---

## 1. シュルテ特化カスタムプロダクトページ（CPP）直リンク

SNS で反応が高い **シュルテテーブル動画（1→25 / 逆順 / おとり / 色ランダム / 6×6）** を見たユーザーを、**1枚目＝5×5シュルテ盤面＋App Preview動画** の専用ストアページへ直接着地させる URL です（全10言語対応・CPP ID: `e638c053-2bf4-4791-a20b-87ec3ef3ee45`）。

| ターゲット地域 | シュルテ特化 CPP 専用 URL（そのまま利用可） |
| --- | --- |
| **グローバル自動判定（推奨）** | `https://apps.apple.com/app/id6845072444?ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **米国・英語圏（`en-US`）** | `https://apps.apple.com/us/app/opticdrill-schulte-table/id6845072444?ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **日本（`ja`）** | `https://apps.apple.com/jp/app/id6845072444?ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |

> ※CPP は単独審査提出済みです。審査通過後から専用ページが表示されます（審査通過前にアクセスされた場合は自動で通常のストアページへフォールバックされるため、リンク切れの心配はありません）。

---

## 2. SNS別 App Analytics キャンペーン計測リンク（`pt` 差し替えテンプレ）

App Store Connect の **「Appアナリティクス」→「ソース」→「キャンペーン」** で確認できるご自身のプロバイダートークン（`pt=` の数字）を以下の `<YOUR_PT>` に当てはめるだけで、**「シュルテ特化CPPに着地 ＋ SNSチャネル別のDL数・課金額を1円単位で自動計測」** が同時に実現できます。

> **プロバイダートークン（`pt`）の10秒確認手順**:
> App Store Connect →「Appアナリティクス」→「OpticDrill: Schulte Table」→「ソース」タブ → 右上の「キャンペーンリンクを生成」を開くと `pt=123456789` の数値が表示されます。

| 設置場所（SNS / 言語） | キャンペーン名 (`ct`) | 計測＋シュルテ特化CPP 併用URL |
| --- | --- | --- |
| **YouTube Shorts（英語・主戦場）** | `yt_shorts_en_schulte` | `https://apps.apple.com/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=yt_shorts_en_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **YouTube Shorts（日本語）** | `yt_shorts_ja_schulte` | `https://apps.apple.com/jp/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=yt_shorts_ja_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **TikTok プロフィール（英語）** | `tiktok_en_schulte` | `https://apps.apple.com/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=tiktok_en_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **TikTok プロフィール（日本語）** | `tiktok_ja_schulte` | `https://apps.apple.com/jp/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=tiktok_ja_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **Instagram Reels（英語）** | `ig_reels_en_schulte` | `https://apps.apple.com/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=ig_reels_en_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **Instagram Reels（日本語）** | `ig_reels_ja_schulte` | `https://apps.apple.com/jp/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=ig_reels_ja_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **X / Twitter（英語）** | `x_en_schulte` | `https://apps.apple.com/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=x_en_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |
| **X / Twitter（日本語）** | `x_ja_schulte` | `https://apps.apple.com/jp/app/apple-store/id6845072444?pt=<YOUR_PT>&ct=x_ja_schulte&mt=8&ppid=e638c053-2bf4-4791-a20b-87ec3ef3ee45` |

---

## 3. v1.0.4 公開後に実施推奨の2施策（App Store Connect）

1. **プロダクトページ最適化（PPO / 公式A/Bテスト）**:
   - 今回作成した全10言語シュルテ1枚目スクショ（`cpp-01-schulte-*.png`）を使い、**現行（1枚目＝一行サーチ） vs テスト案（1枚目＝5×5シュルテ）** の50:50 A/Bテストを開始 → 検索流入の自然DL率が高い方を本番昇格。
2. **ゲーム・サブカテゴリ2枠目の追加**:
   - 次回バージョン（v1.0.5）下書きで、`GAMES_PUZZLE` に加えて `GAMES_CASUAL` または `GAMES_WORD` を設定し、カテゴリ別ランキングの露出枠を拡大。
