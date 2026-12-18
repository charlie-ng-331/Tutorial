# Vibe Coding 入門課程

> 90 分鐘｜零 Coding 經驗｜廣東話｜Introduction + Live Demo（冇即場練習）
> 
> 工具：VS Code、GitHub、Hermes Desktop / GitHub Copilot

以下按 PowerPoint 15 張 Slides 整理，包含投影片內容同原本 Speaker Notes。英文 Technical Terms 保留。

## Slide 1｜Vibe Coding 入門

### 投影片內容

- 零 CODING 經驗都學得識
- 用日常語言，叫 AI 幫你建立網站
- VS Code · GitHub · Hermes Desktop / GitHub Copilot
- 99999999999999999999999999999999990 分鐘 · 概念介紹 + 現場示範

### Speaker Notes（廣東話）

【開場｜約 1 分鐘】  
大家好，多謝大家抽時間參加今日嘅 Vibe Coding 入門課程。  
今日唔需要任何 Coding 經驗。我會示範點樣用日常語言，叫 AI 幫我哋建立一個網站，再免費 Publish 上網。  
今日主要係介紹同 Live Demo，大家唔使即場跟住做，輕鬆睇就得。課後會有一個簡單 Homework 俾大家自己試。  

*圖片來源註記：Visual in this file was generated with Microsoft Copilot.*

---

## Slide 2｜今日目標

### 投影片內容

- 利用 AI，將一個諗法變成真正可以用嘅網站
- AI Chatbot
- AI-Assisted Coding
- 回答問題、提供 Code
- 你要自己 Copy & Paste
- 你自己負責整合同測試
- 直接喺你個 Project 入面工作
- 幫你建立、修改同測試 Files
- 你負責提出需求同檢查結果
- Chatbot 俾你答案；AI-Assisted Coding 幫你直接做出嚟。

### Speaker Notes（廣東話）

【Welcome & Objectives｜5 分鐘】  
今日目標好簡單：了解點樣利用 AI，將一個 Idea 變成一個真正可以用嘅 Website。  
好多人已經用過 ChatGPT 或 Copilot 呢類 AI Chatbot。Chatbot 會答你問題、甚至俾段 Code 你，但你要自己 Copy & Paste、自己諗點放、自己測試。  
AI-Assisted Coding 唔同。AI 會直接喺你個 Project Folder 入面工作：開 File、寫 Code、改 Code，甚至幫你測試。你嘅角色變成提出需求同檢查結果。  
一句講晒：Chatbot 俾你答案；AI-Assisted Coding 幫你直接做出嚟。  
今日流程：先講 Vibe Coding 係咩，再介紹工具、Git 基本概念、點樣同 AI Agent 合作，最後用 25 分鐘做完整 Live Demo。  

---

## Slide 3｜Vibe Coding 係咩？

### 投影片內容

- 用日常語言描述你想要嘅嘢，AI 幫你寫 Code、執行同修正。
- 傳統 Coding
- Vibe Coding
- 自己學程式語言
- 自己逐行寫 Code
- 自己搵錯同改錯
- 用日常語言提出需求
- AI 寫 Code、改 Code
- 你負責提需求同檢查結果

### Speaker Notes（廣東話）

【What Is Vibe Coding？｜第 1 部分，約 5 分鐘】  
Vibe Coding 嘅意思係：你用日常語言講出你想要乜，例如「幫我整個介紹我自己嘅網站」，AI 就幫你寫 Code、執行，出錯時亦會幫你修正。  
傳統 Coding 要先學 Programming Language，逐行寫，自己 Debug。  
Vibe Coding 就唔同，你唔使由零學起。你嘅角色好似 Product Owner：講清楚需求，再檢查 AI 做得啱唔啱。  
重點：唔識 Programming 都可以開始，但「講清楚需求」同「檢查結果」係新嘅必備技能。  

---

## Slide 4｜可以用嚟做啲咩？要注意啲咩？

### 投影片內容

