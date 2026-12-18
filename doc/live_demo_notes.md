# Vibe Coding 入門｜Live Demo Note

**時間：** 25 分鐘
**目標：** 由一個 Idea，用 AI 建立一個簡單網站，再用 GitHub Pages 免費 Publish 上網
**AI Agent：** Hermes Desktop（主要）／GitHub Copilot in VS Code（後備）
**觀眾：** 零 Coding 經驗，只睇唔跟做

---

## 1. 課前準備（Demo 前一日完成）

- [x] 喺 Desktop 開一個空 Folder：`vibe-demo`（已建好：`C:\Users\Tan\Desktop\vibe-demo`）
- [ ] VS Code 已經 Sign in GitHub（左下角見到 GitHub 名）
- [ ] Hermes Desktop 已經 Sign in，揀好 Model，試過一次 Prompt
- [ ] GitHub Copilot 已經可以用（後備方案）
- [ ] Browser 已登入 GitHub
- [ ] 預先開好以下 Tabs：
  - GitHub 首頁：`https://github.com`
  - Nous Portal：AI Models and Pricing：`https://portal.nousresearch.com/models`
- [x] **後備網站：** 已建好 Repository `vibe-demo-backup`（公開），GitHub Pages 已開
  - 後備網址：`https://charlie-ng-331.github.io/vibe-demo-backup/`
- [ ] 預先試行整個 Demo 一次，計時

**Demo 當日：**
- [ ] 關閉 Teams／Outlook 通知（Focus Assist）
- [ ] VS Code 字體放大（`Ctrl` + `+` 兩至三次）
- [ ] Browser Zoom 125%
- [ ] 收埋私人 Tabs 同 Bookmark Bar

---

## 2. 時間分配

| 步驟 | 內容 | 時間 |
|---|---|---:|
| 0 | 開場：介紹今日要整咩 | 1 分鐘 |
| 1 | 用 CRIT 寫 Prompt + AI Interview | 5 分鐘 |
| 2 | AI Agent 建立 HTML／CSS | 3 分鐘 |
| 3 | 喺 VS Code 查看 Project | 2 分鐘 |
| 4 | 用 Browser Preview | 2 分鐘 |
| 5 | Follow-up Prompt 改善 Design | 4 分鐘 |
| 6 | Git Commit 儲存版本 | 2 分鐘 |
| 7 | Push 去 GitHub | 2 分鐘 |
| 8 | 開 GitHub Pages + 分享網址 | 3 分鐘 |
| — | 緩衝時間（AI 慢／出錯） | 1 分鐘 |
| | **Total** | **25 分鐘** |

---

## 3. Demo 步驟

### 步驟 0：開場（1 分鐘）

**講：**
> 「而家我會由零開始，示範由一個 Idea 去到一個公開網站。大家唔使跟住做，睇整個流程就得。今日我會整一個簡單嘅個人介紹網站。」

---

### 步驟 1：用 CRIT 寫 Prompt（5 分鐘）

**做：**
1. 開 Hermes Desktop
2. 揀 `vibe-demo` 做 Project Folder（按 Hermes Desktop 實際介面操作）
3. 貼上以下 Prompt：

```text
我係一個完全冇 Coding 經驗嘅初學者，想整一個簡單嘅個人介紹網站。

請你扮演一位有經驗嘅 Web Developer。

開始之前，請先問我問題，了解我想要嘅網站內容同設計，每次只問一條問題，最多問 4 條。

了解清楚之後，請喺呢個 Folder 建立一個 index.html，所有 CSS 都放喺同一個 File 入面。網站要簡潔、淺色背景、適合手機瀏覽。
```

**講：** 逐段指出 C、R、I、T。

**AI 問問題時，預備好答案：**

| 可能問題 | 答案 |
|---|---|
| 網站係關於咩？ | 個人介紹，介紹我自己同我嘅興趣 |
| 想要咩 Section？ | 自我介紹、3 個興趣、Contact |
| 鍾意咩顏色／風格？ | 淺色、紫色同珊瑚色做重點色，簡潔 |
| 名同內容？ | 用 Demo 名，例如「Charlie 嘅小天地」，興趣：行山、咖啡、攝影 |

**重點講：**
> 「留意 AI 冇即刻寫 Code，而係先問我問題。呢個就係 Interview 嘅作用，幫我諗返漏咗嘅細節。」

⚠️ **唔好**用真實電話、Email 或者公司資料，因為網站最後會公開。

---

### 步驟 2：AI Agent 建立 HTML／CSS（3 分鐘）

**做：** 等 AI 完成，留意佢有冇建立 `index.html`。

**講：**
> 「AI 而家喺我部電腦入面直接建立 File，呢個就係同 Chatbot 嘅分別：唔使我 Copy & Paste。」

