<div align="center">

# 🎨 油畫調色 PK · 最多 4 人版

**從七支真實色號油畫顏料擠出有厚度的顏料，在木頭調色盤上以刮刀推開、拌勻，再畫上亞麻畫布——支援 2～4 人即時連線對戰與同機輪流對戰。**

[![Live Demo](https://img.shields.io/badge/線上開玩-GitHub%20Pages-1c1b1a?style=for-the-badge&logo=github)](https://huoshihi.github.io/oil-color-pk/)
[![Players](https://img.shields.io/badge/支援人數-1～4%20人-c0283a?style=for-the-badge)](https://huoshihi.github.io/oil-color-pk/)
[![Single File](https://img.shields.io/badge/架構-純單檔%20HTML5-b98a55?style=for-the-badge)](#技術架構與亮點)
[![Fork](https://img.shields.io/badge/Fork%20自-lcc--color%2Foil--color--pk-8a8580?style=for-the-badge)](https://github.com/lcc-color/oil-color-pk)

<br>

### 👉 [點此立即開始遊玩（huoshihi.github.io/oil-color-pk）](https://huoshihi.github.io/oil-color-pk/)

</div>

---

## 📸 畫面預覽

<table>
  <tr>
    <td width="68%" align="center">
      <img src="docs/gameplay-desktop.png" alt="桌機版四人即時記分板與木頭調色盤操作畫面">
      <br><sub><b>桌機版 4 人對戰畫面</b>：頂部多人記分板、參考色票、亞麻畫布與油畫厚塗調色盤</sub>
    </td>
    <td width="32%" align="center">
      <img src="docs/gameplay-mobile.png" alt="手機版四人對戰自適應畫面">
      <br><sub><b>手機版 RWD</b>：零捲軸精簡排版</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/gallery-4p.png" alt="四人五筆結算作品畫廊與每筆調色對照表">
      <br><sub><b>4 人結算畫廊</b>：依總分排名展示四幅五筆油畫與每筆參考色／調色對照</sub>
    </td>
    <td align="center">
      <img src="docs/round-summary.png" alt="單筆結束四人排行揭曉卡片">
      <br><sub><b>單筆排行揭曉</b>：每筆立即對照四人的色票與分數</sub>
    </td>
  </tr>
</table>

---

## ✨ 與原版（雙人版）的差異

本專案 Fork 自 [lcc-color/oil-color-pk](https://github.com/lcc-color/oil-color-pk)，完整保留原本的白色藝廊美學、厚塗油畫物理與單檔零建置架構，並全面升級為 **2～4 人多人對戰版**：

| 功能項目 | 原版（`lcc-color/oil-color-pk`） | 本 Fork（2～4 人版） |
| :--- | :--- | :--- |
| **連線房間人數** | 僅限 2 人 | **2 人／3 人／4 人**自由切換（預設 4 人） |
| **房間邀請方式** | 手動口頭報 4 位房號 | 支援「**複製房號**」與「**複製邀請連結（`?room=房號`）**」自動帶入 |
| **等候室管理** | 第 2 人加入即強制開局 | 即時座位列表、人滿自動開局，或滿 2 人由房主「**立即開始**」 |
| **線上隨機配對** | 2 人單一配對槽 | 支援 **2／3／4 人配對**（3、4 人使用獨立佇列避免與 2 人衝突） |
| **斷線與房主容錯** | 任一方離線即易卡關 | 等候室房主自動移交；對戰中有人斷線其餘玩家照常推進；支援重整重連 |
| **頂部記分板** | 固定左右 2 欄 | 2～4 人自適應版面，四色代表點、即時滴數與下筆狀態一目了然 |
| **結算畫面** | 雙人對比 + 3 分圓點 | **多人排名作品畫廊** + **5 筆參考色對照卡** + 一鍵存下作品 |
| **同機多人（離線）** | 無 | **新增 2～4 人同機輪流對戰**（免伺服器、各自獨立畫布、防偷看交接畫面） |

---

## 🎮 玩法與模式說明

### 基本規則
1. **看參考色**：每局共有 **5 筆**（從 99 種台灣常用色名色庫依難度由淺入深抽出，所有色票都能用 7 支顏料精準調出）。
2. **擠顏料與刮刀拌勻**：從 **7 支油畫顏料管**（鈦白 `PW6`、鎘黃 `PY35`、鎘紅 `PR108`、洋紅 `PV19`、群青 `PB29`、天藍 `PB35`、象牙黑 `PBk9`）擠出顏料到木頭調色盤，用滑鼠或手指當刮刀推開拌勻（或按「拌勻」輔助攪拌）。
3. **畫上畫布計分**：按「畫上畫布」將顏料以 72 根筆毛刷上亞麻畫布，系統以 **CIELAB 感知色差（ΔE）** 計算均勻度與精準度（單筆滿分 100，五筆總分滿分 500）。

### 支援的 4 種遊玩模式
- **🌐 建立多人房間（2～4 人連線）**：選擇人數後建立 4 位數房號，分享房號或邀請連結給朋友；所有人調同一個參考色、每筆限時 90 秒同步競速。
- **🎲 線上隨機配對（2～4 人）**：自動媒合相同人數設定的線上玩家；超過 2 人時房主可選擇等滿人或提前開局。
- **🤝 同機多人對戰（2～4 人離線）**：不需要網路或伺服器，適合聚會時輪流在同一台電腦／平板遊玩；可選不限時、60 秒或 90 秒，輪替時會自動遮蔽畫布與調色盤防止偷看配方，結束後每位玩家皆可各自下載油畫作品。
- **🎨 單人練習與排行榜**：可自由練手感並角逐「今日榜」與「總榜」（連線對戰分數同樣計入排行榜）。

---

## 🛠 技術架構與亮點

整個遊戲維持 **純單檔靜態網頁（[`index.html`](./index.html)）**，無需任何前端框架或建置工具：

- **厚塗油畫表面引擎（`Surf`）**：以 `Float32Array` 模擬顏料厚度場與對數空間（Log-RGB）減色混合，透過高度場法線計算 Blinn-Phong 濕潤高光，並實作半拉格朗日（Semi-Lagrangian）刮刀推擠與 72 根筆毛亞麻畫布筆觸。
- **色彩科學評分**：將混色結果轉為 CIE `L*a*b*` 色彩空間計算加權色差，使調色手感與肉眼視覺一致。
- **程式合成音效**：以 Web Audio API 即時合成擠顏料、刮除、刷筆觸、倒數滴答與勝負和弦（攪拌音效會優先載入本地 `stir.mp3` 並自動降級至 Freesound CC0 音源與濾波白噪音）。
- **多人即時同步結構（Firebase Realtime Database）**：

```text
Firebase RTDB
├── rooms/
│   └── <4位房號>/
│       ├── host, seed, state (waiting | playing | done)
│       ├── maxPlayers (2..4), round (1..5), roundStart, starting
│       └── players/<uid>/{ name, online, drops, joinedAt, res/r1..r5, img }
├── mm/
│   ├── waiting     # 2 人配對（相容原版格式）
│   ├── waiting3    # 3 人隨機配對佇列
│   └── waiting4    # 4 人隨機配對佇列
├── names/<key>     # 暱稱唯一性鎖定
├── lb/<key>        # 總排行榜
└── lbd/<YYYYMMDD>/ # 今日排行榜（UTC+8）
```

---

## 🚀 本機執行與自架部署

### 1. 本機預覽
直接用瀏覽器雙擊打開 [`index.html`](./index.html) 即可遊玩（單人練習與同機多人完全免伺服器）；若要測試 `?room=XXXX` 邀請連結，可啟動任一靜態伺服器：

```bash
# Python
python -m http.server 8000

# 或 Node.js
npx serve .
```

### 2. 部署到自己的 GitHub Pages
1. Fork 本儲存庫或推送程式碼至你的 GitHub Repository。
2. 前往 Repository 的 **Settings → Pages**，選擇 `main` 分支根目錄（`/`）儲存，約 30 秒後即可上線。

### 3. 設定自己的 Firebase Realtime Database（公開部署建議）
若打算公開分享給大量朋友使用（尤其是 **3／4 人隨機配對** 需具備 `mm/waiting3` 與 `mm/waiting4` 寫入權限，且免費方案上限為 100 同時連線），建議改連自己的 Firebase：

1. 前往 [Firebase Console](https://console.firebase.google.com/) 建立專案，並建立 **Realtime Database**。
2. 在 Realtime Database 的「**規則（Rules）**」分頁貼上本專案的 [`database.rules.json`](./database.rules.json) 並發布。
3. 到「**專案設定 → 你的應用程式 → 網頁應用程式**」複製 `firebaseConfig`（務必包含 `databaseURL`）。
4. 取代 [`index.html`](./index.html) 開頭的 `FIREBASE_CONFIG` 物件並推送更新即可。

---

## 📂 專案結構

```text
oil-color-pk/
├── index.html           # 完整遊戲單檔（HTML + CSS + 油畫引擎 + 2～4 人連線與同機對戰）
├── database.rules.json  # Firebase Realtime Database 安全規則與排行榜索引設定
├── docs/                # README 預覽截圖
└── README.md            # 專案說明文件
```

---

## 🙏 致謝與來源

- 原作專案：[lcc-color/oil-color-pk](https://github.com/lcc-color/oil-color-pk)（原版雙人線上遊玩：https://lcc-color.github.io/oil-color-pk/ ）
- 攪拌濕顏料音效：Freesound `#596549` by tothrec2（CC0 授權）
