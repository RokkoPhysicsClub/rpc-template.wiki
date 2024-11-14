# 各種設定
プロジェクトで利用するパラメータを設定します。

## ディレクトリ
`consts.ts`に設定が書いてあります。
```
/
└── src/
    └── consts.ts
```

## URL系`(*重要)`
### `SITE`
サイトの基本的なURLです。<br>
一般的に`https://[ユーザー名].github.io`です。

基本的に変わりません。

### `BASE`
サイトのリポジトリ名の部分を設定します。<br>
一般的に`/[リポジトリ名]/`です。

例えば、2025年の部誌の場合は
```typescript
export const BASE = '/rpc-2025/';
```
となります。

### `BASE_URL`
`SITE + BASE`です。

サイトのランディングページのURLと等価です。

## サイトの設定系
### `SITE_TITLE`
サイトのタイトルです。<br>
OGPにも利用されます。

### `SITE_DESCRIPTION`
サイトの簡単な説明です。<br>
OGPにも利用されます。

### `TRACKING_ID`
[Google Analytics 4](https://support.google.com/analytics/answer/10089681?hl=ja)のトラッキングIDを設定します。

サイト全体を一括でトラッキングの対象にすることができます。

## サイドバー系
### `SITE_MENU`
サイドバーに列挙されるリンクを設定します。(Home、Works、Accessなど)

以下の要素の配列です。
```json
{
  "name":"[表示名]",
  "link":"[ルートディレクトリからのパス]"
}
```

### `SOCIALS`
外部SNSなどへのリンクを設定します。

以下の要素の配列です。
```json
{
  "icon":"[ルートディレクトリからのアイコンへのパス]",
  "link":"[SNSのリンク]"
}
```

SNSのリンクを`null`にすると、明示的にSNSのアイコンを消すことができます。

### `SITE_CREDIT`
サイトのクレジットの表記です。©は自動で付きます。

基本的に、`[西暦] 六甲学院物理部`で問題ないと思います。