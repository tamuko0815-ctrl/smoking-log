# 喫煙記録 (PWA)

端末内（`localStorage`）のみで動作する、シンプルな喫煙記録PWAです。

## 含まれるファイル
- `index.html` - 画面・集計・グラフ・バックアップ処理
- `manifest.json` - ホーム画面追加用マニフェスト
- `sw.js` - オフラインキャッシュ用 Service Worker

## GitHub Pages での公開手順
1. GitHub で空のリポジトリを作成（例: `smoking-log`）
2. このZIPを展開し、3ファイルをリポジトリのルートに配置
3. 以下のコマンドでプッシュ
   ```bash
   git init
   git branch -M main
   git add index.html manifest.json sw.js README.md
   git commit -m "feat: add smoking log PWA v1.0"
   git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
   git push -u origin main
   ```
4. GitHub の **Settings > Pages** で Branch を `main` / `/ (root)` に設定
5. 公開された HTTPS URL を Android Chrome で開き、「ホーム画面に追加」

## 注意点
- Service Worker の更新時は `sw.js` の `CACHE_NAME` を変更してください。
- ブラウザのデータ削除や端末変更に備え、定期的に JSON バックアップを保存してください。
