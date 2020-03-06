スクリプトカメラに関する設定

![](https://raw.githubusercontent.com/eajtciv/SanyoCamera/master/docs/img/tab-camera.svg)

1. 設定項目切り替えタブ
1. [スクリプトカメラの追尾対象 マシンリスト](#MachineList)
1. [スクリプトカメラの追尾方法](#TrackingType)
1. [スクリプトカメラの有効/無効](#ScriptCamera)
1. スクリプトカメラ移動のスムージング
1. スクリプトカメラの角度
1. スクリプトカメラのオフセット位置
1. スクリプトカメラのオフセット角度
1. スクリプトカメラの移動速度
1. スクリプトカメラのストーキング追尾の距離
1. スクリプトカメラの視野角
1. スクリプトカメラの追尾応答速度


### MachineList
認識したマシンオブジェクトのリスト  
最上部はかならず自身のマシン

### TrackingType
| Name | Description |
----|---- 
|  Lock  | 対象マシンの方向に向ける |
| Fixed  | 対象に固定 |
|Stalking| 対象マシンを指定距離を維持しながら追尾 |
|  Free  | 自由移動 |

### ScriptCamera
スクリプトカメラ切り替え  
※有効でないと追尾しない