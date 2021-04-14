# Welcome to the ICG_2021_project A
互動式電腦繪圖_專題A_平面停車模擬
> 組員：
> En Huei Wu/
> Chia Pei Hsu/
> Stanley Shih
## 一、工作重點:
* 車庫環境(使用圖檔資源建置障礙物、方格)
* 車與環境的碰撞偵測與顯示
* 文字報告部分要提供主要程式的截圖跟分工表
* 10%加分部分──顯示輔助箭頭及圖樣變色、停車的計時跟計分、立體停車層轉換、烏賊車效果
## 二、分工表：
* 設計概念：En Huei Wu/ Chia Pei Hsu/ Stanley Shih
* 功能界定：En Huei Wu/ Chia Pei Hsu
* 場域設計：Chia Pei Hsu
* 程式設計：En Huei Wu/ Chia Pei Hsu
* 測試修正：Stanley Shih
* 加分部分：En Huei Wu/ Chia Pei Hsu/ Stanley Shih  
## 三、施工流程:
### 場設:
![0](https://github.com/En-Huei/ICG_2021_projectA/blob/267f68b96b41cf8a5b6e69cea3c0d5d868d49e6c/Pic%20for%20Report/Game%20Scene.png)
* 鋪地磚、加設邊界碰撞(不加RigidBody,只加Collider,讓車碰到時直接原地停下)，兩者大小相同；
![01](https://github.com/En-Huei/ICG_2021_projectA/blob/267f68b96b41cf8a5b6e69cea3c0d5d868d49e6c/Pic%20for%20Report/ObstableEntity.png)
### 車體:(code: CarEntity)
![1](https://github.com/En-Huei/ICG_2021_projectA/blob/fbc5202bc78e7eb0033c8914b099fa0bc32c97d2/Pic%20for%20Report/CarEntity.png)
* 內設提供的車輛、車輪圖片，調好相對位置；
* 分別用Polygon跟Box Collider包住好做碰撞檢測，整個再用一個有RigidBody屬性的物件包起來；
* 確認車輛可以開動、碰到邊界會停下；
* 測試手動開車進格的難易度，認為除了原本轉彎、前後進退的功能外應加個剎車直接讓速度為0比較好；
### 停車格:
* 使用各式照片布置停車場圖樣；附加Edge Collider劃出ㄇ形限制作為停車方式正確與否的檢查；
* 增設"「」"型的碰撞線偵測同時碰到左前輪跟右後輪時代表已經停好了；
(code: FL_reach)
![2](https://github.com/En-Huei/ICG_2021_projectA/blob/64e9a8e02a8e4916cdcff76637248932701e7b8d/Pic%20for%20Report/FL_reach.png)
(code: BR_reach)
![3](https://github.com/En-Huei/ICG_2021_projectA/blob/64e9a8e02a8e4916cdcff76637248932701e7b8d/Pic%20for%20Report/BR_reach.png)
### 創意增設:
* 製作鍵盤圖像變色表示操作狀況，製作圖片時發現用Color來變色因為是濾鏡的關係，對黑色物體無效，一開始的照片要畫淡色系；(code: Arrow)
![4](https://github.com/En-Huei/ICG_2021_projectA/blob/64e9a8e02a8e4916cdcff76637248932701e7b8d/Pic%20for%20Report/Arrow.png)
* 箭頭圖樣包起來掛在相機上，以便跟著畫面移動；(code: TracingCamera)
![5](https://github.com/En-Huei/ICG_2021_projectA/blob/64e9a8e02a8e4916cdcff76637248932701e7b8d/Pic%20for%20Report/TracingCamera.png)
* 停車計時附在停車格檢查線上，當偵測到停好時會連帶印出完成時間與結束遊戲；(code: FLBR_reach)
![6](https://github.com/En-Huei/ICG_2021_projectA/blob/64e9a8e02a8e4916cdcff76637248932701e7b8d/Pic%20for%20Report/FLBR_reach.png)
* 碰撞扣分附在車體上，初始分數設為100，每次撞到東西會扣12分並印出目前分數，低於70分會印出嘲笑的文字；(code: CarEntity)
![7](https://github.com/En-Huei/ICG_2021_projectA/blob/4c101e839f61f23292df41089cd19f1ee9ea9427/Pic%20for%20Report/CarEntity_Score.png)
* 不同樓層的轉換，以觸碰角錐作為轉換依據，製作兩個相似的場地，將車鏡一併移過去；(code: CheckPoint)
![8](https://github.com/En-Huei/ICG_2021_projectA/blob/4c101e839f61f23292df41089cd19f1ee9ea9427/Pic%20for%20Report/CheckPoint.png)
* 烏賊車與殘影，隨著換幀同時創生新的暗色系車輛與煙霧照片；(code: CarEntity)
![9](https://github.com/En-Huei/ICG_2021_projectA/blob/c2e5bcf2f529f4c171ff1d27c17282742ac52747/Pic%20for%20Report/CarEntity_Shadow.png)
## 四、心得：
> En Huei Wu/
> Chia Pei Hsu/
> Stanley Shih
* 這個專題主要在練習車輛移動操控與與物件碰撞偵測。從這個專題中，學到很多，例如車輛的移動，加速減速停止等，方向控制：如左轉右轉等。
* 在倒車入庫或路邊停車時，由於操控不易，所以常常會有碰撞情況產生。因此降低倒車速度與增設剎車控制，可以有效防止碰撞發生。
* 因為車輪很小不易看到，或無法辨識左右偏移角度，也造成操控困難，可以以輔助虛線呈現車輪，或另有圖示在畫面上，將有助於實際操控。
* 目前實際上車輛都有倒車雷達或鏡頭，可以發出聲音示警或將倒車影像放大，將可在後續增加，可使擬真程度增高。
* 為使專題有遊戲效果，增加計分功能與顯示，將可刺激使用者的意願。

## 五、工作日誌：
### 4月8日demo
### 4月14日前以Github繳交文字報告、程式碼
### 事件:
* 將資料夾內的Scene更改名子後Unity居然開始Re-import，當下跟以前的project內的架構雖然還在，但資料卻有些消失了。
* 4月10日
嘗試用create new branch and clone from EH's project
add parking lot and boundary to the main scene and push to GitHub successfully
