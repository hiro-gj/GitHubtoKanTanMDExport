---
type: sample markdown
title: サンプルMarkDown
description: 『GitHub to KanTanMarkdown Export』拡張機能（chromeウェブストア）機能確認用途。Mermaid記法の正常描画など。
resource: https://qiita.com/hiro-matsumoto/items/4717e1a236f9537bb9f2
tags: [chrome-extension, かんたんMarkdown]
okf_version: "0.3"
---

# サンプルMarkDown

## 1. サブフォルダ(./image)の画像を表示
（いらすとや様より）
<img src="./image/computer_mob_programming.png" width=50% />

## 2. 直接アップロードした画像
（いらすとや様より）
<img width="910" height="910" alt="computer_tokui_boy" src="https://github.com/user-attachments/assets/1370f3b0-fd3e-463c-a32a-9f91ea6f27b3" />

## 3. 直接アップロードしたmp4ファイル
(HYBRID CREATIVE MOVIE サクラ様より)

https://github.com/user-attachments/assets/5e71546c-940f-440f-b2f6-55e9d5dc55aa


## 4. GitHub Alert 記法
> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.

> [!NOTE]
> 本文内での改行確認（1行目）
> 通常の改行による2行目
> 明示的な`<br>`タグによる<br>3行目の改行確認

---

## 5. かんたんMarkdownの記法 より転記

## 見出し
先頭に`# `をつけることによって見出しになります。見出しのレベルは`#`の数で表現します。

```
# 見出し1
## 見出し2
### 見出し3
#### 見出し4
##### 見出し5
###### 見出し6
```
# 見出し1
## 見出し2
### 見出し3
#### 見出し4
##### 見出し5
###### 見出し6



## 段落
空行を挟むことで段落となります。
```
段落1
(空行)
段落2
```

段落1

段落2



## 改行
改行の前に半角スペースを2つ記述することで改行されます。
```
hoge
fuga(スペース2つ)
piyo
```

hoge
fuga  
piyo


あるいはHTMLを使って改行することも可能です。

```html
hoge<br>
huga
```
hoge<br>
huga



