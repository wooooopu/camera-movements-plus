# AGENTS.md - 影視鏡頭語言知識庫與互動系統開發規範

本文件為本專案的工程與內容協作指南。旨在規範人類開發者與 AI 代理（Agents）在新增、修改鏡頭語言知識、案例庫及互動模擬模組時，遵循一致的架構設計、資料契約（Schema）、命名規則與品質標準。

---

## 1. 專案核心定位與目標 (Project Scope)

1. **教學痛點**：攝影初學者常有「無目的運鏡」的通病，甚至出現「往上 Pan」等基本術語與觀念錯誤。
2. **解決方案**：
   - 以「機位固定旋轉」與「空間實體位移」為核心軸線，徹底區分運鏡物理本質。
   - 透過「第一人稱觀景窗 (HUD)」與「第三人稱機位 (Rig)」雙視角互動模擬器，提供即時動態對照。
   - 以世界經典影視作品為案例，結合 16:9 裁切劇照輪播與精準秒數影片跳轉，強調鏡頭的情緒心理與敘事動機。
3. **核心哲學**：「如果不知該怎麼動，不如不要動（If in doubt, hold the shot）。」

---

## 2. 目錄架構與職責劃分 (Repository Structure)

專案採純原生技術架構（Zero-build Dependency），嚴禁引入需編譯的重型框架，確保雙擊即可執行：

```text
├── AGENTS.md                   # [核心] AI 與開發者協作規範、Schema 契約與擴充 SOP (本文件)
├── README.md                   # 專案總覽、快速啟動與架構說明
├── index.md                    # [總庫] 鏡頭語言知識體系與影視案例總索引（人類可讀文檔）
├── index.html                  # 網站主頁面（單頁式響應式架構，含即時 HUD 模擬器與播放彈窗）
├── css/
│   └── style.css               # 電影院紅黑美學樣式表（含放映機中央聚光與 HUD 樣式）
├── js/
│   ├── data.js                 # 核心資料層 (Single Source of Truth, SSOT)
│   └── app.js                  # 視圖控制器（模擬器運鏡動畫、輪播控制器、彈窗控制器）
├── content/
│   └── cases/                  # [知識庫存檔] 各運鏡深度 Markdown 文件
│       ├── pan.md              # 水平運鏡解析與案例
│       ├── tilt.md             # 垂直俯仰運鏡解析與案例
│       ├── boom.md             # 升降運鏡解析與案例
│       ├── dolly.md            # 推拉橫移運鏡解析與案例
│       └── template.md         # 未來擴充新運鏡的標準 Markdown 範本
└── 【一鍵啟動網站預覽】.bat      # 本地伺服器啟動腳本（解決 YouTube Error 153）
```

---

## 3. 領域術語與邊界防護 (Terminology Guardrails)

AI 產生任何文案、註解或程式碼時，必須嚴格遵守以下影視產業規範，杜絕幻覺與口誤：

1. **嚴禁「往上 Pan / 往下 Pan」**：
   - Pan 僅能用於水平旋轉（Yaw 軸向左右擺動）。
   - 垂直方向擺動必須使用 **Tilt Up（仰角）** 或 **Tilt Down（俯角）**。
2. **嚴格區分「原地旋轉」與「空間位移」**：
   - 機位不動，僅鏡頭旋轉：`Pan`（水平）、`Tilt`（垂直）。
   - 機位實體移動：`Dolly / Truck`（水平前後推拉與左右平移）、`Boom / Crane`（垂直上下升降）。
3. **嚴格區分「Dolly」與「Zoom」**：
   - `Dolly`：實體推動攝影機，前景與背景產生視差位移（Parallax），空間具有立體感。
   - `Zoom`：相機位置完全不變，僅調整光學鏡頭焦距，背景被壓縮扁平化，前後景無視差變化。
4. **語系與名詞標準**：
   - 一律使用台灣影視業界常用繁體中文術語（分鏡、運鏡、推拉、橫搖、俯仰、升降、滑軌、雲台、時碼）。

---

## 4. 資料契約與結構規範 (Data Contract Specification)

所有前端渲染均來自 `js/data.js` 的 `CAMERA_DATA` 物件。AI 新增內容時必須完全符合以下資料契約：

### 4.1 運鏡技術物件 (`CAMERA_DATA.techniques[]`)

```javascript
{
  id: "orbit",                         // 唯一鍵值，全英文小寫
  name: "Orbit / Arc",                 // 英文名稱
  chineseName: "環繞運鏡",              // 中文正式名稱
  category: "空間位移 (Translation)",   // 原地旋轉 (Rotation) 或 空間位移 (Translation)
  axis: "環形水平軸向 (360度環繞)",       // 運動軸向說明
  difficulty: "★★★☆☆ (滑軌/手持穩定)",  // 難度星級與必備器材
  gear: "環形軌道、三軸穩定器、滑輪推車", // 常見實務器材
  humanMetaphor: "如同繞著對話者周圍踱步觀察", // 直觀動作比喻
  coreAction: "攝影機以主體為圓心，維持等距進行圓弧狀繞行位移。", // 物理動態一句話精準定義
  narrativePurposes: [                 // 敘事功能列表（3項）
    "凝聚戲劇焦點，營造英雄登場的宏大氣勢",
    "展現二人對峙談判時緊繃的心理張力",
    "交代主體與四周多維環境的空間關聯"
  ],
  emotionalImpact: "強化儀式感、懸疑感或深陷風暴核心的心理體驗。", // 觀眾心理感受
  commonMistakes: "繞行半徑不均導致被攝者出框；背景雜亂造成視覺暈眩。", // 新手避坑警語
  filmCases: [ ... ],                  // 影視案例陣列（詳見 4.2）
  interactiveState: {                  // 模擬器連動設定
    cameraAction: "rotate-y",          // 機位動作 CSS 類別
    viewDelta: "horizontal-pan",       // 觀景窗視差 CSS 類別
    label: "Orbit 360°"                // 狀態列顯示文字
  }
}
```

