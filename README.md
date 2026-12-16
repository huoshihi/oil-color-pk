# 油畫調色 PK（2～4 人多人版）

Fork 自 [lcc-color/oil-color-pk](https://github.com/lcc-color/oil-color-pk)（原版網頁：https://lcc-color.github.io/oil-color-pk/ ），擴充為支援 **2～4 人連線對戰** 與 **2～4 人同機輪流對戰** 的版本，並維持純單檔靜態網頁設計（`index.html`），可直接部署到 GitHub Pages。

## 新增與升級功能

- **2～4 人連線房間對戰**
  - 建立房間時可選擇 **2 人／3 人／4 人**（預設 4 人）。
  - 等候室即時顯示座位清單、人數進度、房主標記，並提供「**複製房號**」與「**複製邀請連結（`?room=房號`）**」。
  - 人滿自動開局；達到 2 人以上時，房主亦可按「**立即開始**」不等滿人直接開局。
  - 房主離線會自動移交房主權限；對戰中有玩家斷線時，其餘在線玩家仍可順利完成對戰不會卡關；支援同分頁重整後重連回房間。
- **2～4 人線上隨機配對**
  - 2 人配對沿用 `mm/waiting`，3 人與 4 人配對使用獨立佇列（`mm/waiting3`、`mm/waiting4`），避免與原版 2 人配對互相干擾。
- **2～4 人即時記分板與結算畫廊**
  - 頂部記分板依人數自適應排列（桌機單排、手機精簡版面），即時顯示所有玩家的代表色點、總分、滴數與已下筆狀態。
  - 每筆結束顯示參考色與全部玩家的調色對比及該筆冠軍；五筆結束後依排名展示所有人的五筆油畫作品與每筆調色對照表。
  - 支援線上「再來一把」（會自動帶入仍在線的所有玩家並清理已離線座位）與「存下我的作品」。
- **同機多人對戰（2～4 人，免連線）**
  - 不需要網路或 Firebase 即可與朋友在同一台電腦／平板輪流調色（支援不限時／60 秒／90 秒）。
  - 每位玩家擁有各自獨立的五筆畫布，輪替時設有交接遮罩避免偷看配方；每筆結束揭曉該筆排行，五筆結束展示多人作品畫廊並可各自存圖。

## 本地啟動預覽

可直接雙擊打開 `index.html` 遊玩（單人練習與同機多人免伺服器），或啟動任意靜態伺服器測試邀請連結與完整功能：

```bash
python -m http.server 8000
# 瀏覽器開啟 http://localhost:8000
```

## 推送到自己的 GitHub 並啟用 GitHub Pages

```bash
# 將 origin 指向你自己的 GitHub 儲存庫（原始來源已保留為 upstream）
git remote add origin https://github.com/<你的帳號>/oil-color-pk.git
git push -u origin main
```

推送後在 GitHub Repository 的 **Settings → Pages** 選擇 `main` 分支根目錄即可上線。

## 建議：換成你自己的 Firebase Realtime Database

若要公開部署給多人遊玩，建議建立自己的 Firebase 專案，避免與原版共用免費額度（Realtime Database 免費方案上限 100 同時連線，且 3／4 人隨機配對需開啟 `mm/waiting3` 與 `mm/waiting4` 權限）：

1. 前往 [Firebase Console](https://console.firebase.google.com/) 建立專案並啟用 **Realtime Database**。
2. 將本專案的 [`database.rules.json`](./database.rules.json) 貼到 Realtime Database 的「規則」分頁並發布。
3. 複製網頁應用程式的 `firebaseConfig`，取代 `index.html` 開頭的 `FIREBASE_CONFIG`（須包含 `databaseURL`）。