- 要注意嘅地方
- 個人網站
- 自動化小工具
- AI 都會犯錯
- AI 寫嘅 Code 唔一定可以直接用
- 要自己測試同驗證結果
- 正式系統、敏感資料要特別小心
- 數據報表
- 簡單網頁應用程式
- 由細嘅 Project 開始，邊做邊驗證。

### Speaker Notes（廣東話）

【What Is Vibe Coding？｜第 2 部分，約 5 分鐘】  
Vibe Coding 適合做咩？例如個人網站、自動化小工具、簡單 Dashboard、或者內部用嘅 Web Application。  
不過要有正確期望：AI 都會犯錯。佢寫嘅 Code 未必一次就啱，有時仲會改多咗你唔想改嘅地方。所以一定要自己試、自己睇結果。  
涉及正式系統（Production）、密碼或者敏感資料嘅情況，就要特別小心。  
建議大家由細嘅 Project 開始，例如今日 Demo 嘅一頁網站。  

---

## Slide 5｜工具介紹：點解要用呢幾樣工具？

### 投影片內容

- AI Agent
- VS Code
- Git & GitHub
- 負責幫你整
- 你嘅工作枱
- 儲存版本 + 分享
- Hermes Desktop：獨立 AI 應用程式
- GitHub Copilot：VS Code 入面嘅 AI
- 用日常語言叫佢寫 Code
- 查看同管理 Project 檔案
- 睇 AI 改咗啲咩
- 預覽同測試結果
- Git：記錄每次修改，可以返轉頭
- GitHub：將 Project 放上網
- GitHub Pages：免費發佈網站

### Speaker Notes（廣東話）

【The Toolkit｜第 1 部分，約 6 分鐘】  
今日用三類工具，每樣有自己嘅角色。  
第一，AI Agent，負責 Build。可以揀 Hermes Desktop，一個獨立嘅 AI Application；或者 GitHub Copilot，直接喺 VS Code 入面用。兩樣都係用日常語言叫 AI 寫 Code，今日學嘅方法兩樣都適用。  
第二，VS Code，係你嘅 Workspace，好似你同 AI 一齊工作嘅枱。你可以喺度睇到 AI 整咗咩 File、改咗咩，亦可以 Preview 結果。  
第三，Git 同 GitHub。Git 好似打機嘅 Save Point，每一步都儲存一個版本，AI 改壞咗都可以返轉頭。GitHub 就係將 Project 放上網嘅地方，仲可以用 GitHub Pages 免費 Publish 網站。  
一句總結：AI 負責 Build，VS Code 負責睇同管理，Git 負責保護你嘅作品。  

---

## Slide 6｜整體流程

### 投影片內容

- 由一個諗法，到一個可以分享嘅網站
- 諗法
- AI Agent
- VS Code
- Git
- GitHub
- 網站
- 你想做咩
- 寫 Code
- 睇同測試
- 儲存版本
- 放上網
- 分享網址
- AI 負責整 · VS Code 負責睇同管理 · Git 負責保護作品

### Speaker Notes（廣東話）

【The Toolkit｜第 2 部分，約 4 分鐘】  
將成個流程串埋一齊：  
1. 你有一個 Idea。  
2. 用日常語言話俾 AI Agent 知，AI 幫你寫 Code。  
3. 喺 VS Code 睇吓 AI 整咗啲咩，用 Browser Preview 測試。  
4. 滿意就用 Git 儲存一個版本。  
5. 再上傳去 GitHub。  
6. 開 GitHub Pages，你就有一條網址可以分享俾朋友。  
等陣 Live Demo 會完整行一次呢個流程。  

---

## Slide 7｜Git & GitHub 基本概念

### 投影片內容

- 點解 Vibe Coding 都要做版本管理？因為 AI 會改錯嘢。
- Repository
- 存放 Project 嘅地方
- 返回舊版本
- Commit
- 儲存一個版本（好似打機 Save）
- AI 改壞咗？返去上一個運作正常嘅版本就得。
- Push
- 將修改上傳去 GitHub
- GitHub Pages
- Pull
- 下載 GitHub 上最新修改
- 將網站免費發佈上網，其他人用網址就睇到。
- Branch
- 開一條分支試新功能

### Speaker Notes（廣東話）

