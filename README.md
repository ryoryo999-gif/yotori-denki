# ヨトリ電気管理技術者事務所 公式ウェブサイト

高圧電気保安管理サービスを提供する電気管理技術者事務所の公式ウェブサイトです。

## 🚀 Renderでのデプロイ手順

### 方法1: GitHub経由でデプロイ（推奨）

#### ステップ1: GitHubリポジトリの作成

1. [GitHub](https://github.com)にログイン
2. 新しいリポジトリを作成
   - リポジトリ名: `yotori-denki-website`（任意）
   - Public または Private を選択
   - 「Create repository」をクリック

#### ステップ2: コードをGitHubにプッシュ

このフォルダ内で以下のコマンドを実行：

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/yotori-denki-website.git
git push -u origin main
```

（YOUR_USERNAMEを自分のGitHubユーザー名に置き換えてください）

#### ステップ3: Renderでデプロイ

1. [Render](https://render.com)にアクセスしてサインアップ/ログイン
2. ダッシュボードで「New +」→「Web Service」をクリック
3. GitHubリポジトリを接続
4. リポジトリを選択: `yotori-denki-website`
5. 設定を入力：
   - **Name**: `yotori-denki`（または任意の名前）
   - **Region**: `Singapore`（日本に最も近いリージョン）
   - **Branch**: `main`
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: `Free`
6. 「Create Web Service」をクリック

#### ステップ4: デプロイ完了

- 数分でデプロイが完了します
- URLは `https://yotori-denki.onrender.com` のような形式になります
- 独自ドメインの設定も可能です（Settings → Custom Domain）

---

### 方法2: 直接アップロード（簡易版）

GitHubを使わずにRenderに直接デプロイする場合：

1. このフォルダ全体をZIPファイルに圧縮
2. Renderダッシュボードで「New +」→「Static Site」を選択
3. 「Upload files」からZIPをアップロード
4. デプロイ設定を確認して公開

---

## 📁 ファイル構成

```
yotori-website/
├── index.html          # メインHTMLファイル
├── server.js           # Expressサーバー
├── package.json        # Node.js設定ファイル
└── README.md          # このファイル
```

---

## 🛠️ ローカルでの動作確認

デプロイ前にローカル環境で確認する場合：

```bash
# 依存関係のインストール
npm install

# サーバー起動
npm start
```

ブラウザで `http://localhost:3000` にアクセス

---

## 📝 サイトの編集方法

`index.html` を編集して内容を変更できます。

### 主な編集箇所：

1. **事業所情報**（約620行目）
   ```html
   <p><strong>代表者名：</strong> 依頼　太郎（ヨトリ　タロウ）</p>
   ```

2. **連絡先**（約550-560行目）
   ```html
   <p><i class="fas fa-phone"></i> 0120-000-000</p>
   <p><i class="fas fa-envelope"></i> info@yotori-denki.com</p>
   ```

3. **所在地**（約610行目）
   ```html
   <p><strong>所在地：</strong> 〒000-0000 ○○県○○市○○町0-0-0</p>
   ```

編集後、GitHubにプッシュすると自動的にRenderが再デプロイします。

---

## 🌐 独自ドメインの設定

Renderで独自ドメイン（例: www.yotori-denki.com）を使用する場合：

1. Renderダッシュボードで該当サービスを開く
2. 「Settings」→「Custom Domain」
3. ドメインを追加してDNS設定を行う

---

## 💡 機能一覧

- ✅ レスポンシブデザイン（PC・タブレット・スマホ対応）
- ✅ スムーススクロール
- ✅ ナビゲーションメニュー
- ✅ サービス紹介セクション
- ✅ 強み・特徴紹介
- ✅ 事業所概要
- ✅ お問い合わせ情報
- ✅ SEO最適化済み

---

## 📞 お問い合わせ

ウェブサイトに関するご質問は、ヨトリ電気管理技術者事務所までお問い合わせください。

---

## 📄 ライセンス

MIT License - 自由に編集・使用可能です。
