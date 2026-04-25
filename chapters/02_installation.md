# 第2章: インストールとセットアップ

[← 目次に戻る](../README.md) | [← 第1章](./01_what_is_claude_code.md)

---

## 2.1 必要なもの

Claude Code を使うには以下が必要です：

| 必要なもの | 説明 |
|---|---|
| パソコン | Mac / Windows / Linux |
| Node.js | JavaScript の実行環境（後で説明） |
| Anthropic APIキー | Claude を使うための「鍵」 |
| インターネット接続 | AIと通信するため |

---

## 2.2 ステップ1: Node.js のインストール

Claude Code は Node.js 上で動きます。まずはこれをインストールしましょう。

### Node.js とは？

> JavaScriptをパソコン上で動かすための仕組みです。ブラウザなしでJavaScriptを実行できます。

### インストール手順

**公式サイトからダウンロード：**

```
https://nodejs.org/
```

- **LTS版（推奨）** をダウンロード
- ダウンロードしたファイルをダブルクリックしてインストール
- 「Next」を押し続ければOK

### インストール確認

ターミナル（Macは「ターミナル」、Windowsは「コマンドプロンプト」）を開いて：

```bash
node --version
```

こんな結果が出れば成功：

```
v22.0.0
```

（バージョン番号は異なっていても大丈夫）

---

## 2.3 ステップ2: Claude Code のインストール

Node.js がインストールできたら、Claude Code を入れます。

ターミナルで以下を実行：

```bash
npm install -g @anthropic-ai/claude-code
```

### よくあるエラーと対処法

**エラー: `EACCES: permission denied`**
```bash
# Macの場合
sudo npm install -g @anthropic-ai/claude-code
```

**エラー: `npm: command not found`**
→ Node.jsのインストールが完了していません。2.2をやり直してください。

### インストール確認

```bash
claude --version
```

バージョン番号が表示されれば成功！

---

## 2.4 ステップ3: APIキーの取得

Claude Codeを使うには Anthropic の APIキーが必要です。

### APIキーとは？

> サービスを利用するための「秘密の合言葉」のようなものです。  
> 自分専用のキーがあることで、あなたの使用量が管理され、課金も正確に行われます。

### 取得手順

1. **Anthropic のコンソールにアクセス**
   ```
   https://console.anthropic.com/
   ```

2. **アカウント作成またはログイン**
   - 「Sign Up」からメールアドレスで登録

3. **APIキーの作成**
   - 左メニューの「API Keys」をクリック
   - 「Create Key」ボタンをクリック
   - キーの名前を入力（例：`my-claude-code`）
   - 生成されたキーをコピー（**この画面でしか見られません！**）

4. **課金設定（必要に応じて）**
   - 左メニューの「Billing」から支払い方法を登録
   - 無料枠がある場合もあるので確認してみてください

### APIキーの例（架空のもの）

```
sk-ant-api03-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

`sk-ant-` で始まる長い文字列です。

---

## 2.5 ステップ4: Claude Code の初期設定

ターミナルで `claude` コマンドを実行すると、初回は設定が始まります：

```bash
claude
```

### 初回起動の流れ

```
Welcome to Claude Code!

? Enter your Anthropic API key: 
```

ここにAPIキーを貼り付けて Enter を押します。

```
? Choose your preferred language: 
  > Japanese
    English
    (その他の言語)
```

言語を選択します。

```
✓ Setup complete! Claude Code is ready to use.
```

これで準備完了です！

---

## 2.6 別の方法: 環境変数で設定する

毎回APIキーを入力するのが面倒な場合、環境変数に設定できます。

### Mac / Linux の場合

```bash
# .bashrc または .zshrc に追加
export ANTHROPIC_API_KEY="sk-ant-api03-xxxx..."
```

ターミナルを再起動するか：
```bash
source ~/.zshrc
```

### Windows の場合

コマンドプロンプト（管理者として実行）：
```cmd
setx ANTHROPIC_API_KEY "sk-ant-api03-xxxx..."
```

---

## 2.7 動作確認

以下のコマンドでClaudeが応答するか確認：

```bash
claude "こんにちは！テストです"
```

こんな感じで返答が来れば完璧：

```
こんにちは！Claude Code のテストですね。
正常に動作しています。何かお手伝いできることはありますか？
```

---

## 2.8 VS Code との連携（オプション）

プログラムを書く人気のエディタ「VS Code」と連携できます。

### VS Code 拡張機能のインストール

1. VS Code を開く
2. 左サイドバーの拡張機能アイコンをクリック
3. 「Claude Code」で検索
4. インストール

これで VS Code からも Claude Code が使えるようになります。

---

## 2.9 トラブルシューティング

### よくある問題

**Q: `claude: command not found` と表示される**
```bash
# Node.jsのパスが通っているか確認
which node
# Claude Codeを再インストール
npm install -g @anthropic-ai/claude-code
```

**Q: APIキーが無効と言われる**
- キーをコピーするとき、前後にスペースが入っていないか確認
- APIキーの有効期限が切れていないか確認

**Q: ネットワークエラーが出る**
- インターネット接続を確認
- ファイアウォールやプロキシの設定を確認

---

## 2.10 まとめ

セットアップの手順を振り返ります：

```
1. Node.js をインストール
      ↓
2. npm install -g @anthropic-ai/claude-code
      ↓
3. Anthropic でAPIキーを取得
      ↓
4. claude コマンドを実行して初期設定
      ↓
5. 動作確認して完了！
```

---

**次の章へ →** [第3章: 基本的な使い方](./03_basic_usage.md)
