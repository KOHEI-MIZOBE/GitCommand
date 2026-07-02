# 📘 Git コマンドチートシート

Git初心者向けに、**よく使用するGitコマンドを分かりやすくまとめたHTMLツール**です。

コマンドの説明を確認しながら、**ワンクリックでコピー**できます。

---

# ✨ 主な機能

* 📋 ワンクリックでGitコマンドをコピー
* 📖 コマンドの用途を説明
* 💡 「いつ使うのか」が分かる
* ⭐ Git操作の基本フローを掲載
* 🎯 Git初心者でも迷わず操作できる

---

# 📂 収録コマンド

| コマンド                   | 説明                 |
| ---------------------- | ------------------ |
| `git status`           | 現在の変更状況を確認         |
| `git pull`             | GitHubから最新状態を取得    |
| `git add .`            | 変更したファイルをコミット対象に追加 |
| `git commit -m "コメント"` | 変更履歴を保存            |
| `git push`             | GitHubへ変更を反映       |
| `git branch`           | 現在のブランチを確認         |
| `git remote -v`        | 接続先リポジトリを確認        |
| `git clone <URL>`      | GitHubからリポジトリを取得   |

---

# 🚀 基本操作の流れ

```text
① git pull

      ↓

② 開発・修正

      ↓

③ git status

      ↓

④ git add .

      ↓

⑤ git commit -m "変更内容"

      ↓

⑥ git push
```

> **💡 作業開始前は `git pull` を実行し、他の人の最新変更を取り込んでから開発を始めましょう。**

---

# 📖 使い方

1. `git-cheatsheet.html` をブラウザで開く
2. 使用したいコマンドを確認する
3. **「📋 コピー」** ボタンをクリックする
4. ターミナル・PowerShell・コマンドプロンプトへ貼り付けて実行する

---

# 📁 ファイル構成

```text
GitCommandCheatSheet/
│
├── git-cheatsheet.html   ← メイン画面
├── README.md             ← このファイル
└── LICENSE               ← （任意）
```

---

# ⚠️ 注意事項

* **作業開始前は `git pull` を実行しましょう。**
* **Push前は `git status` で変更内容を確認しましょう。**
* **APIキーや `.env` ファイルなどの秘密情報はGitHubへ公開しないでください。**
* Push先が正しいか不安な場合は、`git remote -v` で確認できます。

---

# 💻 動作環境

* Google Chrome
* Microsoft Edge
* Mozilla Firefox

※ インターネット接続は不要です。

---

# 🎯 作成目的

Git初心者が

* コマンドを覚えられない
* 毎回検索してしまう
* 打ち間違えが不安

という課題を解決するために作成しました。

コマンドをコピーするだけでなく、「**何のために使うコマンドなのか**」も確認できるため、学習用としても活用できます。

---

# 🔮 今後追加予定（アイデア）

* 🔍 コマンド検索機能
* 🌙 ダークモード
* ⭐ お気に入り機能
* 📚 よくあるエラーと対処法
* 🌳 ブランチ操作コマンド
* 🔀 Merge・Rebaseの解説
* 🖼️ Gitの仕組みを図で解説
* 📝 コミットメッセージ例の表示

---

## 📄 ライセンス

個人利用・社内利用・学習用途で自由にご利用いただけます。
## 🛰️ Remote（リモート）とは？

Gitでは、**GitHub上のリポジトリ（保存先）** を **Remote（リモート）** と呼びます。

```
PC（ローカル）
       │
git push / git pull
       │
       ▼
GitHub（Remote）
```

現在接続しているリポジトリは次のコマンドで確認できます。

```bash
git remote -v
```

表示例

```text
origin  https://github.com/ユーザー名/リポジトリ.git (fetch)
origin  https://github.com/ユーザー名/リポジトリ.git (push)
```

### 表示の意味

* **origin**：接続先の名前（デフォルト）
* **fetch**：GitHubから取得する接続先
* **push**：GitHubへ送信する接続先

---

## 🚀 初回Pushで表示されるエラー

初めてPushすると、次のようなメッセージが表示されることがあります。

```text
fatal: The current branch master has no upstream branch.
```

### 原因

まだ **「ローカルの master ブランチ」と「GitHubの master ブランチ」の対応付け** がされていないためです。

### 解決方法

初回のみ、以下を実行します。

```bash
git push -u origin master
```

または

```bash
git push --set-upstream origin master
```

### `-u` の意味

`-u` は **Upstream（接続先）を登録する** オプションです。

一度設定すると、

```bash
git push
```

だけでGitHubへ反映できるようになります。

---

## 💡 Pushの流れ

```
git add .
      ↓
git commit -m "変更内容"
      ↓
git push
      ↓
GitHubへ反映
```

> **初回だけ `git push -u origin master` を実行し、2回目以降は `git push` だけでOKです。**
