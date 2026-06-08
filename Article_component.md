# 部誌の書き方:コンポーネント編
部誌を書く上で役に立つコンポーネントについて書きます。

## コンポーネントとは?
コンポーネントというのは、「特定の機能を持ったHTMLを再利用できるようにしたもの」です。<br>
要するに、関数みたいなノリでHTMLの部品を使うことができます。

## 使えるコンポーネントたち
### リンクカード
こんなやつです。
![リンクカード](./img/article_component/link_card.png)
利点としては、リンクが分かりやすくなります。

#### 使い方
画像などを自動で取得するタイプ
```html
---
いろいろ設定
---
import Card from "../../components/Card.astro";

<Card url="目標のサイトのURL" />
```

自分で画像などを設定するタイプ
```html
---
いろいろ設定
---
import Card from "../../components/Card.astro";

<Card url="目標のサイトのURL" og_title="自前のタイトル" og_description="自前の説明" og_image="自前の画像" />
```

### 警告
注意書きに使えます。
![警告](./img/article_component/warn.png)

#### 使い方
```html
---
いろいろ設定
---
import Warn from "../../components/Warn.astro";

<Warn>注意書き</Warn>
```

### エラー
特に強調したい注意書きに使えます。
![エラー](./img/article_component/error.png)

#### 使い方
```html
---
いろいろ設定
---
import Error from "../../components/Error.astro";

<Error>重要な注意書き</Error>
```

### GitHub埋め込み
GitHubのソースコードのパーマリンクから、GitHubの埋め込みを表示します。
ソースコードに限らず、画像も表示できます。
show_rawパラメータ(オプション値)にtrueを設定すると、画像でも元のデータを表示します。(主にSVG用の機能)
![GitHub埋め込み](./img/article_component/github_embed.png)

#### 使い方
```html
---
いろいろ設定
---
import GitHubEmbed from "../../components/GitHubEmbed.astro";

<GitHubEmbed permalink="GitHubのパーマリンク" show_raw={true/false}/>
```