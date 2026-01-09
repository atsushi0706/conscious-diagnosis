# 🎯 次のステップ - あなたがやること

このプロジェクトをGitHub Pagesで公開し、systeme.ioに埋め込むための手順です。

---

## ステップ1：Gensparkからファイルをダウンロード ⬇️

### 方法A：個別ファイルをダウンロード

1. Gensparkの「ファイルエクスプローラー」タブを開く
2. 以下のファイル・フォルダをダウンロード：
   - `index.html`
   - `README.md`
   - `GITHUB_PAGES_GUIDE.md`
   - `.gitignore`
   - `css/` フォルダ（中の `style.css` も）
   - `js/` フォルダ（中のすべての `.js` ファイルも）

### 方法B：ZIP形式でダウンロード（推奨）

1. Gensparkの画面右上のメニューから「Export」や「Download」オプションを探す
2. プロジェクト全体をダウンロード

---

## ステップ2：GitHubアカウントを作成 👤

**既にアカウントがある場合はスキップ**

1. https://github.com にアクセス
2. 「Sign up」をクリック
3. メールアドレス、パスワード、ユーザー名を入力
4. メール認証を完了

---

## ステップ3：GitHub Pagesにデプロイ 🚀

詳しくは **[GITHUB_PAGES_GUIDE.md](GITHUB_PAGES_GUIDE.md)** を参照してください。

### 簡易版手順：

1. GitHubで新しいリポジトリを作成
   - Repository name: `conscious-diagnosis`
   - Public を選択
   
2. ダウンロードしたファイルをアップロード
   - 「uploading an existing file」をクリック
   - すべてのファイル・フォルダをドラッグ&ドロップ
   
3. GitHub Pagesを有効化
   - Settings → Pages
   - Source: `main` / `/ (root)`
   - Save
   
4. 公開URLをコピー
   - 例：`https://あなたのユーザー名.github.io/conscious-diagnosis/`

---

## ステップ4：systeme.ioに埋め込み 📱

1. systeme.ioのページ編集画面を開く

2. 「ROW HTML」ブロックを追加

3. 以下のコードを貼り付け（**URLを自分のGitHub Pages URLに変更**）：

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

4. 保存してプレビュー

---

## ✅ 完了！

これで：
- ✅ 診断アプリが**永久無料**で公開されました
- ✅ systeme.ioから**確実にアクセス**できます
- ✅ **高速・安定**して動作します

---

## 🔄 修正・更新したい場合

1. GitHubのリポジトリページを開く
2. 修正したいファイルをクリック
3. 鉛筆アイコン（Edit）をクリック
4. 修正して「Commit changes」
5. 1-2分で自動的に反映されます

---

## ❓ 困ったときは

- [GITHUB_PAGES_GUIDE.md](GITHUB_PAGES_GUIDE.md) のトラブルシューティングを参照
- GitHub Pages公式ドキュメント: https://docs.github.com/pages

---

**所要時間**: 5-10分  
**難易度**: ⭐⭐☆☆☆（初心者でもOK）
