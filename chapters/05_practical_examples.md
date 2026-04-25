# 第5章: 実践的な使用例

[← 目次に戻る](../README.md) | [← 第4章](./04_key_features.md)

---

## 5.1 この章について

実際の開発シーンでどのように Claude Code を使うか、具体的なシナリオで学びましょう。
初心者の方でも取り組みやすい例から始めます。

---

## 5.2 シナリオ1: はじめてのWebページを作る

### 状況
「シンプルなプロフィールページを作りたいけど、HTMLがよくわからない」

### 手順

**ステップ1: プロジェクトのセットアップ**
```bash
mkdir my-profile-page
cd my-profile-page
claude
```

**ステップ2: Claude Code に頼む**
```
あなた: シンプルなプロフィールページのHTMLを作って。
        名前：田中太郎
        職業：エンジニア志望
        趣味：読書、プログラミング、料理
        デザインはシンプルで見やすくして

Claude: index.html と style.css を作成します。

        ── index.html ──────────────────────
        <!DOCTYPE html>
        <html lang="ja">
        <head>
            <meta charset="UTF-8">
            <title>田中太郎のプロフィール</title>
            <link rel="stylesheet" href="style.css">
        </head>
        <body>
            <div class="container">
                <h1>田中太郎</h1>
                <p class="job">エンジニア志望</p>
                <section>
                    <h2>趣味</h2>
                    <ul>
                        <li>読書</li>
                        <li>プログラミング</li>
                        <li>料理</li>
                    </ul>
                </section>
            </div>
        </body>
        </html>
        ────────────────────────────────────
        
        ── style.css ───────────────────────
        body {
            font-family: 'Helvetica Neue', sans-serif;
            background: #f5f5f5;
            color: #333;
        }
        
        .container {
            max-width: 600px;
            margin: 50px auto;
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        ────────────────────────────────────
        
        ブラウザで index.html を開いて確認してください！
```

**ステップ3: 改良をお願いする**
```
あなた: 背景色を青にして、プロフィール写真の場所も追加して

Claude: style.css と index.html を更新します...
```

---

## 5.3 シナリオ2: 既存コードのバグを修正する

### 状況
「学校の課題で計算機プログラムを作ったけど、なぜか結果がおかしい」

### 手順

**ステップ1: バグのあるコードを共有する**
```
あなた: このコードが正しく動かない。10 + 5 = 15のはずが50になる

        def add_numbers(a, b):
            return str(a) + str(b)
        
        result = add_numbers(10, 5)
        print(f"10 + 5 = {result}")

Claude: バグを発見しました！

        問題の原因：
        str(a) + str(b) は文字列の結合をしています。
        つまり "10" + "5" = "105" ではなく "50"... 
        
        あ、よく見ると 10 + 5 = 105 になるはずです。
        数値として計算するには str() を外す必要があります。
        
        修正：
        
        def add_numbers(a, b):
            return a + b    # ← str()を削除
        
        result = add_numbers(10, 5)
        print(f"10 + 5 = {result}")
        
        これで正しく 15 が表示されます！
```

---

## 5.4 シナリオ3: データ処理スクリプトを作る

### 状況
「CSVファイルに保存してある売上データを分析したい。でもPandasとか難しそう...」

### 手順

**ステップ1: 要件を伝える**
```
あなた: sales.csv というファイルがある。
        列は「日付」「商品名」「売上金額」「個数」になってる。
        月別の売上合計と、一番売れた商品を表示するスクリプトを作って

Claude: analyze_sales.py を作成します。

        import csv
        from collections import defaultdict
        
        def analyze_sales(filename):
            monthly_sales = defaultdict(float)
            product_sales = defaultdict(int)
            
            with open(filename, encoding='utf-8') as f:
                reader = csv.DictReader(f)
                for row in reader:
                    # 月を取得（例：2024-01-15 → 2024-01）
                    month = row['日付'][:7]
                    amount = float(row['売上金額'])
                    quantity = int(row['個数'])
                    
                    monthly_sales[month] += amount
                    product_sales[row['商品名']] += quantity
            
            print("=== 月別売上合計 ===")
            for month, total in sorted(monthly_sales.items()):
                print(f"{month}: ¥{total:,.0f}")
            
            print("\n=== 最も売れた商品 ===")
            top_product = max(product_sales, key=product_sales.get)
            print(f"{top_product}: {product_sales[top_product]}個")
        
        analyze_sales('sales.csv')
        
        作成しました！python analyze_sales.py で実行してください。
```

**ステップ2: テストデータを作ってもらう**
```
あなた: テスト用のsales.csvも作って

Claude: sales.csv を作成します。

        日付,商品名,売上金額,個数
        2024-01-05,りんご,500,5
        2024-01-10,バナナ,300,3
        ...
```

