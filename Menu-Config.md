ライトに関する設定  
※コンフィグファイルは ```UserData/_scripts/config/SanyoCamera.json``` に保存されます

![](https://raw.githubusercontent.com/eajtciv/SanyoCamera/master/docs/img/tab-config.svg)

1. 設定項目切り替えタブ
1. [キー設定](#KeyConfig)
1. [スクリプトのスクリーンショット設定](#ScriptScreenshotConfig)

### KeyConfig
ボタンを押すと表示が ***[PRESS]...*** に変わり、そのの間はキー入力待機状態です  
未設定へは ***Esc*** 長押しです。 ***None*** になっていれば未設定状態です
| Name | Description |
----|---- 
| Camera Menu | メニューを開くキー |
| Camera Switch | スクリプトカメラ切り替えキー |
| Camera Smooth Move | カメラ移動のスムージング切り替えキー |
| Camera HightSpeed Move | カメラ移動の倍速化キー |
| Light Add | ライト追加キー |
| Script Screenshot | スクリプトスクリーンショットの撮影キー |

### ScriptScreenshotConfig
- ***Render Screenshot*** 撮影方法をRenderTextureとCaptureScreenshotを切り替え
- ***Resolution*** 撮影解像度設定  
  初期はDCI 4Kに設定されています
- ***Path*** 保存フォルダ設定  
  初期設定はHD_SSに設定されています
- ***OpenDirectory*** 保存先を開く