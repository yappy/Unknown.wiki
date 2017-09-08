## Hardware (メイン基板)
Raspberry Pi3 Model B

* USB 2.0 x4
  * PS4 コントローラとかもいけそう？
  * 元々は主にキーボードとマウスのため
* wifi
  * ブラウザ入り？
  * インターネット対戦もできるよ＾＾
* 3.5mm ジャック
* HDMI
  * スイッチですね分かります
* H.246, MPEG-4 ハードウェアエンコーダ/デコーダ
  * さすがに自動録画 + Share ボタン実装は消費電力がやばい気がする


wikipedia のスペック表  
https://ja.wikipedia.org/wiki/Raspberry_Pi

* CPU 4コア, GPU つよい, wifi 標準搭載, USB ポートも多い 
* 消費電力はちょっと大きいが入手性含めてこれが一番いい気がする

別売
* 公式 LCD タッチスクリーン
  * マルチタッチ静電容量型タッチスクリーン - 最大で指10本のタッチをサポート
  * 7インチディスプレイ
  * 800 x 480ピクセルの解像度 @ 60フレーム/秒(fps)
  * 24ビットRGBカラー
  * 視野角: 70 °
  * LCDタッチスクリーン

## 外装
* 3Dプリンタ！！？？？
* 要考察
  * 電源
  * LCD タッチスクリーンディスプレイ
  * 本体ボタン
  * USB ポート
  * HDMI ポート
  * 電池ボックス

## 電源
* 推奨: 2.5A, 5V
* micro USB 給電
  * ACアダプタ
    * 純正品は 2.5A, 5.1V
  * モバイルバッテリー電源
    * 2.4A しかなかなかなさそう？
	* 2.4A でもだいたい動くっぽい？
  * エネループ

Raspberry Pi3 Model Bの実際の消費電流はいったい何アンペアなのか？  
http://densikousaku.com/archives/387

## 入力
* タッチスクリーン
  * LCD ディスプレイの説明では、マウスとキーボード無しで OS の操作が可能とのこと
* USB 2.0 接続の joypad
* 本体ボタン (携帯機みたいな)
  * 要工作

## 音声
* 3.5mm ジャック
* HDMI
* USB スピーカー？
  * 電源がやや不安

## Kernel
* とりあえず Rasbian
* Graphics/MultiMedia 的になるので GUI 入り通常パッケージで？

## Shell
* X Window は立ち上げようと思う
* 最初はそのまま Gnome (だったっけ) で
* 時が来たら自作の何かに置き換える？

## Middleware
* SDL 

## Game SDK, lib, runtime, etc.
* 開発効率を考えるとマルチプラットフォーム性の高い方法がいい
  * SDL?
  * Debian Linux (PC) -> Raspbian Linux (実機)
  * Windows, Mac build

* お手軽系
  * ブラウザゲーム
    * JavaScript
    * ブラウザをフルスクリーンで起動する
* 中
  * SDL C/C++
  * Lua 等へエクスポート？
* ガチ
  * Raspberry Pi native API
  * OpenGL ES 2.0

Raspberry Pi VideoCore APIs  
http://elinux.org/Raspberry_Pi_VideoCore_APIs

raspberrypiでOpenGLESプログラミング  
http://mickey-happygolucky.hatenablog.com/entry/2016/09/17/122640

## DevEnv
* バックグラウンドプロセスと TCP 通信する？
