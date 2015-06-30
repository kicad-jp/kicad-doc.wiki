**現在の翻訳ステータス**

File                     |文字列数|翻訳 | アサイン | 備考 |
-------------------------|------|------|----------|-------|
[CvPcb](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/CvPcb/po/ja.po)                    |  255 |   0% | 0名 | 優先度低 |
[Eeschema](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/Eeschema/po/ja.po)                 | 1292 |   39% | 0名 | 複数名希望 |
[GerbView](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/GerbView/po/ja.po)                 |  403 |   0% | 0名 |  |
[Getting_Started_in_KiCad](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/Getting_Started_in_KiCad/po/ja.po) |  326 |   100% | [チェック中](http://kicad.jp/translate/Getting_Started_in_KiCad/Getting_Started_in_KiCad-ja.html) |  |
[IDF_Exporter](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/IDF_Exporter/po/ja.po)             |   94 | 100% | [チェック中](http://kicad.jp/translate/IDF_Exporter/IDF_Exporter-ja.html) |  |
[KiCad](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/KiCad/po/ja.po)                    |  173 |  100% | [チェック中](http://kicad.jp/translate/KiCad/KiCad-ja.html) |  |
[Pcbnew](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/Pcbnew/po/ja.po)                   | 1178 |   99% | 1名 | 複数名希望 |
[Pl_Editor](https://raw.githubusercontent.com/yoneken/kicad-doc/japanese/src/Pl_Editor/po/ja.po)                |  230 | 100% | [チェック中](http://kicad.jp/translate/Pl_Editor/Pl_Editor-ja.html) |  |

**翻訳作業の概要**

 - 翻訳作業と聞いて身構える必要はありません．過去のドキュメントからのコピー＆ペーストが主要な作業になります，
 - 先に自分が担当する場所をメーリングリスト等で宣言してから翻訳を始めると，他の人と作業場所が被ってしまう被害を防げます．
 - 全てが終わってから報告しようとせず，その日その日に，できたところだけ細切れにして翻訳したファイルを送ってください．

**翻訳作業の心得**

 - なるべく，過去の翻訳のコピペで済ます
 - ドキュメント全体で，１つの単語には１つの訳語を当てるようにする

**翻訳対象となるファイル**

 - https://github.com/yoneken/kicad-doc/tree/japanese
 - この中の、`src/アプリケーション名/po/ja.po` が翻訳しなければならないファイルになります。

**翻訳作業で使うツール**

 - PoEdit http://osdn.jp/projects/sfnet_poedit/

**参照すべき過去のドキュメント**

 - http://bazaar.launchpad.net/~kicad-developers/kicad/doc/files/head:/doc/help/ja/

**KiCadドキュメント公式情報**

 - 旧版: https://code.launchpad.net/~kicad-developers/kicad/doc
 - 新版: https://github.com/KiCad/kicad-doc

**GitHubに関するFAQ**
<pre>
１）単独poファイルのダウンロード方法

例えばEeSchemaの場合は，EeSchemaのja.poがあるディレクトリ
https://github.com/yoneken/kicad-doc/blob/japanese/src/Eeschema/po/ja.po
に行って，「Raw」と書かれたボタンを押すと，生のファイルが開けます．
これはテキスト型式ですので，そのままお使いのブラウザの「ページを保存する」機能で保存してください．

２）画像ファイル の取り扱い

日本語の画像ファイルは，/it/や/po/に習って，/ja/ の下に置いてください．

３）改行や制御文字の取り扱い

こうした制御文字は，表記時のページの横幅などでも適切な位置が変わってくるため，poファイルの状態では判断ができません．
とりあえず，元の英文に近い場所に入れておいていただければ結構です．
あとでPDFに出力した段階で微調整をかけます．
</pre>