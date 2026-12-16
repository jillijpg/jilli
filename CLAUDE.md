# 吉粒攝影工作室 JILLI PHOTO STUDIO 網站

靜態網站，用 GitHub Pages 發布（main 分支根目錄）。網址：https://jillijpg.github.io/jilli/
擁有者不熟悉程式，請用繁體中文、簡短白話回覆。

## 檔案結構
- `index.html`：只負責轉址到 `jilli.html`，不要改。
- `jilli.html`：整個網站（單頁，hash 路由 #home #about #services #gallery #process #contact）。CSS、JS、成員圖都內嵌在這個檔案裡。
- `booth.mp4`：首頁照相亭動畫。
- `photos/`：作品照片。每張有兩個檔：`名稱-N.jpg`（放大用原圖，長邊約 1600px 內）與 `名稱-N-t.jpg`（縮圖，最長 640x960，品質約 82）。燈箱靠檔名把 `-t.jpg` 換成 `.jpg`，所以兩個檔名必須成對。

## 作品分類（作品頁與服務頁相同）
01 單人寫真：birthday 生日寫真、solo 個人寫真、holiday 特殊節日寫真
02 多人寫真：couple 情侶寫真、friends 朋友、family 家庭、wedding 婚宴
03 寵物寫真：pet 寵物寫真
`jilli.html` 內，每個分類是 `.cats` 裡的一張卡（`data-cat="..."`）。
- 還沒照片：`<div class="cat soon" data-cat="xxx">…整理中…</div>`
- 已有照片：改成 `<button class="cat" data-cat="xxx">`，封面用該分類第一張縮圖，副標寫「N 張」，並新增 `<div class="album" id="album-xxx" hidden>`，格式照抄 `album-couple` 或 `album-solo`（每張照片一個 `.ph` 按鈕，`data-i` 從 0 遞增，alt 要寫描述）。

## 新增照片流程
1. 把使用者給的照片轉成原圖 + 縮圖，放進 `photos/`，檔名 `分類-編號.jpg` / `分類-編號-t.jpg`（例如 `family-1.jpg`）。
2. 更新 `jilli.html` 對應分類的卡片與相簿（見上）。
3. 照片數量、封面、順序變動時，同步更新「N 張」與相簿標題的「N 張作品」。
4. 封面選看得到臉、構圖完整的那張；順序請簡單說明理由。
5. 縮圖尺寸要寫進 `<img width height>`。

## 設計規則（不要破壞）
- 青綠色手工紙質背景、米白貼紙邊、紅色 var(--red) 強調、金色 var(--gold) 小標。
- 手機與電腦版都要確認，不可橫向捲動。
- 吉祥物小吉會在進入「介紹」頁時彈出對話框，內容在 `jilli.html` 底部的 JS（物件 D）。
- 文案由使用者決定，不要自己改字或擅自補內容；需要補時要先說明。

## 發布
- 分支：`main`。改完先用白話列出「改了哪些檔案、新增幾張照片」，等使用者說「上傳」再執行：
  `git add -A` → `git commit -m "簡短中文說明"` → `git push`
- 不要 force push，不要刪除 repo 裡既有檔案，除非使用者明確要求。
- 推送後提醒使用者：約 1~2 分鐘後網站更新，要強制重新整理。
