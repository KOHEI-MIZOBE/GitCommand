# Gitコマンド クイックコピー

Git初心者向けに、よく使うGitコマンドを説明つきで確認し、そのままコピーできるHTMLツールです。

## 主な機能

- 目次から各セクションへクリック移動
- Gitとは何かをイメージしやすく解説（役割・利点・使い方）
- よく使うコマンドをワンクリックコピー
- 基本操作フロー（通常作業）を手順で表示
- 新規作成フロー（`git init`から）を別枠で表示
- 開発開始からPushまでの縦フロー図を掲載
- Remote（リモート）の説明と確認コマンドを掲載
- よくあるエラーと対処を折りたたみで整理

## 収録コマンド

| コマンド | 説明 |
| --- | --- |
| `git status` | 現在の変更状況を確認 |
| `git pull` | GitHubから最新状態を取得 |
| `git add .` | 変更をコミット対象に追加 |
| `git commit -m "コメント"` | 変更履歴を保存 |
| `git push` | GitHubへ変更を反映 |
| `git branch` | 現在のブランチを確認 |
| `git remote -v` | 接続先リポジトリを確認 |
| `git clone <URL>` | GitHubからリポジトリを取得 |
| `git push -u origin master` | 初回Push時に上流ブランチを設定 |

## 画面にある2つのフロー

### 1. 基本操作の流れ（通常作業）

```text
git pull
      ↓
開発・修正
      ↓
git status
      ↓
git add .
      ↓
git commit -m "変更内容"
      ↓
git push
```

### 2. 新規作成時の流れ（`git init`から）

```text
git init
      ↓
git branch -M main   （任意）
      ↓
git remote add origin リポジトリURL
      ↓
git add .
      ↓
git commit -m "first commit"
      ↓
git push -u origin main
```

補足:

- 既存プロジェクトを取得して始める場合は `git clone` を使うため、`git init` と `git remote add` は不要
- `master` 運用の場合は `git push -u origin master` を使用

## Remote（リモート）について

Remoteは、GitHub上の保存先（リポジトリ）です。

- `git push`: PCからGitHubへ送る
- `git pull`: GitHubからPCへ取得する

接続先の確認:

```bash
git remote -v
```

## よくあるエラーと対処

- `fatal: The current branch master has no upstream branch.`
      - 初回Push時の上流設定不足
      - 対処: `git push -u origin master`
- `fatal: No configured push destination.`
      - Remote未登録
      - 対処: `git remote add origin リポジトリURL`
- `error: remote origin already exists.`
      - 既にRemote登録済み
      - 確認: `git remote -v`
      - 変更: `git remote set-url origin リポジトリURL`

## 使い方

1. `Gitコマンド.html` をブラウザで開く
2. 目次から見たい項目へ移動
3. コマンドカードの「コピー」をクリック
4. ターミナルに貼り付けて実行

## ファイル構成

```text
GitCommand/
├── Gitコマンド.html
└── README.md
```

## 動作環境

- Google Chrome
- Microsoft Edge
- Mozilla Firefox

インターネット接続は不要です。

## 注意事項

- 作業開始前は `git pull` を実行する
- Push前は `git status` で変更を確認する
- APIキーや`.env`など秘密情報はコミットしない
- Push先が不安な場合は `git remote -v` で確認する

## ライセンス

個人利用・社内利用・学習用途で自由に利用できます。