**ステップ3: 実行してもらう**
```
あなた: 実行して結果を見せて

Claude: 実行します...

        === 月別売上合計 ===
        2024-01: ¥45,000
        2024-02: ¥62,000
        
        === 最も売れた商品 ===
        りんご: 150個
```

---

## 5.5 シナリオ4: 学習プロジェクト - TODOアプリを作る

### 状況
「プログラミングの練習として、シンプルなTODOアプリを作りたい」

### 段階的な開発の流れ

**第1段階: 基本機能**
```
あなた: コマンドラインで動くシンプルなTODOアプリを作って。
        タスクの追加、一覧表示、完了マーク、削除ができるように

Claude: todo_app.py を作成します。

        （コードを作成）
        
        使い方：
        python todo_app.py add "買い物に行く"
        python todo_app.py list
        python todo_app.py done 1
        python todo_app.py delete 1
```

**第2段階: データの保存**
```
あなた: アプリを終了してもタスクが消えないようにして

Claude: データをJSONファイルに保存するよう修正します...
        
        todos.json に自動保存されるようになりました。
```

**第3段階: 機能追加**
```
あなた: 優先度（高・中・低）をつけられるようにして

Claude: 優先度機能を追加します...
```

**第4段階: コードの整理**
```
あなた: コードが長くなってきた。クラスを使って整理して

Claude: TodoManager クラスを作成してリファクタリングします...
```

---

## 5.6 シナリオ5: チームプロジェクトへの参加

### 状況
「会社のプロジェクトに途中参加。コードベースが大きすぎて何から見たらいいかわからない」

### 手順

**ステップ1: プロジェクト全体を把握**
```
あなた: このプロジェクトについて教えて。
        どんなアプリで、どういう構造になっている？

Claude: プロジェクトのファイルを分析しています...

        このプロジェクトは「社内勤怠管理システム」です。
        
        技術スタック：
        - バックエンド: Python / Django
        - フロントエンド: React
        - データベース: PostgreSQL
        
        主要な機能：
        1. 出退勤の記録
        2. 有給休暇の申請・承認
        3. 月次レポートの生成
        
        新機能を追加するなら「features/」フォルダを見るといいでしょう。
        バグ修正は「issues/」のリストが参考になります。
```

**ステップ2: 担当箇所を理解**
```
あなた: 有給申請機能はどのファイルで管理されている？

Claude: 有給申請に関連するファイルを検索します...

        主なファイル：
        - models/leave_request.py    ← データモデル
        - views/leave_views.py       ← 処理ロジック
        - templates/leave_form.html  ← 申請フォーム
        - tests/test_leave.py        ← テスト
        
        最初は models/leave_request.py を読むとよいでしょう。
```

---

## 5.7 シナリオ6: コードレビューの準備

### 状況
「先輩にコードレビューをお願いする前に、自分のコードをチェックしたい」

```
あなた: user_auth.py のコードに問題がないかチェックして。
        特にセキュリティ面が心配

Claude: user_auth.py を確認します...

        発見した問題点：

        1. [重大] パスワードを平文で保存している
           推奨: bcrypt などのハッシュ化ライブラリを使う

        2. [中程度] SQLインジェクション脆弱性の可能性
           23行目: f"SELECT * FROM users WHERE name='{name}'"
           推奨: パラメータ化クエリを使う

        3. [軽微] エラーハンドリングが不足
           ログイン失敗時のメッセージが詳しすぎる（セキュリティ上のリスク）

        修正しますか？
```

---

## 5.8 効率的な開発フロー

Claude Code を使った効率的な開発の流れ：

```
1. 要件を整理する
   └→ 「どんな機能が必要か」を整理

2. Claude Code に設計を相談
   └→ 「どういう構造にすべきか」を一緒に考える

3. 基本的な骨格を作ってもらう
   └→ 大枠のコードを生成してもらう

4. 詳細を実装
   └→ 具体的な機能を追加してもらう

5. テストを書いてもらう
   └→ テストで品質を確認

6. コードレビュー
   └→ 問題点を指摘してもらう

7. 修正・改善
   └→ 問題を直してもらう
```

---

## 5.9 まとめ

実践的なシーンでの Claude Code の使い方：

- Webページ作成：ゼロから教えてもらいながら作れる
- バグ修正：エラーを見せるだけで原因を特定してくれる
- データ処理：難しいライブラリも代わりに書いてくれる
- 段階的開発：少しずつ機能を積み上げるアジャイル開発に最適
- 大規模プロジェクト参加：コードベース全体を素早く理解できる
- コードレビュー：問題点を事前にチェックできる

---

**次の章へ →** [第6章: よくある質問（FAQ）](./06_faq.md)
