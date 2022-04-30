頁腳為網站宣示版權的其中一種方式，因此網站的頁腳是非常重要的，但是大部分的 OneManager 主題都並未提供頁腳的內容，則此專案為您提供了此內容，接下來我們來看看如何實現頁腳的效果吧。

## 效果預覽

![小範圍](https://user-images.githubusercontent.com/37478187/166108129-2ef026a7-1a8c-4ccb-8403-6fa419b048db.png)
![全螢幕](https://user-images.githubusercontent.com/37478187/166108148-c5008573-4eb5-4a2f-af5c-a2f838fd8f98.png)

## 效果實現

1. 登入您的 OneManager 後台，並進入設定
2. 選擇 **`平台變數`** 頁面
3. 在 **`customScript`** 選項內，輸入 **`<script>document.getElementById("footer").innerHTML='頁腳內容';</script>`**
4. 套用設定
5. 等待緩存刷新，完成

**備註: 本人輸入之代碼 `<script>document.getElementById("footer").innerHTML='©2021-2022 <a href="https://tw527e.eu.org">TW527E</a> All rights reserved. <br> <a href="https://icp.gov.moe/?keyword=20220487" target="_blank">萌ICP备20220487号</a> <br> 新版雲端&nbsp;<a href="https://drive.tw527e.eu.org/OD/">OD版</a>&nbsp;<a href="https://drive.tw527e.eu.org/CF/">CF版<a>';</script>`**

## 注意事項

預設頁腳文字顏色將設為白色，並非主題的奶茶色。