# プルリクエストを WEB ブラウザだけで出す方法

git のコマンドやツールを使わずに、Github 上で WEB ブラウザだけでプルリクエストを出す手順をまとめました。

## 自分の作業ブランチの作成

1. 翻訳作業用ブランチを選択する（翻訳作業用ブランチは毎回異なります。この例では 'ja_5.0.0' となってます）

![](https://user-images.githubusercontent.com/4927823/38198967-d01ca86c-36c9-11e8-8e5f-463f3d50648d.PNG)

2. 翻訳作業用ブランチから自分の作業用ブランチを作る（この例では 'translate_cvpcb_ja' となってます）  
   他の人と被らないよう、自分の作業用ブランチの名前は  
   `「自分のアカウント名」+ '_' + 「マニュアル名」+ '_' + 「年月日」` 等にしてください。（例．taro_cvpcb_20180401）

![](https://user-images.githubusercontent.com/4927823/38198968-d0418e34-36c9-11e8-890c-e2ef89134e44.PNG)

## ファイルのダウンロード

3. 自分の作業用ブランチになっていることを確認（この例では 'translate_cvpcb_ja' となってます）

![](https://user-images.githubusercontent.com/4927823/38198969-d06c64ec-36c9-11e8-9a87-125b5eeca779.PNG)

4. 翻訳対象の po フォルダを開く（src -> マニュアル名 -> po）

![](https://user-images.githubusercontent.com/4927823/38198971-d0a9fcbc-36c9-11e8-80ce-e95df93390f8.PNG)

5. ja.po をダウンロードするために、ja.po のリンクをクリックする

![](https://user-images.githubusercontent.com/4927823/38198972-d0d3c5c4-36c9-11e8-8843-bbe0c83a51b9.PNG)

6. ja.po のページの右上の「Raw」を右クリックして「名前を付けてリンク先を保存」で ja.po をダウンロードする

![](https://user-images.githubusercontent.com/4927823/38198974-d0ffe942-36c9-11e8-99db-56bd4d3cc5a9.PNG)

7. 同様に po フォルダにある addendum.ja をダウンロードする

## 翻訳作業

8. PoEdit で ja.po を翻訳する

![](https://user-images.githubusercontent.com/4927823/38040304-28313db2-32ea-11e8-994b-f47bc1a8e1d0.png)

9. メモ帳以外のエディタ（サクラエディタ等）で addendum.ja を開き、  
   "//Translators put your names below here in the addendum file"  
   の下に自分のクレジットを追加する

![](https://user-images.githubusercontent.com/4927823/38199101-525dcf18-36ca-11e8-9220-6def5fc47af6.PNG)

## ファイルのアップロードとコミット

10. 4.のフォルダを開き（src -> マニュアル名 -> po）、自分の作業用ブランチになっていることを確認

11. 右上の「Upload files」ボタンをクリックする

![](https://user-images.githubusercontent.com/4927823/38198975-d12b6c0c-36c9-11e8-9856-8c7a283223fb.PNG)

12. 更新した ja.po と addendum.ja をブラウザ上にドラッグ＆ドロップする

![](https://user-images.githubusercontent.com/4927823/38198976-d159177e-36c9-11e8-8e6f-a4952a5643b8.PNG)

13. ja.po と addendum.ja が画面上に表示されてることを確認し、コミットメッセージを書いて、「Commit changes」をクリックする

![](https://user-images.githubusercontent.com/4927823/38198978-d18d4b7a-36c9-11e8-9309-bdfee9be8898.PNG)

## プルリクエストを出す

14. トップページに戻るので、そこから自分の作業用ブランチで「Compare & pull request」ボタンをクリックしてプルリクを出す

![](https://user-images.githubusercontent.com/4927823/38198961-cf11a4e0-36c9-11e8-9298-eb0a86090425.PNG)

15. 左側のプルリク投げ先のブランチを `kicad-jp/kicad-doc` にする

![](https://user-images.githubusercontent.com/4927823/38198962-cf37a2d0-36c9-11e8-987b-88ae1d96f89e.PNG)
    
16. 左側のプルリク投げ先のブランチを翻訳作業用ブランチにする（翻訳作業用ブランチは毎回異なります。この例では 'ja_5.0.0' となってます）

![](https://user-images.githubusercontent.com/4927823/38198963-cf6135c8-36c9-11e8-991c-8ff708421ad5.PNG)

17. ブランチが正しいこと、緑の "Able to merge." の文字列、自分の書いたコメントを確認

![](https://user-images.githubusercontent.com/4927823/38198964-cf9db5f2-36c9-11e8-80e0-3c2a12183511.PNG)

18. 1 commit であること、2 files changed であること、自分の行った変更がファイルに反映されていることを確認

![](https://user-images.githubusercontent.com/4927823/38198965-cfc5e838-36c9-11e8-839f-ba3a2c3a2247.PNG)

19. 「Create pull request」ボタンを押してプルリクを出す

![](https://user-images.githubusercontent.com/4927823/38198966-cff1a2d4-36c9-11e8-8557-bb98b900a337.PNG)

## マージ

プルリクエスト（PR）が採用されるとマージされ、プルリクエストのページに以下の Merge マークが出て、プルリクエストはクローズされます。

![](https://user-images.githubusercontent.com/4927823/38245902-f42e0154-377a-11e8-837d-6deb92fb49ff.PNG)

## 自分の作業ブランチの削除

マージされた自分の作業ブランチは、プルリクエストのページの下の方にある「Delete branch」ボタンを押して削除してください。

![](https://user-images.githubusercontent.com/4927823/38245903-f4ae2dfc-377a-11e8-81d5-bddf82bd5f71.PNG)

以上です。