# Chapter 121 Portfolio

一個以 HTML、CSS、JavaScript 製作的個人作品集網站，包含首頁介紹、關於我、精選作品、技能與聯絡區塊。版面採響應式設計，可直接部署到 GitHub Pages、Netlify 或 Vercel。

## 專案結構

```text
.
├── index.html   # 網站內容與區塊結構
├── styles.css   # 視覺設計、響應式排版與動畫
└── script.js    # 導覽列、年份與滾動顯示互動
```

## 本機預覽

使用任一靜態伺服器即可預覽，例如：

```bash
python3 -m http.server 4173
```

接著開啟 `http://localhost:4173`。

## 客製化建議

1. 將 `index.html` 中的姓名、職稱、作品名稱與聯絡方式替換成你的資訊。
2. 在精選作品卡片加入實際的專案連結、GitHub repo 或線上 demo。
3. 視需求調整 `styles.css` 的主色、字體與間距。
