# 第4章: 主要機能ガイド

[← 目次に戻る](../README.md) | [← 第3章](./03_basic_usage.md)

---

## 4.1 機能一覧

Claude Code には多くの便利な機能があります。この章では主要な機能を詳しく紹介します。

| 機能 | できること |
|---|---|
| コード生成 | 要件からコードを自動生成 |
| コード解析 | 既存コードの理解と説明 |
| デバッグ | エラーの特定と修正 |
| Git連携 | バージョン管理の操作 |
| テスト | テストコードの生成と実行 |
| ファイル操作 | 複数ファイルの一括管理 |
| Web検索 | 最新情報の参照（設定が必要） |

---

## 4.2 機能1: コードの自動生成

### 要件を伝えるだけでコードができる

```
あなた: ユーザーの年齢を入力してもらい、
        20歳未満なら「未成年」、
        20歳以上65歳未満なら「成人」、
        65歳以上なら「シニア」と表示するPythonプログラムを作って

Claude: age_check.py を作成します。

        age = int(input("年齢を入力してください: "))
        
        if age < 20:
            print("未成年")
        elif age < 65:
            print("成人")
        else:
            print("シニア")
```

### 複数のファイルを一気に作る

```
あなた: シンプルなWebアプリの基本構造を作って。
        HTMLファイル、CSSファイル、JavaScriptファイルが必要

Claude: 3つのファイルを作成します：

        index.html   - メインのHTMLファイル
        style.css    - スタイルシート
        script.js    - JavaScriptファイル
        
        （それぞれ作成）
        
        完了しました！ブラウザでindex.htmlを開いて確認できます。
```

---

## 4.3 機能2: コードの解析と説明

### 難しいコードをわかりやすく説明してもらう

```
あなた: このコードが何をしているか教えて：

        def quicksort(arr):
            if len(arr) <= 1:
                return arr
            pivot = arr[len(arr) // 2]
            left = [x for x in arr if x < pivot]
            middle = [x for x in arr if x == pivot]
            right = [x for x in arr if x > pivot]
            return quicksort(left) + middle + quicksort(right)

Claude: このコードは「クイックソート」というアルゴリズムです。

        簡単に説明すると：
        1. リストが1個以下なら、そのまま返す（終了条件）
        2. 真ん中の値（pivot）を基準に選ぶ
        3. pivotより小さい値 → left（左）グループへ
        4. pivotと同じ値  → middle（中）グループへ
        5. pivotより大きい値 → right（右）グループへ
        6. 左・中・右を順番につなげて完成

        これを繰り返すことで、バラバラな数字が順番に並びます。
        
        例：[3, 1, 4, 1, 5] → [1, 1, 3, 4, 5]
```

### プロジェクト全体を理解してもらう

```
あなた: このプロジェクトの全体像を説明して

Claude: プロジェクトのファイルを分析します...

        このプロジェクトは「ショッピングカートアプリ」です。
        
        構造：
        ├── src/
        │   ├── app.py         ← メインのアプリケーション
        │   ├── models/
        │   │   ├── product.py  ← 商品データの管理
        │   │   └── cart.py    ← カートの管理
        │   └── utils/
        │       └── price.py   ← 価格計算のユーティリティ
        ├── tests/             ← テストファイル
        └── requirements.txt   ← 必要なライブラリの一覧
        
        主な機能：
        - 商品の追加・削除
        - 合計金額の計算
        - 消費税の計算
```

---

## 4.4 機能3: デバッグ（バグ修正）

### エラーメッセージを貼るだけ

```
あなた: このエラーを直して：

        Traceback (most recent call last):
          File "app.py", line 15, in <module>
            result = total / count
        ZeroDivisionError: division by zero

Claude: エラーの原因：countが0のときに割り算をしようとしています。

        app.py の15行目を修正します：
        
        修正前：
        result = total / count
        
        修正後：
        if count == 0:
            result = 0
        else:
            result = total / count
        
        これで0で割ることを防げます。
```

### 動かないコードをデバッグしてもらう

```
あなた: このコードを実行すると結果がおかしい。期待値は10なのに5しか返ってこない

Claude: コードを確認します...

        問題を発見しました。23行目の計算式が間違っています：
        
        現在: result = value * 0.5    ← 半分にしている
        正しい: result = value        ← そのままが正解
        
        修正します。
```

---

## 4.5 機能4: Git連携

### コミット（保存）をしてもらう

