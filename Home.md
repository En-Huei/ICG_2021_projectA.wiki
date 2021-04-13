# Welcome to the ICG_2021_projectA wiki!
互動式電腦繪圖_專題A_平面停車模擬
> Stanley Shih
> Chia Pei Hsu
> En Huei Wu


## 分工:車體部分基本上在過去的Lab內已有，重點應該在停車格的設置跟偵測有無停好
* 車庫環境(使用圖檔資源建置障礙物、方格)
* 車與環境的碰撞偵測
* 文字報告部分要提供主要程式的截圖(或許像上課投影片那樣?)跟分工表
* 10%可能加分──箭頭圖樣變色、停好車的計時跟計分、立體停車層轉換、烏賊車
## 施工流程:
### 場設:
* 鋪地磚、加設邊界碰撞(不加RigidBody,只加Collider,讓車碰到時直接原地停下)，兩者大小相同；
### 車體:(code: CarEntity
* 內設提供的車輛、車輪圖片，調好相對位置；
* 分別用Polygon跟Box Collider包住好做碰撞檢測，整個再用一個有RigidBody屬性的物件包起來；
* 確認車輛可以開動、碰到邊界會停下；
### 停車格:
* 使用各式照片布置停車場圖樣；附加Edge Collider劃出ㄇ形限制作為停車方式正確與否的檢查；
* 測試手動開車進格的難易度，認為除了原本轉彎、前後進退的功能外應加個剎車直接讓速度為0比較好；
* 增設"「」"型的碰撞線偵測同時碰到左前輪跟右後輪時代表已經停好了；(code: FL跟BR_reach
### 創意增設:
* 製作鍵盤圖像變色表示操作狀況，製作圖片時發現用Color來變色因為是濾鏡的關係，對黑色物體無效，一開始的照片要畫淡色系；
* 箭頭圖樣包起來掛在相機上，以便跟著畫面移動；(code: TracingCamera
* 停車計時附在停車格檢查線上，當偵測到停好時會連帶印出完成時間與結束遊戲；(code: FLBR_reach
* 碰撞扣分附在車體上，初始分數設為100，每次撞到東西會扣12分並印出目前分數，低於70分會印出嘲笑的文字；(code: CarEntity
* 不同樓層的轉換，以觸碰角錐作為轉換依據，製作兩個相似的場地，將車鏡一併移過去；(code: CheckPoint
* 烏賊車與殘影，隨著換幀同時創生新的暗色系車輛與煙霧照片；(code: CarEntity
## 4月8日demo
## 4月14日前以Github繳交文字報告、程式碼
### 事件:
* 將資料夾內的Scene更改名子後Unity居然開始Re-import，當下跟以前的project內的架構雖然還在，但資料卻有些消失了。


* 4月10日
嘗試用create new branch and clone from EH's project
add parking lot and boundary to the main scene and push to GitHub successfully
