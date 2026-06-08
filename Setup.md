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

## リポジトリ作成から`bun install`まで

### リポジトリ作成
1. [テンプレートのトップページ](https://github.com/RokkoPhysicsClub/rpc-template)にある`Use this template`->`Create a new repository`を選択
2. リポジトリ名は`rpc-[西暦]`を推奨
3. 自分のアカウントから物理部のアカウントで作ったリポジトリに`push`などをする場合、設定の`Collaborators`->`Manage Access`から個人のアカウントを共同編集者として追加すると開発が楽。

### Bunのインストール
Node.jsが入っている状態で、`npm install -g bun`を実行

### `git clone`と`bun install`
1. 作成したリポジトリを`git clone`して適当な場所に置く
2. Visual Studio Codeから`ファイル`->`フォルダーを開く`->`git clone`したフォルダのルートディレクトリを選択
3. 開いたら、そのまま`Ctrl + Shift + @`でターミナルを開き、`bun install`を実行
4. 依存しているライブラリが`node_modules`というフォルダの中にインストールされる

## 動作確認
`bun dev`を実行し、localhostが立ち上がったら成功。

成功時のコンソール:
```powershell
PS B:\Projects\rpc-template> bun dev
$ bunx --bun astro dev
[vite] connected.
20:18:35 [types] Generated 1ms
20:18:35 [vite] Re-optimizing dependencies because vite config has changed
[tag generator] 7 tags written to ./src/scripts/tags.json
 astro  v6.4.4 ready in 1210 ms
┃ Local    http://localhost:4321/
┃ Network  use --host to expose
20:18:35 watching for file changes...
```