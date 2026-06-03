# 小山市 地域創生DX事業 提案書

小山市向けのWebスライド提案書です。ブラウザで開くだけで動くHTMLファイルで作られています。

---

## この資料を見る

`index.html` をダブルクリックするだけでブラウザで開きます。インターネット接続は不要です。

---

## 一緒に資料を編集する方法（GitHub初心者向け）

### 1. 準備（最初の1回だけ）

**Gitをインストールする**

- Mac：ターミナルを開いて `git --version` と入力。エラーが出たら https://git-scm.com からインストール
- Windows：https://git-scm.com からインストール

**GitHubアカウントを作る**

- https://github.com にアクセスして「Sign up」でアカウント登録

**このリポジトリをパソコンにダウンロードする（クローン）**

1. このページの緑の「Code」ボタンをクリック
2. 「Download ZIP」を選んで解凍する（Gitに慣れていない場合はこちらが簡単）

または、ターミナル / コマンドプロンプトで：

```
git clone https://github.com/Kengo-Iwkiri/oyama-city-proposal.git
```

---

### 2. ファイルの構成

```
oyama-city-proposal/
├── index.html      ← スライドの本体。ここをブラウザで開く
├── styles.css      ← デザイン（色・フォント・レイアウト）
├── deck-stage.js   ← スライドを動かすスクリプト
└── assets/
    ├── logo-unispect.png        ← ロゴ（カラー）
    └── logo-unispect-white.png  ← ロゴ（白）
```

**編集するのは基本的に `index.html` だけです。**

---

### 3. 内容を編集する

`index.html` をテキストエディタで開きます（VSCode、メモ帳など何でも可）。

スライドは `<section>` タグで区切られています：

```html
<!-- ============ 01 COVER ============ -->
<section data-label="表紙">
  ...ここが表紙スライドの中身...
</section>

<!-- ============ 02 AGENDA ============ -->
<section data-label="目次">
  ...ここが目次スライドの中身...
</section>
```

**文字を変えるには：**
変えたいテキストを探して直接書き換えます。例えば日付を変える場合：

```html
<!-- 変更前 -->
<span>2025年</span>

<!-- 変更後 -->
<span>2026年</span>
```

---

### 4. 変更をGitHubに反映する

編集したファイルをGitHubに反映する手順です。

**ターミナル / コマンドプロンプトで、ダウンロードしたフォルダに移動してから：**

```
cd oyama-city-proposal
```

**変更を保存してアップロード：**

```
git add index.html
git commit -m "○○を修正"
git push
```

`○○を修正` の部分は何を変えたか分かる言葉を書いてください（例：「表紙の日付を2026年に変更」）。

---

### 5. 最新版を取得する

他の人が編集した内容を自分のパソコンに反映するには：

```
git pull
```

---

### 困ったとき

- 黒瀬（kurose@re-tro.net）に連絡してください
- GitHubのIssuesページに書き込むと履歴が残って便利です
