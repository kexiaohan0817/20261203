# Formosa 福爾摩沙（20261203）
台灣介紹 3D 場景，p5.js 加 three.js。

## 執行
1. VS Code 開啟此資料夾。
2. 安裝擴充功能 Live Server，在 index.html 按右鍵選 Open with Live Server。
3. 也可直接雙擊 index.html（需連網載入 CDN）。

## 操作
- 滑鼠上下移動：俯角 50 到 20 度；滾輪：縮放；按住左鍵拖曳：旋轉
- W A S D 或方向鍵：移動主角小福；走近地標自動顯示介紹
- 1 / 2 / 3：鏡頭前往北、中、南平台
- 右上角：中英文切換、日夜切換

## 結構
index.html、css/style.css、js/data.js、js/core.js、js/objects.js、js/people.js、js/world.js、js/sketch.js

## 角色與移動（新增）
- 開局先設定暱稱、上衣顏色、頭髮顏色、帽子、背包、寵物；右上角 👤 可重新設定
- 暱稱會以 3D 方式漂浮在角色頭頂
- 滑鼠左鍵點擊地面，角色會走過去；也可用 W A S D 或方向鍵
- 不能走在水面上，也不會穿過樹、長椅、路燈、建築物與路人
