# KiCad マニュアル 日本語翻訳作業の流れ

## 安定版
安定版（リリース版、stable版）の KiCad マニュアルの日本語翻訳は以下の流れで行います。

1. KiCad 本家側でリリースが近付き翻訳開始のアナウンスメントが出る
2. 本家側の翻訳対象ブランチと日本側の同ブランチを同期する （例 4.0ブランチを合わせる）
3. 日本側で翻訳対象ブランチから翻訳作業ブランチを作成する （例 4.0 から 4.0.3ブランチを作る）
4. 翻訳作業ブランチ上で全ての ja.po を更新しコミットする （touch src/*.adoc してから make updatepo_ja する）
5. https://github.com/kicad-jp/kicad-doc/issues に翻訳作業連絡用の issue を作成して 翻訳作業ブランチを記載し、日本版翻訳作業開始のアナウンスとする
6. 翻訳者は 5. の翻訳作業連絡用 issue に担当したい文書を宣言し、4. の ja.po を Poedit 等を使って翻訳し、翻訳作業ブランチに PR を出す
7. 翻訳がまとまったら、日本側:翻訳作業ブランチ から 本家側:翻訳対象ブランチ へ PR を出す

上記の内、翻訳者の作業は 6. のみです。
2.～5. と 7. は kicad-jp/kicad-doc 管理者が行うものとします。

## 開発版
開発版のドキュメントの翻訳は現在行っていません。
原文の英語ドキュメントが更新されることで翻訳がすぐ無意味になってしまうためです。

# 翻訳作業の概要

 - 翻訳作業と聞いて身構える必要はありません。過去のドキュメントからのコピー＆ペーストが主要な作業になります。
 - 先に自分が担当する場所を https://github.com/kicad-jp/kicad-doc/issues の翻訳作業トピックで宣言してから翻訳を始めると、他の人と作業場所が被ってしまう被害を防げます。
 - 全てが終わってから報告しようとせず、その日その日に、できたところだけ細切れにして翻訳したファイルを送ってください。

# 翻訳対象となるファイル

 - 翻訳作業ブランチの `src/アプリケーション名/po/ja.po`

# 翻訳作業で使うツール

 - PoEdit https://poedit.net/ がよく使われています。
 - 設定は `ファイル -> 設定` で以下の箇所を設定しておくと良いと思います。   
   * [一般]：
     `名前`と`メール`を設定 (翻訳した ja.po に記録されます)
   * [上級者モード]：
     `改行` : "Unix(推奨)"、
     [レ]`折り返し` : 79、
     [　]`既存ファイルのフォーマットを保護する`  (ja.po の出力をメンバー間で統一するのに役立ちます)

# 参照すべき過去のドキュメント(日本語版4.0)

 - Cvpcb http://kicad.jp/translate/cvpcb.pdf
 - Eeschema http://kicad.jp/translate/eeschema.pdf
 - GerbView http://kicad.jp/translate/gerbview.pdf
 - ことはじめ http://kicad.jp/translate/getting_started_in_kicad.pdf
 - IDF_exporter http://kicad.jp/translate/idf_exporter.pdf
 - Kicad http://kicad.jp/translate/kicad.pdf
 - Pcbnew http://kicad.jp/translate/pcbnew.pdf
 - Pl_editor http://kicad.jp/translate/pl_editor.pdf

# KiCadドキュメント公式情報

 - https://github.com/KiCad/kicad-doc

# 翻訳作業 Tips

これまでの翻訳作業で得た Tips を以下にまとめます。

## 翻訳作業の心得

 - なるべく，過去の翻訳のコピペで済ます
 - ドキュメント全体で，１つの単語には１つの訳語を当てるようにする

## GitHubに関するFAQ
<pre>
１）単独poファイルのダウンロード方法

例えばEeSchemaの場合は，EeSchemaのja.poがあるディレクトリ
https://github.com/kicad-jp/kicad-doc/blob/ja_4.0.3/src/eeschema/po/ja.po
に行って，「Raw」と書かれたボタンを押すと，生のファイルが開けます．
これはテキスト型式ですので，そのままお使いのブラウザの「ページを保存する」機能で保存してください．

２）画像ファイル の取り扱い

日本語の画像ファイルは，/it/や/po/に習って，/ja/ の下に置いてください．

３）改行や制御文字の取り扱い

こうした制御文字は，表記時のページの横幅などでも適切な位置が変わってくるため，poファイルの状態では判断ができません．
とりあえず，元の英文に近い場所に入れておいていただければ結構です．
あとでPDFに出力した段階で微調整をかけます．
</pre>

## 翻訳メモ

### 入力時の注意事項
 コピペ部分要注意、最後に置換等をすること、KiCad翻訳のローカルルール

1. 句読点は全角
2. 引用符は(“)と(”) （半角ダブルクォーテーションは使えない）
3. 全角文字と半角文字の間には半角スペース( )を入れる

### 適切な訳語が見つからなかった原単語
 ニュアンスなので欧米人でも個人差大、訳語は意味合いで適宜変更が望ましい

1. border（暫定的な訳語：外形線）
　輪郭,外郭,外形：はっきりした境界を示していることを意味したい時に使う
2. outline（暫定的な訳語：アウトライン）
　輪郭,外郭,外形：すこし大まかな外形であることを意味したい時に使う（たいていは大きめ）
3. contour（暫定的な訳語：輪郭線）
　輪郭,外郭,外形：特に曲線を含んでいることを意味したい時に使う

### 原文のゆらぎ
 最終的に全て統一した方が分かりやすい、原文より優れた技術文書にできる

1. 以下の４つは全て同じものを示していると思われる。（実際は同じ論理の正論理記号と負論理記号のようなものを指す）
  alternate body style（暫定的な訳語：代替ボディスタイル）
  alternate symbol(s)（暫定的な訳語：代替シンボル）
  alternate symbolic representation（暫定的な訳語：代替シンボル表現）
  alternate representation（暫定的な訳語：代替(シンボル)表現）

# 現在の翻訳ステータス

File                     |文字列数|翻訳ステータス | プレビュー | アサイン | 備考 |
-------------------------|------|------|----------|-------|--------|
[CvPcb](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/cvpcb/po/ja.po)                    |  254 |  100% | [pdf](http://kicad.jp/translate/cvpcb.pdf) [epub](http://kicad.jp/translate/cvpcb.epub) | starfort |  |
[Eeschema](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/eeschema/po/ja.po)                 | 1292 | 100% | [pdf](http://kicad.jp/translate/eeschema.pdf) [epub](http://kicad.jp/translate/eeschema.epub) | starfort |  |
[GerbView](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/gerbview/po/ja.po)                 |  403 | 100% | [pdf](http://kicad.jp/translate/gerbview.pdf) [epub](http://kicad.jp/translate/gerbview.epub) | @kinichiro |  |
[Getting_Started_in_KiCad](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/getting_started_in_kicad/po/ja.po) |  327 | 100% | [pdf](http://kicad.jp/translate/getting_started_in_kicad.pdf) [epub](http://kicad.jp/translate/getting_started_in_kicad.epub) | @kinichiro |  |
[IDF_Exporter](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/idf_exporter/po/ja.po)             |   96 | 100% | [pdf](http://kicad.jp/translate/idf_exporter.pdf) [epub](http://kicad.jp/translate/idf_exporter.epub)  | starfort |  |
[KiCad](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/kicad/po/ja.po)                    |  175 | 100% | [pdf](http://kicad.jp/translate/kicad.pdf) [epub](http://kicad.jp/translate/kicad.epub) | @nosuz |  |
[Pcbnew](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/pcbnew/po/ja.po)                   | 1183 | 100% | [pdf](http://kicad.jp/translate/pcbnew.pdf) [epub](http://kicad.jp/translate/pcbnew.epub) | @miettal, starfort |  |
[Pl_Editor](https://raw.githubusercontent.com/kicad-jp/kicad-doc/japanese/src/pl_editor/po/ja.po)                |  230 | 100% | [pdf](http://kicad.jp/translate/pl_editor.pdf) [epub](http://kicad.jp/translate/pl_editor.epub) | starfort |  |
*プレビューの最終更新：[7d5b1dc](https://github.com/kicad-jp/kicad-doc/commit/7d5b1dc204e58f10e4293bff715e3c08924fcd8f) 2015年11月25日01時47分（JST）
