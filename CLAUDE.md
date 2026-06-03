# 小山市提案書 — Claude Code 編集ガイド

このファイルはClaude Codeが資料を編集するときに読む指示書です。

---

## ファイル構成

```
index.html      ← スライドの本体。編集はここがメイン
styles.css      ← デザインシステム（クラス定義）。原則変更しない
deck-stage.js   ← スライドエンジン。変更禁止
assets/         ← 画像ファイル
CHANGELOG.md    ← 変更履歴（編集のたびに必ず記録する）
```

---

## 変更のルール

**編集したら必ずCHANGELOG.mdに記録すること。**

記録フォーマット：

```
## YYYY-MM-DD  担当者名

- 変更内容を箇条書きで
- スライド番号とセクション名も書く（例：スライド05「小山市のメリット」）
```

記録せずにコミットしない。

---

## スライドの構造

`index.html` はスライド1枚につき `<section>` が1つ。

```html
<!-- ============ 01 COVER ============ -->
<section data-label="表紙">
  <div class="slide">
    ...
  </div>
</section>
```

- `data-label` はスライドの識別名。変更しないこと
- スライドの追加は既存のものの後に `<section>` を追加する
- スライドの削除はコメントアウトで対応（`<!--` と `-->` で囲む）

---

## デザインシステム

### カラーパレット（CSS変数）

| 変数 | 値 | 用途 |
|---|---|---|
| `--navy` | `#15233F` | 見出し・強調テキスト・ボタン背景 |
| `--navy-2` | `#23386B` | セカンダリネイビー |
| `--blue` | `#2C6CB0` | アクセント・リンク・データ強調 |
| `--gold` | `#AE863A` | ウォームアクセント（使用は最小限に） |
| `--paper` | `#FBFAF6` | スライド背景（明るい面） |
| `--text` | `#283044` | 本文テキスト |
| `--text-2` | `#666C7B` | 補足テキスト・ラベル |
| `--on-navy` | `#EDEFF4` | ネイビー面上のテキスト |
| `--on-navy-2` | `#9FACC6` | ネイビー面上の補足テキスト |

**新しい色を追加しない。** 上記の変数を使う。

### フォント

| 変数 | フォント | 用途 |
|---|---|---|
| `--serif` | Noto Serif JP | 大見出し・スライドタイトル |
| `--sans` | Noto Sans JP | 本文・説明文 |
| `--num` | Outfit | 数字・英字ラベル・コード |

### スライドサイズ

固定サイズ **1920 × 1080px**。レスポンシブ対応は不要。

---

## よく使うCSSクラス

### レイアウト

```html
<div class="slide">          <!-- スライド全体の余白フレーム -->
<div class="row">            <!-- 横並び（flex row） -->
<div class="col">            <!-- 縦並び（flex column） -->
<div class="grow">           <!-- 余白を埋める（flex: 1） -->
<div class="center-y">       <!-- 縦中央揃え -->
```

### 見出しエリア

```html
<div class="head">
  <div class="sec-no"><span class="bar"></span>SECTION 01</div>
  <h2>スライドタイトル</h2>
</div>
```

### テキスト

```html
<p class="lead">大きめの説明文（30px）</p>
<p class="body">通常の本文（24px）</p>
<p class="muted">グレーのサブテキスト</p>
<span class="kicker">英字キャプション（ゴールド）</span>
```

### カード・パネル

```html
<div class="card">   <!-- 白背景カード -->
<div class="panel">  <!-- グレー背景パネル -->
```

### チップ（タグ）

```html
<span class="chip navy">ネイビー</span>
<span class="chip blue">ブルー</span>
<span class="chip gold">ゴールド</span>
<span class="chip ghost">アウトライン</span>
```

### リスト

```html
<!-- 番号付きリスト -->
<ul class="nlist">
  <li><span class="ix">1</span><span class="tx"><b>見出し</b> 説明文</span></li>
</ul>

<!-- チェックリスト -->
<ul class="clist">
  <li><span class="mk">&#10003;</span>項目</li>
</ul>
```

### ネイビー背景の区切りスライド

```html
<div class="slide divider center">
  <!-- ネイビー背景のセクション区切り -->
</div>
```

---

## 編集のやってはいけないこと

- `deck-stage.js` を変更しない
- `styles.css` に新しいクラスを追加しない（既存クラスで対応できることがほとんど）
- インラインスタイル（`style="..."`)で色・フォントをハードコードしない（CSS変数を使う）
- スライドサイズ（1920×1080）を変更しない
- `data-label` 属性を変更しない

---

## コミットの作り方

```
git add index.html CHANGELOG.md
git commit -m "スライド05 メリットの数値を更新"
git push
```

- コミットメッセージは日本語でOK
- `index.html` と `CHANGELOG.md` を必ずセットでコミットする
