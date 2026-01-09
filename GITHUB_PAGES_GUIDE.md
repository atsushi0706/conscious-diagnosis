# 🚀 GitHub Pages デプロイ完全ガイド

このガイドに従えば、誰でも5-10分で診断アプリをGitHub Pagesに公開できます。

---

## 📋 必要なもの

- GitHubアカウント（無料）
- このプロジェクトのファイル一式

---

## 🎯 ステップ1：GitHubアカウントの作成

**既にアカウントがある場合はスキップ**

1. https://github.com にアクセス
2. 「Sign up」をクリック
3. メールアドレス、パスワード、ユーザー名を設定
4. メール認証を完了

---

## 🎯 ステップ2：新しいリポジトリを作成

1. GitHubにログイン
2. 右上の「+」→「New repository」をクリック
3. 以下を入力：
   - **Repository name**: `conscious-diagnosis`（または任意の名前）
   - **Description**: 山岸式・顕在意識レベル診断
   - **Public**を選択（Privateは無料版でPages使用不可）
   - **「Add a README file」はチェックしない**（既にあるため）
4. 「Create repository」をクリック

---

## 🎯 ステップ3：ファイルをアップロード

### 方法A：Web UI でアップロード（簡単・推奨）

1. 作成したリポジトリのページで「uploading an existing file」をクリック
2. 以下のファイル・フォルダをドラッグ&ドロップ：
   ```
   ├── index.html
   ├── README.md
   ├── HANDOVER_GUIDE.md
   ├── .gitignore
   ├── css/
   │   └── style.css
   └── js/
       ├── questions.js
       ├── nameAnalysis.js
       ├── analysis.js
       ├── roadmap.js
       └── main.js
   ```
3. 下部の「Commit changes」をクリック

### 方法B：Git コマンド（上級者向け）

```bash
# ローカルでプロジェクトフォルダに移動
cd /path/to/project

# Gitリポジトリを初期化
git init

# ファイルを追加
git add .

# コミット
git commit -m "Initial commit: 顕在意識レベル診断"

# GitHubリポジトリと接続（URLは自分のリポジトリに変更）
git remote add origin https://github.com/あなたのユーザー名/conscious-diagnosis.git

# プッシュ
git branch -M main
git push -u origin main
```

---

## 🎯 ステップ4：GitHub Pages を有効化

1. リポジトリのページで「Settings」タブをクリック
2. 左サイドバーの「Pages」をクリック
3. **Source** セクションで：
   - Branch: `main` を選択
   - Folder: `/ (root)` を選択
4. 「Save」をクリック
5. 数秒〜数分待つと、上部に公開URLが表示されます：
   ```
   Your site is published at https://あなたのユーザー名.github.io/conscious-diagnosis/
   ```

---

## ✅ ステップ5：動作確認

1. 表示されたURL（`https://あなたのユーザー名.github.io/conscious-diagnosis/`）をクリック
2. 以下を確認：
   - ✅ 背景が濃い青色のグラデーション
   - ✅ タイトル「顕在意識レベル診断」が表示
   - ✅ 質問が18問すべて表示される
   - ✅ スコアボタンがクリックできる
   - ✅ 診断結果が正しく表示される

---

## 🌐 ステップ6：systeme.io に埋め込み

### iframeコードをコピー

```html
<div style="width: 100%; max-width: 1200px; margin: 40px auto; padding: 20px;">
    <iframe 
        src="https://あなたのユーザー名.github.io/conscious-diagnosis/"
        style="width: 100%; min-height: 2000px; border: none; border-radius: 12px; box-shadow: 0 10px 50px rgba(0,0,0,0.15);"
        scrolling="yes"
        frameborder="0">
    </iframe>
</div>
```

### systeme.io での設定

1. systeme.ioのページ編集画面を開く
2. 「ROW HTML」ブロックを追加
3. 上記のコードを貼り付け（**URLを自分のGitHub Pages URLに変更**）
4. 保存してプレビュー

---

## 🔄 更新・修正方法

### ファイルを修正する場合

1. GitHubのリポジトリページを開く
2. 修正したいファイル（例：`js/main.js`）をクリック
3. 鉛筆アイコン（Edit）をクリック
4. 修正を加える
5. 「Commit changes」をクリック
6. **1-2分待つと自動的にGitHub Pagesが更新される**

### ブラウザキャッシュをクリア

修正後、変更が反映されない場合：
- **スーパーリロード**: `Ctrl + Shift + R`（Windows）/ `Cmd + Shift + R`（Mac）
- **シークレットモード**で確認

---

## 🎨 独自ドメインの設定（オプション）

GitHub Pagesでは独自ドメイン（例：`診断.yourdomain.com`）も設定可能です。

### 手順

1. ドメインを取得（お名前.com、ムームードメインなど）
2. リポジトリの「Settings」→「Pages」→「Custom domain」にドメインを入力
3. ドメイン管理画面でDNS設定を追加：
   ```
   タイプ: CNAME
   名前: 診断（またはサブドメイン）
   値: あなたのユーザー名.github.io
   ```
4. 「Enforce HTTPS」にチェック（SSL証明書が自動発行される）

---

## ❓ トラブルシューティング

### 問題1：「404 Not Found」が表示される

**原因**: ファイルが正しくアップロードされていない

**解決策**:
- リポジトリのファイル一覧で `index.html` があるか確認
- ない場合は再度アップロード

### 問題2：CSSが適用されない（白い背景）

**原因**: `css/style.css` のパスが間違っている

**解決策**:
- リポジトリに `css/` フォルダと `style.css` があるか確認
- ブラウザの開発者ツール（F12）→「Console」でエラーを確認

### 問題3：JavaScriptが動かない

**原因**: JSファイルが読み込まれていない

**解決策**:
- リポジトリに `js/` フォルダとすべての `.js` ファイルがあるか確認
- 開発者ツール（F12）→「Console」で赤いエラーを確認

### 問題4：数分待っても公開されない

**原因**: GitHub Pagesのビルドに時間がかかっている

**解決策**:
- リポジトリの「Actions」タブでビルド状況を確認
- 緑のチェックマークが表示されるまで待つ（通常1-3分）

---

## 📊 メリットまとめ

| 項目 | Genspark | GitHub Pages |
|------|----------|--------------|
| **料金** | 不明 | 完全無料 |
| **永続性** | 不明 | 永久 |
| **安定性** | 不明 | 非常に高い |
| **速度** | 普通 | 高速（CDN） |
| **独自ドメイン** | ❌ | ✅ |
| **修正の簡単さ** | 要再デプロイ | ファイル単位で可能 |
| **SSL証明書** | ✅ | ✅（自動） |

---

## 🎉 完成！

これで、あなたの診断アプリは：
- ✅ **永久無料**でホスティング
- ✅ **高速・安定**した配信
- ✅ **簡単に修正・更新**可能
- ✅ **systeme.ioに確実に埋め込み**可能

---

## 📞 サポート

問題が発生した場合：
1. このREADMEのトラブルシューティングを確認
2. GitHub Pagesの公式ドキュメント: https://docs.github.com/pages
3. リポジトリのIssuesで質問

---

**作成日**: 2025年12月25日  
**最終更新**: 2025年12月25日
