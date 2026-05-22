# 講義音声ノートAI

大学の講義や自習の録音から、**文字起こし・要約・要点**を自動で生成するスマホ対応Webアプリ。

Gemini API を使い、フロントエンドだけ（HTML/CSS/JS）で動作します。  
GitHub Pages で公開できる構成です。

-----

## 機能

- 🎙️ 音声ファイル → **文字起こし**（全文）
- 📋 文字起こし → **要約**（3行）
- ✅ 文字起こし → **要点**（3〜5個の箇条書き）
- 📱 スマホ対応（レスポンシブ）
- 🔑 Gemini APIキーは端末内に保存（外部送信なし）

-----

## 使い方

### 1. Gemini APIキーを取得する

1. [Google AI Studio](https://aistudio.google.com/apikey) にアクセス
1. Googleアカウントでログイン
1. 「**Create API key**」をクリック
1. 表示されたキーをコピー

⚠️ APIキーは**秘密情報**です。他人と共有しない・GitHubに直接書かない。

### 2. アプリを開く

#### A. ローカルで動かす場合

`index.html` をブラウザで開くだけ。

#### B. GitHub Pages で公開する場合

下記「GitHub Pages で公開する手順」を参照。

### 3. アプリ内でキーを入力

1. アプリ上部の「🔑 Gemini APIキー設定」を開く
1. 取得したAPIキーを貼り付け
1. 「保存」をクリック（端末内の localStorage に保存される）

### 4. 音声を投入

1. 講義名（任意）を入力
1. 音声ファイルを選択（mp3 / m4a / wav 等）
1. 「▶ 実行」を押す
1. 文字起こし → 要約 → 要点 が順に表示される

-----

## 推奨ファイル

|項目  |推奨                        |
|----|--------------------------|
|音声形式|mp3 / m4a / wav           |
|長さ  |**30秒〜2分**（まずは短く）         |
|サイズ |**20MB以下**（inline_data 上限）|
|内容  |個人情報・機密音声は使用しない           |

-----

## GitHub Pages で公開する手順

### Step 1: GitHubに新規リポジトリを作成

1. <https://github.com> にログイン
1. 右上の「+」→「New repository」
1. リポジトリ名を入力（例: `lecture-audio-ai`）
1. 「Public」を選択
1. 「Create repository」

### Step 2: ファイルをアップロード

1. 作ったリポジトリのページで「**uploading an existing file**」リンクをクリック
1. このフォルダの中身を全部ドラッグ＆ドロップ
- `index.html`
- `README.md`
- `docs/` フォルダ
- `screenshots/` フォルダ
1. 「Commit changes」をクリック

### Step 3: Pages を有効化

1. リポジトリの「**Settings**」タブ
1. 左メニューから「**Pages**」
1. 「Source」を「**Deploy from a branch**」に設定
1. 「Branch」を「**main**」、フォルダを「**/ (root)**」にして「Save」
1. 数分待つと、URLが表示される（例: `https://ユーザー名.github.io/リポジトリ名/`）

### Step 4: スマホでアクセス

表示されたURLをスマホで開いて動作確認。

-----

## ファイル構成

```
講義音声ノートAI/
├── index.html              ← アプリ本体（HTML/CSS/JS）
├── README.md               ← このファイル
├── docs/
│   ├── SPEC.md             ← 仕様書
│   ├── API_NOTES.md        ← Gemini API 公式URL・制限・エラー対応
│   ├── TESTCASES.md        ← テスト観点と結果
│   ├── STATUS.md           ← 現在地・詰まり記録
│   └── PROMPTS.md          ← 開発中に使った重要プロンプト
└── screenshots/            ← 動作証跡（自分で追加）
```

-----

## トラブルシューティング

### APIキーが効かない（401 / 403）

- キーをもう一度確認（前後の空白なし）
- [AI Studio](https://aistudio.google.com/apikey) で再発行
- そのキーで Gemini API が有効化されているか確認

### 400 エラーで動かない

- 音声ファイルが大きすぎないか（20MB以下か）
- 音声形式が対応しているか（mp3 / m4a / wav 等）
- まずは短い音声（30秒〜1分）で試す

### 「モデルが見つかりません」エラー

- `index.html` の `MODEL` 変数が公式の現行モデル名か確認
- [公式モデル一覧](https://ai.google.dev/gemini-api/docs/models?hl=ja) で最新を確認

### 何も起きない

- ブラウザの開発者ツール（F12）→ Console でエラーを確認
- 詰まったら `docs/STATUS.md` のテンプレを使ってAIに相談

-----

## 注意事項

- **APIキーは絶対にGitHubリポジトリに直接書かない**（コードに埋め込まない）
- 個人情報・機密の音声をアップロードしない
- 提出物のスクショに個人情報を写さない
- このアプリは研修課題用です。実運用には認証・サーバー側API管理を追加してください

-----

## ライセンス

研修課題のため特に指定なし。