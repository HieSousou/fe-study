# 資格 Study 0.5

## 資格追加
`data/qualifications.json` に id, name, short, description, status (`ready` または `planned`) を登録。`data/<id>/config.json` に id, name, short, theme (#RRGGBB), categories (name と children の文字列配列), files (同フォルダ内のJSONファイル名) を記載する。必要に応じて catalogTitle, catalogSource, catalogDescription を設定する。資格名・分野は設定から生成。登録は手動。資格ごとの保存キーは `study-platform-v1:<id>`。

各データファイルは `terms`, `catalog`, 任意の `questions` の配列を持つ。空の場合も terms と catalog は空配列とする。terms の各行は id, group, area, cat, name, full, desc, detail, example。自動出題をする場合は options に正解の用語IDを含む重複しない4用語IDを指定する（または group に4用語を置く）。自動出題が不要なら autoQuiz:false。旧IDは変更しない。catalog は name, area, cat, 任意の page。

独自四択問題の例（ファイルの questions 配列内）:
```json
{"id":"boki-001","type":"single","area":"商業簿記","cat":"商品売買","title":"売上総利益","prompt":"売上高50万円、売上原価30万円。売上総利益は？","choices":[{"id":"a","label":"20万円","explanation":"50−30＝20万円。"},{"id":"b","label":"30万円","explanation":"売上原価の金額。"},{"id":"c","label":"50万円","explanation":"売上高の金額。"},{"id":"d","label":"80万円","explanation":"売上高に原価を足している。"}],"correctId":"a","explanation":"売上総利益＝売上高−売上原価。","example":"50万円−30万円＝20万円。"}
```
任意の tid に用語IDを指定することで用語と紐付け可能。現時点で実装済みの問題形式は四択のみ。数値入力・仕訳・複数選択などは将来の追加実装が必要。

## 共通機能
app.js: 資格選択、データ読込、保存、演習・用語集、画面制御。charts.js: 集計とSVG/CSSグラフ、ダッシュボード表示設定。style.css: 共通スタイル。外部CDN不要。履歴は q, a, at, elapsed を保持し、資格IDは保存領域で区別。以前の履歴の回答時間は不明。新規の回答時間は問題画面の表示から回答までの経過秒（離席を含む概算）。日別グラフは直近最大30日、カレンダーは直近最大90日。期間指定は集計に反映。分野タップは指定分野の演習設定へ、日付・苦手問題タップは絞り込んだ履歴へ。表示順は各タブ内に反映。レーダーは3〜10分野のみ表示し、未回答は0%と見なさない。