【Git & GitHub Essentials｜10 分鐘】  
點解唔識 Coding 都要識 Git？因為 AI 會出錯，有時會改多咗嘢，甚至整壞成個網站。Git 就係你嘅保險。  
五個基本概念：  
- Repository：放 Project 嘅地方，可以理解為一個有歷史紀錄嘅 Folder。  
- Commit：儲存一個版本，好似打機嘅 Save Point。  
- Push：將你部電腦嘅版本上傳去 GitHub。  
- Pull：將 GitHub 上最新嘅版本下載返嚟。  
- Branch：開一條分支試新功能，唔會影響主版本。今日唔會用，知道有呢樣嘢就得。  
Rollback：如果 AI 改壞咗，可以返去上一個 Commit。所以記住：每次見到結果 OK，就 Commit 一次。  
GitHub Pages：GitHub 提供嘅免費網站寄存服務，Push 上去之後開個設定，就有一條公開網址。  
提醒：大家唔使記 Command，今日 Demo 會用 VS Code 嘅按鈕完成。  

---

## Slide 8｜點樣同 AI Agent 合作

### 投影片內容

- Hermes Desktop / GitHub Copilot
- 邊做邊改
- 計劃
- 執行
- 檢查
- 理解需求，諗好步驟
- 建立同修改檔案
- 測試同檢查結果
- 第一次唔使完美
- 透過對話不斷改善
- 學識描述問題：睇到咩、想要咩
- 唔啱？再講一次，再做一次

### Speaker Notes（廣東話）

【Working with AI Agents｜A. 基本概念，約 6 分鐘】  
AI Agent 同 Chatbot 最大分別係佢會「做嘢」。佢通常會跟三步：  
- Plan：先理解你嘅需求，諗好要整咩 File、點樣做。  
- Act：真正去建立或者修改 Files。  
- Check：執行、測試，睇吓結果啱唔啱。  
如果唔啱，就再循環一次。  
所以 Vibe Coding 係一個來回嘅過程（Iterative Development）。第一次唔需要完美，你可以話：「個標題大啲」「顏色改淡啲」「手機睇唔到個 Menu」。  
描述問題嘅竅門：講清楚你睇到咩，同埋你想要咩。  

---

## Slide 9｜CRIT Prompt 方法

### 投影片內容

- 四個步驟，幫你更有效咁同 AI 溝通
- C
- R
- I
- T
- Context
- Role
- Interview
- Task
- 背景
- 角色
- 訪問
- 任務
- 講你嘅背景、目標同現有情況
- 指定 AI 扮演咩角色，例如 Web Developer
- 叫 AI 先問你問題，了解清楚需求
- AI 了解需求之後，先開始執行
- 先提供背景 → 指定角色 → 讓 AI 問問題 → 最後執行任務

### Speaker Notes（廣東話）

【Working with AI Agents｜B. CRIT Prompt Approach，約 7 分鐘】  
點樣先叫寫好一個 Prompt？介紹一個簡單 Framework：CRIT。  
- C，Context：講你嘅背景同目標。例如「我係完全冇 Coding 經驗嘅初學者，想整一個個人網站」。  
- R，Role：叫 AI 扮演一個角色，例如「有經驗嘅 Web Developer」，佢就會用專業角度幫你。  
- I，Interview：呢步最重要，特別適合初學者。叫 AI 開始之前先問你問題，每次問一條。因為你未必知道整網站要考慮啲咩，等 AI 幫你諗。  
- T，Task：了解清楚之後，先叫 AI 執行任務。  
重點：唔需要一開始就寫一個完美嘅 Prompt。Interview 會幫你補返漏咗嘅細節。  

---

## Slide 10｜CRIT Prompt 例子

### 投影片內容

- 我係一個完全冇 Coding 經驗嘅初學者。
- Context
- 請你扮演一位有經驗嘅 Web Developer。
- Role
- 開始之前，請先問我問題，了解我想要嘅網站功能同設計，每次問一條問題。
- Interview
- Task
- 了解清楚之後，幫我建立一個簡單、適合手機瀏覽嘅 HTML 網站。
- 唔需要一開始就寫完美 Prompt：Interview 會幫你補返漏咗嘅細節。

