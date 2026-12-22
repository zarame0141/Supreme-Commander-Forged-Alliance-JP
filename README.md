# Supreme Commander: Forged Alliance 日本語化パッチ 1.3

[ダウンロード（ZIP）](https://github.com/zarame0141/Supreme-Commander-Forged-Alliance-JP/releases/download/v1.3/FAJP-1.3.zip) ・ [紹介ページと実機画像](https://zarame0141.github.io/Supreme-Commander-Forged-Alliance-JP/)

Steam英語版のメニュー、作戦説明、通信字幕、目標、ユニット解説などを日本語で表示します。前作の訳語を引き継ぎ、PLaMo 3 Translate 2Bの機械翻訳に手作業で修正を加えました。音声と映像内の文字は原版のままです。

第1.3版では、通信記録を開くと映像と字幕が背面に移ります。新しい通信が届いても本文を読めます。記録を閉じると、再生中の映像と字幕が元に戻ります。

![第1作戦の説明](briefing.png)

## 導入方法

1. ゲームを終了し、Steamの言語を英語に設定します。
2. ダウンロードしたZIPを展開します。Steamライブラリで本作の「管理」から「ローカルファイルを閲覧」を選びます。
3. 展開した fonts と gamedata を、bin がある階層にコピーします。フォントのシステム登録やMODの有効化は不要です。
4. 通常どおり起動し、メニューの「キャンペーン」などが日本語で表示されることを確認します。

第1.0～1.2版からの更新は gamedata/zz_FAJP.scd の差し替えだけで完了します。

## 英語に戻す方法

ゲーム終了後、次の2ファイルだけを削除します。フォルダごと削除しないでください。

~~~
gamedata/zz_FAJP.scd
fonts/FAJP-BIZUDPGothic.ttf
~~~

## 対象と注意事項

Windows版 Steam App 9420、Build 2845（ゲーム表示 1.6.6）向け。第1作戦の序盤を3陣営で確認し、通信記録の修正は1024×768のウィンドウ表示で検証しました。全編、他の解像度、オンライン対戦、FAFや他のMODとの併用は未確認です。誤訳や表示の乱れが残る場合があります。

非公式の個人向けパッチです。ゲーム本体が別途必要です。利用規約には改変・二次利用に関する制限があります。ご利用前に内容をご確認ください。 [Steam版利用規約](https://store.steampowered.com/eula/eula_9420)

フォントは BIZ UDPGothic © 2022 The BIZ UDGothic Project Authors を使用しています。[SIL Open Font License 1.1](FAJP-OFL.txt)

ゲームと掲載画像の権利は各権利者に帰属します。

## FAJP-1.3.zip の SHA-256

70e8b33170dd050390f37f5fcd051eeb4893043436e45cc6d441d382c10fbdc5