**如果 AI 慢：** 趁等嘅時間，簡單重溫 Plan → Act → Check。

---

### 步驟 3：喺 VS Code 查看 Project（2 分鐘）

**做：**
1. 開 VS Code → **File → Open Folder** → 揀 `vibe-demo`
2. 左邊 Explorer 撳 `index.html`

**講：**
> 「呢度就係 AI 寫嘅 Code。大家唔需要睇得明每一行，只要知道 AI 整咗咩 File、喺邊度就得。」

---

### 步驟 4：用 Browser Preview（2 分鐘）

**做：**
1. 喺 VS Code 左邊 `index.html` 撳右鍵 → **Reveal in File Explorer**
2. Double-click `index.html`，用 Browser 開啟
3. 將 Browser 視窗收窄，示範手機版效果

**講：**
> 「呢一步就係 Review & Test。AI 話完成，我哋都要自己睇吓啱唔啱。」

---

### 步驟 5：Follow-up Prompt 改善 Design（4 分鐘）

**做：** 返去 Hermes Desktop，揀一至兩個 Prompt：

```text
個標題可以大啲同置中嗎？另外加一個「返回頂部」嘅 Button。
```

```text
興趣部分改成三張卡片並排顯示，喺手機上就變成上下排列。
```

改完後返 Browser 撳 **Refresh**（`F5`）。

**講：**
> 「唔需要一次做到完美。講清楚你睇到咩、想要咩，一次改一樣嘢就得。」

**順便講 Cost（30 秒）：**
> 「每次對話都會用 Token。對話越長、Project 越大，用得越多。」（可以切去 Nous Portal Tab 快速睇一眼）

---

### 步驟 6：Git Commit 儲存版本（2 分鐘）

**做：**
1. VS Code 左邊撳 **Source Control** 圖示（分支形狀，或 `Ctrl` + `Shift` + `G`）
2. 撳 **Initialize Repository**
3. Message 輸入：`My first website`
4. 撳 **Commit**（如果問要唔要 Stage 所有 Changes，揀 **Yes**）

**講：**
> 「呢一步就係打機嘅 Save Point。之後 AI 改壞咗，都可以返嚟呢個版本。」

---

### 步驟 7：Push 去 GitHub（2 分鐘）

**做：**
1. 喺 Source Control 撳 **Publish Branch**
2. 揀 **Publish to GitHub public repository**
3. Repository 名用 `vibe-demo`
4. 完成後撳 **Open on GitHub**

**講：**
> 「而家個 Project 已經放咗上 GitHub。揀 Public 係因為免費嘅 GitHub Pages 需要 Public Repository，所以記住唔好放敏感資料。」

---

### 步驟 8：開 GitHub Pages + 分享網址（3 分鐘）

**做：**
1. 喺 GitHub Repository 撳 **Settings**
2. 左邊撳 **Pages**
3. Source：**Deploy from a branch**
4. Branch：**main**，Folder：**/ (root)** → **Save**
5. 等 1–2 分鐘，Refresh，上面會出現網址：
   `https://<GitHub username>.github.io/vibe-demo/`
6. 撳網址開啟網站

**等嘅時候講：**
> 「GitHub 而家幫我哋將網站放上網，通常一至兩分鐘就得。呢個就係今日嘅 Homework：大家返去照住呢個流程，整一個屬於自己嘅網站。」

**收尾講：**
> 「由一個 Idea 到一個公開網站，我全程都冇自己寫過一行 Code，主要都係同 AI 溝通。」

---

## 4. 後備方案

| 問題 | 處理方法 |
|---|---|
| Hermes Desktop 太慢或出錯 | 轉用 GitHub Copilot：VS Code 撳 Chat 圖示，揀 **Agent** Mode，貼同一個 Prompt |
| AI 整出嚟嘅網站唔理想 | 用 Follow-up Prompt 修改；越改越亂就用 Git 返去上一個 Commit，順便示範 Rollback |
| 網絡問題 | 直接開預先準備好嘅 `vibe-demo-backup` 網站同 Repository，講解流程 |
| Publish to GitHub 失敗 | 檢查 VS Code 有冇 Sign in GitHub；真係唔得就開後備 Repository |
| GitHub Pages 未出網址 | 繼續講 Homework，一陣再 Refresh；仍未得就開後備網站 |
| Repository 名已經用咗 | 改名，例如 `vibe-demo-2`，網址會跟住改 |

---

## 5. Demo 完成後

- [ ] 喺 Chat 分享網站網址
- [ ] 提醒 Homework：揀主題、建立網站、Publish、分享 URL
- [ ] 提醒：網站係公開嘅，唔好放敏感資料
- [ ] 課後可以 Delete Demo Repository（Settings → 最底 **Delete this repository**）
