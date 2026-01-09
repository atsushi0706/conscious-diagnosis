# 山岸式・顕在意識六式診断 - systeme.io 設置ガイド

## 📋 systeme.ioへの設置方法

### ⚠️ 重要な注意点

systeme.ioのROW HTMLには**制限があります**：

1. **外部ファイル参照が制限される**
   - `<link href="css/style.css">` → ❌ 動作しない
   - `<script src="js/main.js">` → ❌ 動作しない

2. **CDNは使用可能**
   - Chart.js CDN → ✅ OK
   - TailwindCSS CDN → ✅ OK

3. **ファイルサイズ制限**
   - 1つのHTMLブロックに入れられるコード量に制限がある場合あり

## 🎯 推奨される設置方法

### 方法1：外部ホスティング + iframe埋め込み（最も確実）

#### ステップ1：Gensparkで公開
1. Gensparkの「Publish」タブをクリック
2. プロジェクトを公開
3. 生成されたURLをコピー（例：`https://xxx.genspark.ai/`）

#### ステップ2：systeme.ioにiframe埋め込み
1. systeme.ioで新しいページまたはセクションを作成
2. 「ROW HTML」ブロックを追加
3. 以下のコードを貼り付け：

```html
<div style="width: 100%; max-width: 1000px; margin: 0 auto;">
    <iframe 
        src="あなたの公開URL" 
        style="width: 100%; height: 1200px; border: none; border-radius: 10px;"
        scrolling="yes"
        frameborder="0">
    </iframe>
</div>
```

**メリット：**
✅ 最も安定して動作
✅ 後から修正が簡単（Gensparkで修正するだけ）
✅ パフォーマンスが良い

**デメリット：**
❌ Gensparkの公開URLが必要

---

### 方法2：完全埋め込み（オールインワンHTML）

この方法は、すべてのコードを1つのHTMLファイルにまとめてsysteme.ioに直接貼り付けます。

#### ⚠️ 問題：ファイルが大きすぎる

現在のアプリは：
- HTML：約9KB
- CSS：約30KB
- JavaScript：約150KB以上

**合計：約200KB**

systeme.ioのROW HTMLブロックは**サイズ制限がある可能性が高い**です。

#### 解決策1：コードを分割

1. **メインセクション（診断画面）**
2. **結果セクション（別のROW HTML）**

に分けて配置

#### 解決策2：コードの圧縮

JavaScript/CSSを最小化（minify）してサイズを削減

---

## 💡 最も現実的な方法

### Gensparkで公開 → systeme.ioにiframe埋め込み

この方法を**強く推奨**します。理由：

1. **安定性が高い**
   - systeme.ioの制限を受けない
   - すべての機能が正常に動作

2. **保守性が高い**
   - Gensparkで修正→即座に反映
   - systeme.ioを触る必要なし

3. **パフォーマンスが良い**
   - コードが最適化されている
   - レーダーチャート（Chart.js）も正常動作

4. **トラブルが少ない**
   - systeme.ioのHTMLサニタイズの影響を受けない
   - セキュリティ制限の回避

---

## 🔧 具体的な手順（推奨方法）

### ステップ1：Gensparkで公開

1. Gensparkの左メニューから「Publish」タブをクリック
2. 「Deploy」ボタンをクリック
3. デプロイ完了後、公開URLをコピー

### ステップ2：systeme.ioで埋め込み

1. systeme.ioにログイン
2. ファネル/ページを開く
3. セクションを追加
4. 「Custom HTML」または「ROW HTML」ブロックを選択
5. 以下のコードを貼り付け：

```html
<style>
.diagnosis-container {
    width: 100%;
    max-width: 1000px;
    margin: 40px auto;
    padding: 0 20px;
}
.diagnosis-iframe {
    width: 100%;
    min-height: 1200px;
    border: none;
    border-radius: 12px;
    box-shadow: 0 10px 40px rgba(0,0,0,0.1);
}
</style>

<div class="diagnosis-container">
    <iframe 
        src="ここに公開URLを貼り付け" 
        class="diagnosis-iframe"
        scrolling="yes"
        allowfullscreen>
    </iframe>
</div>

<script>
// iframeの高さを自動調整（オプション）
window.addEventListener('message', function(e) {
    if (e.data && e.data.height) {
        document.querySelector('.diagnosis-iframe').style.height = e.data.height + 'px';
    }
});
</script>
```

### ステップ3：高さの調整

診断アプリの長さに応じて、iframe の `min-height` を調整：
- 診断画面のみ：`1200px`
- 結果画面まで含む：`2000px`
- 自動調整：上記のJavaScriptコードが動作

---

## ❓ よくある質問

### Q1: iframeだとデザインが合わない
**A**: CSSでiframeを囲むコンテナをカスタマイズ：

```html
<style>
.diagnosis-container {
    background: white;
    padding: 40px;
    border-radius: 20px;
    /* systeme.ioのデザインに合わせる */
}
</style>
```

### Q2: 結果が表示されない
**A**: 原因の可能性：
1. 公開URLが間違っている → URLを再確認
2. Gensparkのデプロイが完了していない → 数分待つ
3. iframe のサイズが小さすぎる → `min-height` を増やす

### Q3: Chart.js（レーダーチャート）が表示されない
**A**: CDNが読み込まれているか確認：
- ブラウザの開発者ツール（F12）→ Consoleタブ
- エラーが出ていないか確認

### Q4: スマホで見るとレイアウトが崩れる
**A**: iframeをレスポンシブに：

```html
<style>
.diagnosis-iframe {
    width: 100%;
    height: 100vh;
}
@media (max-width: 768px) {
    .diagnosis-iframe {
        height: 150vh;
    }
}
</style>
```

---

## 🚀 まとめ

### ✅ 推奨：Genspark公開 + iframe埋め込み
- **安定性**：⭐⭐⭐⭐⭐
- **保守性**：⭐⭐⭐⭐⭐
- **難易度**：⭐⭐☆☆☆（簡単）

### ⚠️ 非推奨：直接HTMLコピペ
- **安定性**：⭐⭐☆☆☆
- **保守性**：⭐☆☆☆☆
- **難易度**：⭐⭐⭐⭐☆（難しい）
- **理由**：コードが大きすぎ、systeme.ioの制限に引っかかる可能性大

---

## 📞 サポート

問題が発生した場合：
1. ブラウザの開発者ツール（F12）→ Consoleタブでエラー確認
2. エラーメッセージをスクリーンショット
3. どの手順で躓いているか明確に

次のステップを一緒に確認しましょう！
