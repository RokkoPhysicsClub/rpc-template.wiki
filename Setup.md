# セットアップ
開発に必要な環境を揃えます。

## 必要なツール
リンクを押すとダウンロードページに飛びます。
- [Visual Studio Code](https://code.visualstudio.com/download)
- [Node.js](https://nodejs.org/en/download/prebuilt-installer)

## VSCodeの便利な拡張機能
リンクを押すとダウンロードページに飛びます。
- [Astro](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode)
- [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

## リポジトリ作成から`npm install`まで

### リポジトリ作成
1. [テンプレートのトップページ](https://github.com/RokkoPhysicsClub/rpc-template)にある`Use this template`->`Create a new repository`を選択
2. リポジトリ名は`rpc-[西暦]`を推奨
3. 自分のアカウントから物理部のアカウントで作ったリポジトリに`push`などをする場合、設定の`Collaborators`->`Manage Access`から個人のアカウントを共同編集者として追加すると開発が楽。

### `git clone`と`npm install`
1. 作成したリポジトリを`git clone`して適当な場所に置く
2. Visual Studio Codeから`ファイル`->`フォルダーを開く`->`git clone`したフォルダのルートディレクトリを選択
3. 開いたら、そのまま`Ctrl + Shift + @`でターミナルを開き、`npm install`を実行
4. 依存しているライブラリが`node_modules`というフォルダの中にインストールされる

## 動作確認
`npm run dev`を実行し、localhostが立ち上がったら成功。

成功時のコンソール:
```powershell
PS G:\projects\web\rpc-template> npm run dev

> rpc-2024@0.0.1 dev
> astro dev

21:05:38 [types] Generated 2ms

 astro  v4.16.10 ready in 421 ms

┃ Local    http://localhost:4321/
┃ Network  use --host to expose

21:05:38 watching for file changes...
```