```
あなた: 今の変更をコミットして

Claude: 変更内容を確認します...

        変更されたファイル：
        - app.py（ログイン機能を追加）
        - models/user.py（ユーザーモデルを更新）
        
        コミットメッセージ案：
        「ユーザーログイン機能を追加」
        
        このメッセージでコミットしますか？
```

### プルリクエストを作ってもらう

```
あなた: 今の変更でプルリクエストを作って

Claude: 変更内容を整理して、プルリクエストを作成します...

        タイトル: ユーザー認証機能の追加
        
        概要:
        - ログイン/ログアウト機能
        - セッション管理
        - パスワードのハッシュ化
        
        プルリクエストを作成しました！
```

### ブランチ操作

```
あなた: feature/add-payment というブランチを作って移動して

Claude: git checkout -b feature/add-payment
        ブランチを作成して切り替えました。
```

---

## 4.6 機能5: テストコードの生成と実行

### テストコードを自動生成

```
あなた: calculate.py の関数全部にテストを書いて

Claude: calculate.py を読み込んでいます...

        test_calculate.py を作成します：

        import pytest
        from calculate import add, subtract, multiply, divide
        
        def test_add():
            assert add(2, 3) == 5
            assert add(-1, 1) == 0
            assert add(0, 0) == 0
        
        def test_divide():
            assert divide(10, 2) == 5
            with pytest.raises(ZeroDivisionError):
                divide(10, 0)
        
        ... （他のテストも生成）
```

### テストを実行して結果を教えてもらう

```
あなた: テストを全部実行して、失敗したものがあれば直して

Claude: テストを実行します...

        ========== テスト結果 ==========
        test_add: ✅ パス
        test_subtract: ✅ パス
        test_multiply: ❌ 失敗
        test_divide: ✅ パス
        
        test_multiply が失敗しています。
        期待値: 6, 実際: -6
        
        calculate.py の multiply 関数を修正します...
        修正完了。再テストします...
        
        全テスト ✅ パス！
```

---

## 4.7 機能6: ファイルの一括操作

### 複数ファイルの検索と置換

```
あなた: プロジェクト内の全ファイルで "old_function" を "new_function" に変えて

Claude: 対象ファイルを検索しています...

        「old_function」を含むファイル：
        - src/app.py (3箇所)
        - src/utils.py (1箇所)
        - tests/test_app.py (2箇所)
        
        合計6箇所を置換します。よろしいですか？
```

### ファイル構造の整理

```
あなた: このプロジェクトのファイル構造を整理して。
        MVC パターンに従った構造にしてほしい

Claude: 現在の構造を分析します...
        
        MVC パターンに変換します：
        
        変更前:
        ├── app.py
        ├── database.py
        └── templates/

        変更後:
        ├── models/      ← データ管理
        │   └── user.py
        ├── views/       ← 表示
        │   └── user_view.py
        ├── controllers/ ← ロジック
        │   └── user_controller.py
        └── templates/
        
        ファイルを移動・リネームします。よろしいですか？
```

---

## 4.8 機能7: CLAUDE.md（プロジェクト設定ファイル）

プロジェクトフォルダに `CLAUDE.md` というファイルを作ると、Claude Code に「このプロジェクトのルール」を覚えさせることができます。

### CLAUDE.md の例

```markdown
# プロジェクト: 家計簿アプリ

## 技術スタック
- 言語: Python 3.11
- フレームワーク: FastAPI
- データベース: SQLite

## コーディングルール
- 日本語でコメントを書く
- 関数には必ずdocstringを書く
- テストを必ず書く

## よく使うコマンド
- 起動: python main.py
- テスト: pytest tests/
- データベースリセット: python reset_db.py
```

こうすると、毎回「このプロジェクトはPythonです」などと説明する必要がなくなります。

---

## 4.9 機能8: 長い作業の管理（コンパクトモード）

会話が長くなってきたとき：

```
/compact
```

これを入力すると、会話の内容を要約して、引き続き作業を続けられます。
メモリの節約と、コスト削減に役立ちます。

---

## 4.10 まとめ

Claude Code の主な機能：

- **コード生成**: 自然言語から自動でコードを作成
- **コード解析**: 難しいコードをわかりやすく説明
- **デバッグ**: エラーを自動的に見つけて修正
- **Git連携**: バージョン管理の操作を代行
- **テスト**: テストコードの生成と実行
- **ファイル操作**: 複数ファイルの一括管理
- **CLAUDE.md**: プロジェクト固有の設定を記憶

---

**次の章へ →** [第5章: 実践的な使用例](./05_practical_examples.md)