## コード
バッククオート(` ` `)3つ、あるいはダッシュ`~`３つで囲むことで、コードを挿入できます。


~~~
```
print "hoge"
```
~~~

```
print "hoge"
```

Standardバージョン以上であれば、始まりのバッククオート、ダッシュの直後に言語名を記述することで、シンタックスハイライトします。


~~~
```python
print "hoge"
```
~~~
```python
print "hoge"
```

言語名に `diff` を指定することで、差分（追加行・削除行）のハイライト表示も可能です（ライト／ダークモード配色確認用）。

~~~
```diff
--- a/sample.js
+++ b/sample.js
@@ -1,3 +1,3 @@
 const a = 1;
-const b = 2;
+const b = 3;
```
~~~
```diff
--- a/sample.js
+++ b/sample.js
@@ -1,3 +1,3 @@
 const a = 1;
-const b = 2;
+const b = 3;
```



## インラインコード
バッククオートで単語を囲むとインラインコードなります。
```
2行目の`print`関数を見てください
```

2行目の`print`関数を見てください



## テキスト装飾
マークダウン記法、あるいはHTMLでテキストを装飾できます。
```
これは*イタリック*です  
これは**ボールド**です  
これは***イタリック＆ボールド***です  
これは~~打消し線~~です  
これは<sup>上付き</sup>です  
これは<sub>下付き</sub>です
```

これは*イタリック*です  
これは**ボールド**です  
これは***イタリック＆ボールド***です  
これは~~打消し線~~です  
これは<sup>上付き</sup>です  
これは<sub>下付き</sub>です



## リスト(箇条書き)
`* `, `+`あるいは`- `を先頭に記述することで箇条書きになります。ネストはタブで表現します。
```
* リスト1
* リスト2
	* リスト3
		* リスト4
```
* リスト1
* リスト2
	* リスト3
		* リスト4



## 番号付きリスト
`番号. `を先頭に記述することで番号付きのリストになります。ネストはタブで表現します。
番号は自動的に採番されるため、すべての行を`1. `と記述するのがお勧めです。

```
1. 番号付きリスト1
1. 番号付きリスト2
1. 番号付きリスト3
	1. 番号付きリスト4
		1. 番号付きリスト5
		1. 番号付きリスト6
	1. 番号付きリスト7
```
1. 番号付きリスト1
1. 番号付きリスト2
1. 番号付きリスト3
	1. 番号付きリスト4
		1. 番号付きリスト5
		1. 番号付きリスト6
	1. 番号付きリスト7



## チェックボックス（タスクリスト）
GFM / Qiita 形式で、リスト項目の先頭に `[ ]` または `[x]`（大文字 `[X]` も可）を記述することでチェックボックスを作成できます。

```markdown
- [ ] 未完了タスク
- [x] 完了タスク（小文字 x）
- [X] 完了タスク（大文字 X）
  - [ ] ネストされた未完了タスク
  - [x] ネストされた完了タスク
- 通常の箇条書き項目（混在確認）
```

- [ ] 未完了タスク
- [x] 完了タスク（小文字 x）
- [X] 完了タスク（大文字 X）
  - [ ] ネストされた未完了タスク
  - [x] ネストされた完了タスク
- 通常の箇条書き項目（混在確認）



## 引用
`>`を先頭に記述することで引用となります。ネストは`>`を多重に記述します。

```
> 引用  
> 引用
>> 多重引用
```

> 引用  
> 引用
>> 多重引用



## 水平線(hr)
`-`や`_`を３つ以上並べると水平線に変換されます。

```
---
hoge
- - - - - - - -
fuga
_ _ _ _ _ _ _ _
piyo
<hr>
```
---
hoge
- - - - - - - -
fuga
_ _ _ _ _ _ _ _
piyo
<hr>



## リンク
`[リンク文字列](URL)`でリンクに変換されます。

```
[google](http://www.google.co.jp/)
```
[google](http://www.google.co.jp/)

リンク先を添付ファイルにすると、そのファイルをダウンロードするリンクを作ることができます。

```
[猫画像をDL](attach:cat.jpg)
```
[猫画像をDL](attach:cat.jpg)

## 外部参照リンク
以下のように、URLを外部に定義することもできます。URLが長くて読みづらくなる場合に有用です。
```
[yahoo japan][yahoo]
[yahoo]: http://www.yahoo.co.jp
```

[yahoo japan][yahoo]
[yahoo]: http://www.yahoo.co.jp



## 画像
添付画像は`<img src="attach:画像名">`で挿入できます。

```
<img src="attach:cat.jpg">
```

<img width="370" height="534" alt="cat" src="https://github.com/user-attachments/assets/eaa80b92-e9a5-4e0c-bc7d-a59e618c2555" />


通常のMarkdown記法でも挿入可能です。ただし、その場合は横幅などの属性指定はできません

```
![alt](画像URL)
```

（例省略）


## テーブル（表）
テーブルは以下のように記述します。

```
これは     | 一番
-----------| ------------
シンプルな | テーブルです
```

これは     | 一番
-----------| ------------
シンプルな | テーブルです


枠をつけても構いません。

```
|枠を   | つけても |
|-------|----------|
|意味は | 同じです |
```

|枠を   | つけても |
|-------|----------|
|意味は | 同じです |


`:`を使うと文字を揃えることができます。

```
| 左揃え | 中央揃え | 右揃え |
|:-------|:--------:|-------:|
|1       |2         |3       |
|4       |5         |6       |
```
| 左揃え | 中央揃え | 右揃え |
|:-------|:--------:|-------:|
|1       |2         |3       |
|4       |5         |6       |



## 注釈
下記の脚注記法のほか、HTMLの `sup` と `small` を使って注釈を手動で付けることもできます。

```
注釈のようなことを実現可能です<sup>[1](#note1)</sup>

<small id="note1">無理やりですが</small>
```


注釈のようなことを実現可能です<sup>[1](#note1)</sup>

<small id="note1">無理やりですが</small>



## 脚注（Qiita / GFM 形式）
本文中に `[^label]` を記述し、`[^label]: 内容` で定義することで、登場順に自動採番される脚注を作成できます（全エディション対応）。

```markdown
foo[^foo] bar[^bar] baz[^baz] 再度参照[^foo]

[^foo]: 最初の脚注です。`コード`や**強調**も含められます。
[^bar]: 二番目の脚注です。
    インデントすることで複数行の記述も可能です。
[^baz]: 三番目の脚注です。
```

foo[^foo] bar[^bar] baz[^baz] 再度参照[^foo]

[^foo]: 最初の脚注です。`コード`や**強調**も含められます。
[^bar]: 二番目の脚注です。
    インデントすることで複数行の記述も可能です。
[^baz]: 三番目の脚注です。



## info, warn, alert
`info`, `warn`そして`alert`クラスを用いることで青色、黄色、赤色の枠を使った表現が可能です。
（これはMarkdown記法ではなく、かんたんMarkdown独自の記法です。）

```
<p class="info">**ポイント** ちょっとした情報です。</p>
<p class="warn">**注意** 気をつけてください</p>
<p class="alert">**警告** 細心の注意を払ってください</p>
```
<p class="info">**ポイント** ちょっとした情報です。</p>
<p class="warn">**注意** 気をつけてください</p>
<p class="alert">**警告** 細心の注意を払ってください</p>

<details>
<summary>かんたんMarkDown上での描画の様子（GitHub上では独自スタイルが適用されないため参考画像）</summary>

<img src="./image/kantan_info_warn_alert.png" alt="かんたんMarkDown上でのinfo/warn/alert描画の様子" />

</details>



## Qiita Note 記法
Qiita 互換の `:::note info` / `:::note warn` / `:::note alert`（サブタイプ省略時は `info`）記法でアイコン付きの注記枠を表現できます。

```markdown
:::note info
**情報（info）**: 補足情報やヒントを記載できます。
:::

:::note warn
**注意（warn）**: 注意が必要な事項を記載できます。
:::

:::note alert
**警告（alert）**: 重要な警告や危険事項を記載できます。
:::
```

:::note info
**情報（info）**: 補足情報やヒントを記載できます。
:::

:::note warn
**注意（warn）**: 注意が必要な事項を記載できます。
:::

:::note alert
**警告（alert）**: 重要な警告や危険事項を記載できます。
:::

<details>
<summary>かんたんMarkDown上での描画の様子（GitHub上ではQiita Note記法が描画されないため参考画像）</summary>

<img src="./image/kantan_qiita_note.png" alt="かんたんMarkDown上でのQiita Note記法描画の様子" />

</details>



## PlantUML（シーケンス図）（Fullエディションのみ）
かんたんMarkDown の Full 版では、従来の `<div class="sequence">` と Qiita 形式の ```` ```plantuml ```` の両方に対応しています。以下は同梱の PlantUML で同じシーケンス図を描く例です。描画に外部サーバーは不要です。

### 1. 従来記法（`<div class="sequence">`）

```html
<div class="sequence">
Andrew->China: Says Hello
Note right of China: China thinks\nabout it
China-->Andrew: How are you?
Andrew->>China: I am good thanks!
</div>
```

<div class="sequence">
Andrew->China: Says Hello
Note right of China: China thinks\nabout it
China-->Andrew: How are you?
Andrew->>China: I am good thanks!
</div>

### 2. Qiita形式（```` ```plantuml ````）

~~~markdown
```plantuml
Andrew->China: Says Hello
Note right of China: China thinks\nabout it
China-->Andrew: How are you?
Andrew->>China: I am good thanks!
```
~~~

```plantuml
Andrew->China: Says Hello
Note right of China: China thinks\nabout it
China-->Andrew: How are you?
Andrew->>China: I am good thanks!
```

<details>
<summary>かんたんMarkDown上での描画の様子（従来記法とQiita形式で共通）</summary>

<img src="./image/kantan_plantuml_sequence.png" alt="Andrew と China のやり取りと、途中で改行したメモを示すシーケンス図" />

</details>

### 3. クラス図の例（日本語ラベル）

`@startuml` 〜 `@enduml` を明示して、シーケンス図以外の PlantUML 図（クラス図など）や日本語ラベルも記述できます。

```plantuml
@startuml
title かんたんMarkdown PlantUML クラス図例
class MarkdownDocument {
  +title: String
  +body: String
  +render(): HTML
}
class PlantumlRenderer {
  +encode(source): String
  +draw(): SVG
}
MarkdownDocument --> PlantumlRenderer : 描画委譲
@enduml
```

<details>
<summary>かんたんMarkDown上での描画の様子（PlantUML クラス図）</summary>

<img src="./image/kantan_plantuml_class.png" alt="MarkdownDocument が PlantumlRenderer に描画を委譲するクラス図" />

</details>

PlantUMLの記法は[公式ページ](https://plantuml.com/ja/)をご覧ください。



## フローチャート（Fullエディションのみ）
かんたんMarkDown の Full 版では、従来の `<div class="flow">`（`flowchart.js` 記法）を内部の変換ラッパーにより `Mermaid` 記法へ自動変換して描画します（旧 `flowchart.js` / `Raphaël` は撤去済み）。ただし `<div class="flow">` 自体は GitHub / Qiita では描画されないため、新規作成時は GitHub / Qiita 互換の ```` ```mermaid ```` 記法の利用を推奨します。

### 1. 従来記法（`<div class="flow">`：変換ラッパー経由で Mermaid 描画）

```html
<div class="flow">
st=>start: Start:>http://www.google.com[blank]
e=>end:>http://www.google.com
op1=>operation: My Operation
sub1=>subroutine: My Subroutine
cond=>condition: Yes
or No?:>http://www.google.com
io=>inputoutput: catch something...

st->op1->cond
cond(yes)->io->e
cond(no)->sub1(right)->op1
</div>
```

<div class="flow">
st=>start: Start:>http://www.google.com[blank]
e=>end:>http://www.google.com
op1=>operation: My Operation
sub1=>subroutine: My Subroutine
cond=>condition: Yes
or No?:>http://www.google.com
io=>inputoutput: catch something...

st->op1->cond
cond(yes)->io->e
cond(no)->sub1(right)->op1
</div>

<details>
<summary>かんたんMarkDown上での描画の様子（従来のflow記法をMermaidへ自動変換して描画。GitHub上では描画されないため参考画像）</summary>

<img src="./image/kantan_flowchart.png" alt="従来のflow記法を変換ラッパー経由でMermaid描画したフローチャート（Start、My Operation、Yes or No?分岐、My Subroutineループ、catch something...、End）" />

</details>

### 2. GitHub / Qiita 互換形式（```` ```mermaid ````：上記と等価なフロー）

~~~markdown
```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}}}%%
flowchart TD
    st(["Start"])
    e(["End"])
    op1["My Operation"]
    sub1[["My Subroutine"]]
    cond{"Yes<br/>or No?"}
    io[/"catch something..."/]

    st --> op1
    op1 --> cond
    cond -->|yes| io
    io --> e
    cond -->|no| sub1
    sub1 --> op1

    click st "http://www.google.com" _blank
    click e "http://www.google.com"
    click cond "http://www.google.com"
```
~~~

```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}}}%%
flowchart TD
    st(["Start"])
    e(["End"])
    op1["My Operation"]
    sub1[["My Subroutine"]]
    cond{"Yes<br/>or No?"}
    io[/"catch something..."/]

    st --> op1
    op1 --> cond
    cond -->|yes| io
    io --> e
    cond -->|no| sub1
    sub1 --> op1

    click st "http://www.google.com" _blank
    click e "http://www.google.com"
    click cond "http://www.google.com"
```

> 補足：`:>` リンクは安全のため `http://` / `https://` のみ有効です。また `<div class="flow">` は生 HTML ブロックとして解析されるため、ラベルに山括弧（`<tag>` 等）や Markdown 装飾を含める場合は ```` ```mermaid ```` 記法をご利用ください。旧 `flowchart.js` の記法リファレンスは[公式ページ](https://adrai.github.io/flowchart.js/)をご覧ください。



## Mermaid（Fullエディションのみ）

### フローチャート

```mermaid
flowchart TD
    A[開始] --> B{条件判定}
    B -->|Yes| C[OK]
    B -->|No| D[NG]
    C --> E[終了]
    D --> E
```

### シーケンス図

```mermaid
sequenceDiagram
    アリス->>ボブ: こんにちは
    ボブ->>アリス: やあ
```

### クラス図

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Duck: +String beakColor
    Duck: +swim()
    Fish: +int sizeInFeet
    Fish: +canEat()
```

### 状態遷移図

```mermaid
stateDiagram-v2
    [*] --> 停止中
    停止中 --> 起動中 : 電源ON
    起動中 --> 稼働中
    稼働中 --> 停止中 : 電源OFF
    稼働中 --> エラー : 異常発生
    エラー --> 停止中 : リセット
```

### ガントチャート

```mermaid
gantt
    title プロジェクト計画
    dateFormat  YYYY-MM-DD
    section 設計
    要件定義           :a1, 2025-01-01, 7d
    基本設計           :a2, after a1, 5d
    section 開発
    実装               :b1, after a2, 14d
    テスト             :b2, after b1, 7d
```

### 円グラフ

```mermaid
pie title 好きなプログラミング言語
    "TypeScript" : 45
    "Python" : 30
    "Rust" : 15
    "Go" : 10
```

### Gitグラフ

```mermaid
gitGraph
    commit id: "Initial commit"
    branch develop
    checkout develop
    commit id: "Add feature A"
    checkout main
    merge develop
    commit id: "Release v1.0"
```

### マインドマップ

```mermaid
mindmap
  root((プロジェクト))
    計画
      要件定義
      スケジュール作成
    実装
      フロントエンド
      バックエンド
    テスト
      単体テスト
      結合テスト
```

### ユーザージャーニー

```mermaid
journey
    title ECサイトでの商品購入ジャーニー
    section 1. 発見・検討
      商品の検索: 5: ユーザー
      口コミの確認: 3: ユーザー
      他社製品との比較: 2: ユーザー
    section 2. 購入手続き
      カートへの追加: 4: ユーザー
      ログイン・会員登録: 1: ユーザー, システム
      決済情報の入力: 2: ユーザー
    section 3. お届け・利用
      発送完了メールの受信: 5: システム
      商品の開封: 5: ユーザー
```