### Speaker Notes（廣東話）

【CRIT Example，約 3 分鐘】  
將 CRIT 四部分砌埋一齊，就係呢個 Prompt。逐句讀出嚟：  
「我係一個完全冇 Coding 經驗嘅初學者」係 Context；「請你扮演 Web Developer」係 Role；「先問我問題，每次一條」係 Interview；「建立一個適合手機瀏覽嘅 HTML Website」係 Task。  
AI 收到之後唔會即刻寫 Code，而係會問你：網站係關於咩？想要咩 Section？鍾意咩顏色？等陣 Live Demo 我會用差唔多一樣嘅 Prompt。  

---

## Slide 11｜AI Model 同收費（Hermes Desktop）

### 投影片內容

- 唔同 Model，能力同價錢都唔同
- AI Model
- 費用 = Token 用量 × Model 單價
- 唔同 Model 有唔同能力同價錢
- Input 10,000 tokens × $1 / 1M = $0.010
- Output 5,000 tokens × $3 / 1M = $0.015
- Token
- AI 計算文字嘅單位，大約係一小段字
- $0.025
- Input 同 Output
- 示例價格，只作說明。實際價格請參考 Nous Portal：AI Models and Pricing
- Input：你同 Project 交俾 AI 嘅內容
- Output：AI 寫返出嚟嘅內容
- 長對話、大 Project、複雜 Task → 用多啲 Token → 貴啲

### Speaker Notes（廣東話）

【Working with AI Agents｜C. AI Model & Pricing，約 6 分鐘】  
用 Hermes Desktop 時，你可以揀唔同嘅 AI Model。有啲 Model 比較聰明但比較貴，有啲平啲但能力弱啲。  
AI 用 Token 計錢。Token 可以理解為 AI 計算文字嘅單位，大約係一小段字。  
有兩種 Token：Input 係你同 Project 內容交俾 AI 嘅部分；Output 係 AI 寫返出嚟嘅部分。通常 Output 比 Input 貴。  
計法好簡單：Token 用量 × Model 價錢。  
例子（示例價格，唔係實際價錢）：Input 一萬個 Token、每一百萬 Token 1 美元，即係 0.01 美元；Output 五千個 Token、每一百萬 Token 3 美元，即係 0.015 美元；總共 0.025 美元。  
留意：對話越長、Project 越大、Task 越複雜，AI 每次都要讀多啲內容，Token 用量會上升。  
揀 Model 嘅原則：簡單 Task 用平啲嘅 Model，複雜 Task 先用強啲嘅 Model。  
實際價格請參考 Nous Portal 嘅「AI Models and Pricing」頁面，課堂上可以即場開俾大家睇。  

---

## Slide 12｜檢查同測試

### 投影片內容

- AI 寫完唔代表一定正確
- 點樣檢查結果？
- AI 出錯時點樣引導？
- 用瀏覽器開嚟試吓
- 用手機尺寸睇吓
- 每個掣、每條連結都撳吓
- 喺 VS Code 睇吓改咗邊啲檔案
- 講清楚你睇到咩問題
- 講清楚你期望係點
- 一次改一樣嘢
- 改壞咗？用 Git 返回舊版本

### Speaker Notes（廣東話）

【Working with AI Agents｜D. Review & Testing，約 6 分鐘】  
AI 話「完成咗」唔代表一定啱。大家要做 Reviewer。  
點樣檢查：用 Browser 開嚟試；將視窗收窄，睇吓手機版係咪正常；每個 Button 同 Link 都撳吓；喺 VS Code 睇吓 AI 改咗邊啲 Files，有冇改咗你唔想改嘅地方。  
AI 出錯時：講清楚你睇到咩、你期望係點。例如唔好淨係講「唔靚」，而係講「個標題太細，想大啲同埋置中」。一次改一樣嘢，比較容易追蹤。  
如果越改越亂，就用 Git 返去上一個正常版本，重新開始。  

---

## Slide 13｜現場示範：由諗法到網站

### 投影片內容

