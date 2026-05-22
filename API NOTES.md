# API_NOTES.md — Gemini API 連携メモ

## 公式ドキュメント（必ずここから情報を取る）

- **モデル一覧（最重要）**：<https://ai.google.dev/gemini-api/docs/models?hl=ja>
- **音声入力ガイド**：<https://ai.google.dev/gemini-api/docs/audio>
- **API リファレンス**：<https://ai.google.dev/api/generate-content>
- **APIキー取得**：<https://aistudio.google.com/apikey>

-----

## 使用するモデル

**`gemini-2.5-flash`** を使用。

理由：

- 音声入力に対応
- 高速・低コスト
- 公式の現行Models一覧に記載されている

⚠️ AIが `gemini-1.5-flash` 等の**古いモデル名**を提案することがあるが、公式ドキュメントの最新Modelsから選ぶこと。動かないモデルを使うとエラーになる。

-----

## エンドポイント

```
POST https://generativelanguage.googleapis.com/v1beta/models/{MODEL}:generateContent?key={API_KEY}
```

-----

## リクエスト形式（音声入力 / inline data）

```json
{
  "contents": [{
    "parts": [
      { "text": "文字起こししてください" },
      {
        "inline_data": {
          "mime_type": "audio/mpeg",
          "data": "<base64エンコードした音声バイナリ>"
        }
      }
    ]
  }]
}
```

### 対応MIMEタイプ（音声）

- `audio/mpeg`（mp3）
- `audio/wav`
- `audio/mp4`（m4a）
- `audio/webm`
- `audio/ogg`
- `audio/aac`
- `audio/flac`

-----

## リクエスト形式（テキストのみ）

```json
{
  "contents": [{
    "parts": [{ "text": "要約してください: ..." }]
  }]
}
```

-----

## レスポンス形式

```json
{
  "candidates": [{
    "content": {
      "parts": [{ "text": "<生成されたテキスト>" }]
    }
  }]
}
```

取り出し方：`data.candidates[0].content.parts[0].text`

-----

## 制限（重要）

|項目                |値                    |
|------------------|---------------------|
|inline_data の最大サイズ|約 **20MB**           |
|それ以上の音声           |**Files API** を使う必要あり|
|推奨音声長             |短く（30秒〜2分）           |
|レート制限             |プラン別、公式参照            |

**今回のアプリでは inline_data 方式のみ使用**（20MB以下が前提）。

-----

## エラーコードと対応

|HTTP|原因                |対応                  |
|----|------------------|--------------------|
|400 |リクエスト形式ミス、ファイル大きすぎ|短い音声で試す、JSON構造を確認   |
|401 |APIキー無効           |キーを再発行して再設定         |
|403 |API有効化されていない      |Google AI Studio で確認|
|429 |レート制限超過           |時間を空けて再試行           |
|500 |サーバーエラー           |再試行                 |

-----

## 取得済みAPIキーの取り扱い

- **GitHubに直接書かない**
- **localStorage に保存**（端末内のみ）
- 公開リポジトリに残さない
- 開発時、コミット前に `git diff` で確認