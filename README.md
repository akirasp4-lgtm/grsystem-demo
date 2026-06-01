# grsystem-demo

GRシステム **営業デモ用ショーケース**（静的サイト / GitHub Pages 配信）。

6/19 営業デモで「業務がぜんぶスマホ（LINE＋Web）で回る」様子を見せるための、**サーバー不要・サンプルデータで動く**デモ画面群。

## 公開URL（GitHub Pages）

| 画面 | URL |
|---|---|
| トップ（ハブ） | `https://akirasp4-lgtm.github.io/grsystem-demo/` |
| 📅 予定管理 | `https://akirasp4-lgtm.github.io/grsystem-demo/schedule/` |

## 構成

```
grsystem-demo/
  index.html        … デモのトップ（各見せ場へのハブ）
  schedule/         … 📅 予定管理（見せ場・本体）
    index.html      … 本番 gr-car-schedule をコピーし、データ取得をローカルモックに差し替えた静的版
    manifest.json   … PWA マニフェスト（デモ用に名称変更）
    icon.png / icons/
  (今後) expense/    … 💰 経費精算の見せ場（予定地。未実装）
```

## 設計メモ（なぜこの作りか）

- **位置づけ**: 19日デモ計画で予定管理は「見せ場」（本物そっくりの画面を見せる枠。車管理・不動産は"本物"）。
- **静的＝バックエンド無し**: 本番 `gr-car-schedule`（GAS+スプレッドシート）の `index.html` を流用し、
  データ取得関数 `postToGas()` を**ローカルのデモデータ応答モック**に差し替え。`fetch` もトークン入力も無し。
  → **客前で落ちない・本番データに触れない**。
- **デモ予定は今日基準で自動生成**（`demoSched_(offsetDays, ...)`）。いつ開いても"今っぽい"予定が並ぶ。
  内容は架空の「デモ建設株式会社」の社用車3台（ハイエース／軽トラ／ダンプ）に統一。LINE車両管理デモと世界観を合わせてある
  （例：ダンプの車検が約7日後、軽トラの保険更新が約14日後）。
- **追加/編集/削除も動く**: モックがメモリ上で反映するので、デモ中に「予定を足す」操作まで見せられる。**リロードで初期状態に戻る**。

## 編集の入口

- デモ予定の中身 … `schedule/index.html` の `DEMO_SCHEDULES`（`// ====== Data loading (DEMO ...` のあたり）
- 見た目・操作（カレンダー/モーダル/スワイプ）… 本番 gr-car-schedule と同じコードなので、本番側の知見がそのまま使える

## 由来 / 関連

- 流用元: `GRCMSオプション機能/calendar/gr-car-schedule/`（本番 予定管理PWA）
- デモ全体計画: `GRHUB/19日デモ_台本と計画.md`、`GRHUB/セッション1_デモGRCMS構築手順.md`
- ⚠️ 本番 `gr-car-schedule` には一切変更を加えていない（これは独立したコピー）。
