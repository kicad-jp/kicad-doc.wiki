# 現在の画面キャプチャ作業ステータス

File                     |画像数|キャプチャ | アサイン | 備考 |
-------------------------|------|-----------|----------|------|
CvPcb                    |  18* |  100%     | @kinichiro | poファイルの翻訳待ち |
Eeschema                 |   89 |   60%     | @nosuz   | 作業中 |
GerbView                 |   11 |  100%     | @nosuz   | poファイルの翻訳待ち |
Getting_Started_in_KiCad |   11 | [100%](http://kicad.jp/translate/Getting_Started_in_KiCad/Getting_Started_in_KiCad-ja.html)  | @kinichiro | |
IDF_Exporter             |    3 |   [67%](http://kicad.jp/translate/IDF_Exporter/IDF_Exporter-ja.html)     | @nosuz   | [図2](https://github.com/yoneken/kicad-doc/blob/japanese/src/IDF_Exporter/images/idf_select.png)のIDFファイルが必要 |
KiCad                    |    6 | [100%](http://kicad.jp/translate/KiCad/KiCad-ja.html)  | @nosuz |  |
Pcbnew                   |   118 | [3%](http://kicad.jp/translate/Pcbnew/Pcbnew-ja.html)   | @nosuz |  |
Pl_Editor                |  27* | [100%](http://kicad.jp/translate/Pl_Editor/Pl_Editor-ja.html) | @kinichiro | |

 - 画像数に'*'のある所は独立したenというディレクトリがあり、全てをキャプチャし直さなくてもよいかもしれません。
 - 次の場所のsrc以下の各ツールの下の images/ja_tmp/ というディレクトリに抜き出しました。
   https://github.com/nosuz/kicad-doc/tree/figure

#画像キャプチャのTips

 - Ubuntuでは、ウィンドウのみをキャプチャするには `Alt+PrtSc` で `gnome-screenshot` を起動するのが便利です。ただしこのショートカットではメニューを開いた状態をキャプチャできません。

 - メニューを開いた状態をキャプチャするには、次のコマンドで指定時間後にキャプチャする方法があります。
<pre>
  # 10秒後にアクティブ・ウインドウだけをキャプチャする。
  gnome-screenshot -w -d 10
</pre>