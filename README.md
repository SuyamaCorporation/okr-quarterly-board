# OKR 四半期ボード
- rank: 454
- category: K-productivity
- track: practical
- 概要: Objective 最大 3 件 × Key Results 最大 5 件を四半期ごとに管理。KR ごとに進捗 (0-100%) スライダと信頼度 3 段階（赤/黄/緑）を入力すると、四半期スコア (0.00-1.00) が KR 進捗の単純平均で自動算出される。Q1-Q4 + 年度切替 + CSV エクスポート対応。

## 使い方
1. 年度と四半期 (Q1-Q4) を選択。
2. 「+ Objective 追加」で目標カードを追加（初期 KR 3 件付き、最大 3 Objective × 5 KR）。
3. 各 KR の進捗スライダと信頼度（赤/黄/緑）を設定 → サマリのスコアが即時更新。
4. 「CSV エクスポート」で当該四半期分を CSV ダウンロード。
5. 内容は四半期 + 年度別に localStorage 保存され、4Q 分以上の履歴を保持できる。

## 仕様
- 静的 SPA・Tailwind CDN・localStorage 永続化
