これは [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) でブートストラップされた [Next.js](https://nextjs.org) プロジェクトです。

## Mastra との統合

このプロジェクトには [Mastra](https://mastra.ai) が統合されており、AI エージェント機能を利用できます。

### セットアップ

1. OpenAI API キーを `.env.local` ファイルに追加してください：

```bash
OPENAI_API_KEY=your-actual-openai-api-key
```

2. 開発サーバーを起動します：

```bash
npm run dev
```

3. ブラウザで [http://localhost:3000/test](http://localhost:3000/test) を開いて、天気エージェントのテストページにアクセスしてください。

## 使い方

### 開発サーバーの起動

```bash
npm run dev
# または
yarn dev
# または
pnpm dev
# または
bun dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開いて結果を確認してください。

`app/page.tsx` を編集してページの編集を開始できます。ファイルを編集するとページが自動的に更新されます。

### Mastra エージェントのテスト

- [http://localhost:3000/test](http://localhost:3000/test) で天気エージェントをテストできます
- 都市名を入力して「Get Weather」ボタンをクリックすると、AI が天気情報を生成します

## プロジェクト構造

- `app/` - Next.js App Router のページとコンポーネント
- `app/test/` - Mastra エージェントのテスト用ページ
- `mastra/` - Mastra の設定とエージェント定義
- `mastra/index.ts` - Mastra のメイン設定ファイル
- `mastra/agents/` - エージェントの定義

## 詳細情報

Next.js について詳しく知るには、以下のリソースを参照してください：

- [Next.js ドキュメント](https://nextjs.org/docs) - Next.js の機能と API について学習
- [Learn Next.js](https://nextjs.org/learn) - インタラクティブな Next.js チュートリアル

[Next.js GitHub リポジトリ](https://github.com/vercel/next.js) をチェックして、フィードバックや貢献を歓迎します！

## Mastra について

Mastra について詳しく知るには：

- [Mastra ドキュメント](https://mastra.ai/docs)
- [Next.js 統合ガイド](https://mastra.ai/docs/frameworks/web-frameworks/next-js)

## Vercel にデプロイ

Next.js アプリをデプロイする最も簡単な方法は、Next.js の作成者による [Vercel プラットフォーム](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) を使用することです。

詳細については、[Next.js デプロイドキュメント](https://nextjs.org/docs/app/building-your-application/deploying) を参照してください。
