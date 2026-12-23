# 設定ファイル

`~/.todorc.json` に設定を書きます。環境変数 `TODO_CONFIG` で場所を変えることもできます。

```json
{
  "dataPath": "~/.todo/tasks.json",
  "dateFormat": "YYYY-MM-DD",
  "color": true,
  "language": "ja"
}
```

| キー | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `dataPath` | string | `~/.todo/tasks.json` | 保存先 |
| `dateFormat` | string | `YYYY-MM-DD` | 日付の表示形式 |
| `color` | boolean | `true` | 色付き表示 |
| `language` | string | `ja` | 表示言語 |
