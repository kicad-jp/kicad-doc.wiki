# 現在の画面キャプチャ作業ステータス

File                     |画像数|キャプチャ | アサイン | 備考 |
-------------------------|------|-----------|----------|------|
CvPcb                    |  18* |  [100%](http://kicad.jp/translate/CvPcb-ja.pdf)     | @kinichiro |  |
Eeschema                 |   89 |  [100%](http://kicad.jp/translate/Eeschema-ja.pdf)     | @nosuz   |  |
GerbView                 |   11 |  100%     | @nosuz   |  |
Getting_Started_in_KiCad |   11 | [100%](http://kicad.jp/translate/Getting_Started_in_KiCad-ja.pdf)  | @kinichiro | |
IDF_Exporter             |    3 |   [100%](http://kicad.jp/translate/IDF_Exporter-ja.pdf)     | @nosuz   |  |
KiCad                    |    6 | [100%](http://kicad.jp/translate/KiCad-ja.pdf)  | @nosuz |  |
Pcbnew                   |   118 | [100%](http://kicad.jp/translate/Pcbnew-ja.pdf)   | starfort, @nosuz |  |
Pl_Editor                |  27* | [100%](http://kicad.jp/translate/Pl_Editor-ja.pdf) | @kinichiro | |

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