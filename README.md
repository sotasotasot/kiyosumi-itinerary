# 清澄白川観光しおり

このフォルダには、公開用の静的ページ `index.html` が入っています。

## すぐ使えるデプロイ方法

### 1. GitHub Pages

1. GitHub CLI でログイン:
   ```powershell
   gh auth login
   ```
2. フォルダに移動:
   ```powershell
   cd C:\Users\sotaw\kiyosumi-itinerary
   ```
3. リポジトリを作成して公開:
   ```powershell
   git init
   git add .
   git commit -m "Deploy itinerary"
   gh repo create kiyosumi-itinerary --public --source=. --remote=origin --push
   ```
4. GitHub ページ公開設定を `main` ブランチにして、公開 URL を確認します。

### 2. Netlify Drop

1. ブラウザで https://app.netlify.com/drop を開く
2. このフォルダ `kiyosumi-itinerary` をアップロードする
3. 表示された URL で公開されます

### 3. Vercel

1. https://vercel.com/new にアクセス
2. `kiyosumi-itinerary` フォルダをデプロイ対象にする
3. 自動で URL が生成されます

## ここで完了

- `C:\Users\sotaw\kiyosumi-itinerary\index.html`
- `C:\Users\sotaw\kiyosumi-itinerary\README.md`

> なお、GitHub CLI は認証トークンが無効になっているため、現在この環境から直接公開は完了できません。`gh auth login` を実行してから再度公開できます。