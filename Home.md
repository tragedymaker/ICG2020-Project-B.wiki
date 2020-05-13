# Game Introduction
本遊戲透過操作起重機完成設定的任務：將三個貨物放到車子上。
![image](https://github.com/tragedymaker/ICG2020-Project-B/blob/master/img/game%20scene.JPG) 

## How to Control
在本遊戲中可以切換兩個視角：自由視角以及滑輪視角。兩個視角透過鍵盤上的X鍵做切換。  

### Free Camera
![image](https://github.com/tragedymaker/ICG2020-Project-B/blob/master/img/free_camera.gif)  
透過鍵盤的上下左右鍵分別控制相機的移動，再利用滑鼠的點擊拖曳來完成相機的轉動。

### Trolley Camera
![image](https://github.com/tragedymaker/ICG2020-Project-B/blob/master/img/trolley_camera.gif)  
在滑輪視角下，相機會自動跟隨滑輪的位置移動。我們同樣可以利用鍵盤的上下鍵來操控滑輪向前向後，用鍵盤的左右鍵來操控吊桿的順逆時鐘轉動。
轉動達到定點位置時，用C跟Z鍵可以操控放下掛勾。而當掛鉤與貨物小於一定的距離時，按空白鍵可以伸出繩子吊住貨物，接著只要吊著貨物轉到車子上方再按空白鍵即可將貨物放下。

## Mission
將三個貨物分別吊到車上即可完成遊戲。  

# Code  
## Control  
兩個camera模式的切換由一boolean值決定。當該值是0時則上下左右鍵用來控制free_camera，而當該值是1時上下左右鍵用來控制鉤子以及滑輪。而切換該boolean值的鍵與切換camera的鍵同樣為X，如此一來在free_camera視角就可以操控free_camera移動，而在滑輪視角就可以操控滑輪移動。
![image](https://github.com/tragedymaker/ICG2020-Project-B/blob/master/img/code03.JPG)  
作此設定的原因是，我們希望能減少按鍵的使用並讓使用者使用上更直觀，不需要兩手要去按七八個按鍵，一律由上下左右鍵來控制。  

滑輪與鉤子控制的部分，我們設定成按C與Z時，連接滑輪與鉤子的線會增加或減少，藉由透過調整繩子的limit長度去保有放下鉤子同時又讓鉤子受重力影響的型態。  
而抓取貨物則如上課所教，在鉤子與貨物小於一定距離時，鉤子所射出的raycast射到貨物時貨物會變成黑色，然後按空白鍵則可以抓取貨物。
![image](https://github.com/tragedymaker/ICG2020-Project-B/blob/master/img/code01.JPG)  

## Detection  
在貨車載貨處放上三個plane，並在plane上放置trigger detection，當觸發後1.5秒時更改該物品的一個bool值，此舉是為了防止萬一物品被扔到車上經過一些翻轉後又掉落但卻被誤判為已經放上車子。  
當三個物品都被放上車後遊戲即結束。  
![image](https://github.com/tragedymaker/ICG2020-Project-B/blob/master/img/code02.JPG)  

# Extra Credit  
我們從Asset Store裡面下載Skybox相關的圖片，然後在asset裡面建立一個material，Shader選擇skybox > 6slided，再將六面的圖片套用上，但沒有改變Lightning的設定。  
地面的部分則是下載木頭花紋的圖片，創立一個Quad，設定大小，將材質套用上。如果想要花紋不隨scale降低解析，可以調整Tiling的數值。   
 

# Problems  
1.因為對於joint的概念還不是很熟悉，因此當初在作滑輪鉤子與貨物的時候反覆看了上課影片很多次，也作了許多次嘗試錯誤，才終於勉強把整個吊掛系統弄起來，但還是有些地方不是很滿意。  
比如說移動滑輪時鉤子的鐘擺特別的緩慢、或者是鉤子有時會歪向一邊、以及鉤子與貨物連接端的線不是吊在鉤子上而是吊在鉤子質心上，使得吊掛時看起來有點詭異。  

# Contribution
遊戲設計：邱筠雅、魏士傑  
程式部分：魏士傑  
背景：邱筠雅  

