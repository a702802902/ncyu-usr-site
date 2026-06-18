# 國立嘉義大學 USR 計畫網站

嘉禮尪仔文藝復興與創生——地方懸絲偶文化價值創新計畫

## 線上瀏覽

部署完成後，網站將可透過以下網址訪問：

```
https://你的GitHub帳號.github.io/儲存庫名稱/
```

## 如何部署到 GitHub Pages

1. 在 GitHub 建立一個新的 Repository（例如命名為 `ncyu-usr-site`）
2. 將本資料夾中的 `index.html` 上傳到該 Repository 的根目錄
3. 進入 Repository 的 **Settings → Pages**
4. 在 **Source** 選擇 `main` 分支、`/ (root)` 資料夾，點擊 **Save**
5. 等待約 1～2 分鐘，GitHub 會提供一個公開網址，網站即上線

## 檔案結構

```
.
├── index.html   # 網站主檔案（單一檔案，包含全部 HTML/CSS/JS）
└── README.md    # 本說明文件
```

## 技術說明

- 純靜態網頁，無需資料庫或後端伺服器
- 字型：Google Fonts（Noto Serif TC / Noto Sans TC，透過 CDN 載入）
- 圖示：Tabler Icons（透過 CDN 載入）
- 需要對外網路連線以載入上述 CDN 資源

## 網站內容

- 關於我們
- 計畫成員
- 最新消息
- 計畫沿革
- 計畫內容
- 計畫活動
- 衍生潛力點
- 計畫成果數位專區
- 聯絡我們（頁底）

## 更新內容

如需修改網頁內容，直接編輯 `index.html` 並重新上傳（覆蓋）至 GitHub Repository 即可，GitHub Pages 會自動更新部署。