### 4.2 經典案例物件 (`filmCases[]`)

```javascript
{
  title: "《黑客任務》(The Matrix, 1999)",      // 片名與上映年份
  director: "The Wachowskis",                  // 導演
  scene: "尼歐在天台閃避子彈時，鏡頭進行 360 度子彈時間環繞。", // 經典場景具體描述
  effect: "定格瞬間的多視角環繞，徹底打破時空維度，創造影史經典的超現實視覺。", // 鏡頭語言效果解析
  videoUrl: "https://www.youtube.com/watch?v=VIDEO_ID&t=45s", // YouTube 觀看連結（務必帶 &t= 秒數）
  embedUrl: "https://www.youtube.com/embed/VIDEO_ID?start=45&autoplay=1", // 內嵌播放連結（務必帶 start= 秒數）
  posterUrl: "https://image.tmdb.org/t/p/w500/POSTER_ID.jpg", // 官方 16:9 電影海報/劇照路徑
  videoLabel: "觀賞子彈時間經典鏡頭 (45秒起)"   // 按鈕輔助標籤
}
```

---

## 5. 內容擴充標準作業程序 (Expansion SOP)

當需要新增一個「新運鏡（Technique）」或新增一個「新影視案例（Film Case）」時，AI 必須嚴格執行「三層同動」工作流程：

### 流程步驟：

```mermaid
flowchart TD
    Step1["步驟 1：建立/更新知識庫文件\n(content/cases/<id>.md)"] --> Step2["步驟 2：同步編入總文檔索引\n(index.md)"]
    Step2 --> Step3["步驟 3：寫入資料驅動層\n(js/data.js)"]
    Step3 --> Step4["步驟 4：前端自動化渲染與驗證\n(index.html & app.js)"]
```

1. **第一層：知識庫 Markdown 歸檔**
   - 複製 `content/cases/template.md` 建立對應的 Markdown 文件（例如 `content/cases/zoom.md`）。
   - 填入基本定義、導演意圖、鏡頭心理學與 YouTube 精準時間戳連結。
2. **第二層：文檔索引同步**
   - 開啟 `index.md`，在對應章節補上摘要、海報連結與片名索引，維持全域文檔的一致性。
3. **第三層：資料庫同動**
   - 依照第 4 節的 Data Contract，將資料寫入 `js/data.js` 的 `CAMERA_DATA`。
   - 確保 `embedUrl` 帶有 `start=XXX`，`videoUrl` 帶有 `&t=XXXs`。
4. **第四層：自動渲染與品質確認**
   - 網站首頁會透過 `app.js` 自動將新案例渲染為 16:9 輪播卡片（Carousel）。
   - 檢查：
     - 海報點擊是否可正常喚起彈窗。
     - 彈窗內的「⏱️ 片段時間戳」是否正確解析為 `MM:SS 處起`。
     - 「▶ 以精準時間軸開啟觀看」是否直達指定片段。

---

## 6. AI 任務執行提示詞範本 (AI Prompt Recipe)

當人類向 AI 發出擴充需求時，可直接套用以下規範指令：

> **擴充指令範本**：  
> 「請依照 `AGENTS.md` 的三層同動規範，為專案新增【Zoom 光學變焦】運鏡：  
> 1. 於 `content/cases/zoom.md` 撰寫完整解析，並收錄《計程車司機》與《凡爾賽宮》之經典案例。  
> 2. 同步更新 `index.md`。  
> 3. 依照 `AGENTS.md` 第 4.1 與 4.2 節 Schema，將結構化資料寫入 `js/data.js`。  
> 4. 注意術語護欄：清楚辨析 Dolly 與 Zoom 的視差本質，禁止出現往上 Pan 等錯誤。」

---

## 7. 驗證與發布前檢查表 (Pre-flight Verification Checklist)

在任何修改完成前，AI 必須逐項核對以下清單：

- [ ] **術語檢查**：全文搜尋是否殘留「往上 Pan」、「往下 Pan」等不當名詞。
- [ ] **Schema 完整度**：`js/data.js` 的所有欄位型別是否齊全，未缺少 `interactiveState` 或 `filmCases`。
- [ ] **時間戳雙向綁定**：每個影視案例的 `embedUrl` (start=秒數) 與 `videoUrl` (&t=秒數) 是否完全一致。
- [ ] **視覺畫幅規格**：海報圖片容器是否維持 16:9 比例裁切，且包含載入失敗時的 fallback 備用圖。
- [ ] **零構建驗證**：專案是否能在無 Node.js/編譯器的純瀏覽器環境下，雙擊 `index.html` 正常運作。
- [ ] **本機伺服器支援**：雙擊 `【一鍵啟動網站預覽】.bat` 是否能在 `http://localhost:8080` 免跳轉播放。

---

*文檔版本：v1.2.0 | 維護者：專案開發組 | 遵循協議：MIT License*
