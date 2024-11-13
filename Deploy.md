# デプロイ
デプロイに必要な手順を説明します。

## ビルドまで
1. ひとまず全ての部誌が書き終わったら、`npm run dev`をしてからWorksの記事一覧ページにアクセスします。
2. すると、タグの情報が生成されます。
3. `Ctrl + C`でlocalhostを終了します。
4. Works.astroにある以下のコードをコメントアウトします。(50行目辺り)
```javascript
import * as fs from "fs";
fs.writeFileSync("./src/scripts/tags.json",JSON.stringify({tags:json}));
```
5. `npm run build`

## 確認とデプロイ
1. `npm run preview`でビルドしたサイトをプレビューします。
2. 問題なければ、GitHubにコミットしてプッシュします。
3. 少し待つと、サイトがデプロイされます。