- 用 CRIT 方法寫 Prompt
- 追問 AI 改善設計
- AI Agent 建立網頁
- Git Commit 儲存版本
- 喺 VS Code 查看 Project
- 上傳 Project 去 GitHub
- 用瀏覽器預覽網站
- GitHub Pages 免費發佈

### Speaker Notes（廣東話）

【Live Demo｜25 分鐘】  
詳細步驟、Prompt 同後備方案請參考另一份 Live Demo Note。  
開場講：「而家我會由零開始，示範由一個 Idea 去到一個公開網站。大家唔使跟住做，睇整個流程就得。」  
八個步驟：  
1. 用 CRIT 寫 Prompt  
2. AI Agent 建立 HTML / CSS  
3. 喺 VS Code 睇 Project  
4. 用 Browser Preview  
5. 用 Follow-up Prompt 改 Design  
6. Git Commit 儲存版本  
7. Push 去 GitHub  
8. 開 GitHub Pages，分享網址  
重點講：由 Idea 到 Website，主要都係同 AI 溝通完成。  

*圖片來源註記：Visual in this file was generated with Microsoft Copilot.*

---

## Slide 14｜好習慣同安全守則

### 投影片內容

- 由細做起
- 講清楚需求
- 檢查同測試
- 由簡單 Project 開始
- 用 CRIT 描述你想要乜
- 唔好完全相信 AI
- 定期儲存
- 注意安全
- 留意費用
- 每次 OK 就 Commit
- 唔好分享密碼、API Key、敏感資料
- 留意 Model 用量同收費

### Speaker Notes（廣東話）

【Best Practices & Guardrails｜5 分鐘】  
六個重點：  
1. Start Small：由簡單 Project 開始，例如一頁網站。  
2. Clear Instructions：清楚描述需求，用 CRIT。  
3. Review & Test：唔好完全相信 AI，自己試。  
4. Save Versions：每次見到結果 OK 就 Commit。  
5. Security：最重要。唔好將密碼、API Key、公司或個人敏感資料俾 AI，亦唔好放上 Public GitHub。GitHub Pages 係公開嘅，任何人都睇到。  
6. Cost Awareness：留意 Model Usage，簡單 Task 用平啲嘅 Model。  

---

## Slide 15｜課後功課

### 投影片內容

- 整你第一個網站
- 自己揀一個主題
- 用 Hermes Desktop 或 GitHub Copilot 整一個簡單網站
- 上傳去 GitHub
- 用 GitHub Pages 免費發佈
- 分享你個網站網址
- 唔需要識 HTML，最重要係試吓同 AI 溝通！

### Speaker Notes（廣東話）

【Homework｜收尾】  
今日嘅 Homework 好簡單：自己揀一個主題，例如個人介紹、興趣、旅遊，用 Hermes Desktop 或 GitHub Copilot 整一個簡單 HTML 網站，Upload 去 GitHub，再用 GitHub Pages 免費 Publish，最後分享條網址出嚟。  
唔需要識 HTML，最重要係試吓用 CRIT 同 AI 溝通，將自己嘅 Idea 變成真正可以用嘅作品。  
提醒：網站係公開嘅，唔好放個人敏感資料或者公司資料。  
多謝大家！遇到問題隨時搵我。  

*圖片來源註記：Visual in this file was generated with Microsoft Copilot.*

---

## 課程時間分配

| 部分 | 時間 |
|---|---:|
| Vibe Coding 入門 | 15 分鐘 |
| 工具介紹 | 10 分鐘 |
| Git & GitHub 基本概念 | 10 分鐘 |
| Working with AI Agents（包括 CRIT、Model Pricing） | 25 分鐘 |
| Live Demo | 25 分鐘 |
| 好習慣同安全守則 | 5 分鐘 |
| **合計** | **90 分鐘** |

## 相關連結

- VS Code：https://code.visualstudio.com/download
- Git for Windows：https://git-scm.com/downloads/win
- GitHub：https://github.com/
- Hermes Desktop：https://hermesagent.com/
- AI Model Pricing：Nous Portal「AI Models and Pricing」（實際價格請以官方頁面為準）
