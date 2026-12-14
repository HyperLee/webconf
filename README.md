# WebConf Taiwan 2026｜AI Agent 議程筆記與跨場心得

這裡收錄 WebConf Taiwan 2026（12 月 11、12 日）的 **11 場議程互動筆記、1 篇跨場心得與 3 份講者投影片**。筆記與心得以繁體中文撰寫，搭配圖解、互動示範與實務檢查清單。

## 建議從這篇開始閱讀

[從傳統網站走向 Agentic AI｜當人類與 AI 都成為網站的使用者](./webconf-2026-agentic-ai-insights.html) 從一句「幫我把王小明上週的訂單退掉」出發，串起四場演講的觀點。蔡承軒談人與 AI 如何辨識網頁操作，Summer Tang 談如何呈現任務進度，PJCHENder 示範工具呼叫與人工確認，Ian 陳葵懋則從產品架構說明不同入口如何共用授權規則。

- **想動手試**　先看 [Browser Agent 如何操作沒有 MCP Server 的網站](./webconf-2026-agentic-ai-insights.html#browser-agent)，再到[收藏議程示範](./webconf-2026-agentic-ai-insights.html#accessibility)按一次收藏，對照畫面文字、`aria-pressed` 與模擬無障礙樹。若再次收到「請確保已收藏」，還要再按一次嗎？
- **準備導入既有網站**　從 [ASP.NET Core 訂單網站的分階段導入路線](./webconf-2026-agentic-ai-insights.html#s9)挑一項任務，再用[文末十個設計審查情境](./webconf-2026-agentic-ai-insights.html#s10)檢查斷線、重複操作與權限撤銷等情況。

想進一步了解多位 Agent 如何分工與互相驗證，可接著讀[古古的 Subagent 筆記](./webconf-2026-gugu-subagent.html)。

## 從你想解決的問題開始

| 想解決的問題 | 講者與筆記 | 投影片或共筆 |
| --- | --- | --- |
| 如何讓鍵盤使用者、螢幕閱讀器與 AI 辨識收藏按鈕？ | 蔡承軒 · [Web a11y: For Humans, and Now AI](./webconf-2026-web-a11y.html) | [場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2FuLNFpgV5Qoabek_Kiq0dwg) |
| 如何讓 Agent 重複執行收藏，仍保留原本的星星？ | Kuro Hsu · [透過 WebMCP 打造 Agent-Ready 的現代網站](./webconf-2026-kuro-webmcp.html) | [線上投影片 · 60 頁](https://webconf-2026-webmcp.vercel.app/) |
| 工作怎麼拆，才能讓另一位 Agent 獨立找出盲點？ | 古古 · [一個 AI 不夠，那就再來幾個：Subagent 的分工與協作](./webconf-2026-gugu-subagent.html) | [場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2FW1xDaGM6SiOI2cbUkdJTlQ) |
| 搜尋有命中，為什麼 AI 還是答錯？ | ihower 張文鈿 · [AI 時代的檢索工程：從搜尋、重排到決策](./webconf-2026-ihower-retrieval.html) | [線上投影片 · 109 頁](https://ihower.tw/presentation/retrieval.html#1) |
| 三位顧問只有兩位完成，畫面該顯示哪些結果？ | Summer Tang · [從畫資料到畫過程：Agentic AI 如何改寫前端](./webconf-2026-agentic-ai-frontend.html) | [PDF · 20 頁](./how-agentic-ai-rewrites-frontend.pdf) |
| Agent 提出退款後，怎麼讓使用者確認或拒絕？ | PJCHENder 陳柏融 · [AI 都會寫程式了，前端還剩下什麼？從串接 Agent 看前端的新戰場](./webconf-2026-pjchender-agent.html) | [場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2FskWnpXILT3201qLNHUaezg) |
| 產品 UI、內建 Agent 和外部 Agent 如何遵守同一套權限規則？ | Ian 陳葵懋 · [當 Agent 成為另一個 User：AI 時代的產品架構重構](./webconf-2026-ian-agent-as-user.html) | [PDF · 42 頁](./當%20Agent%20成為另一個%20User：AI%20時代的產品架構重構.pdf) |
| 程式寫得更快，交付量卻沒增加，瓶頸在哪裡？ | 陳正瑋（艦長） · [Code 不用你寫了，然後呢？Agent 很新，問題很老](./webconf-2026-chen-agentic-devops.html) | [PDF · 78 頁](./Code_不用你寫了_然後呢_Agent_很新_問題很老_公開版.pdf) |
| AI 審查通過後，人還要把關什麼？ | Jalex Chang · [以人為本的 AI 轉型](./webconf-2026-jalex-ai-transformation.html) | [線上投影片 · 26 頁](https://slides.com/jalex-chang/human-reinforced-ai-transformation) |
| 企業如何管理 AI 專案的身分與交付品質？ | Bo Yi Wu · [兩年長出近 500 個 AI 專案，我們如何守住身分、品質與資安](./webconf-2026-appleboy-ai-governance.html) | [線上投影片 · 41 頁](https://appleboy.github.io/slides/2026/1211-webconf-talk/slides-zh.html#1) |
| AI 算出的營收成長，包含員工購買嗎？ | 廖力寬 · [當 AI 成為資料使用者：產品團隊如何學得比別人快](./webconf-2026-liao-data-governance.html) | [線上投影片 · 85 頁](https://drive.google.com/file/d/1jphrjhja3r_O9UM_Cc7ga8KSoGNoGIju/view) |

## 依技術主題閱讀

| 主題 | 章節直達 |
| --- | --- |
| 網頁無障礙（Web Accessibility） | [無障礙樹](./webconf-2026-web-a11y.html#s4) · [鍵盤操作](./webconf-2026-web-a11y.html#s5) · [ARIA 使用原則](./webconf-2026-web-a11y.html#s6) |
| Browser Agent | [透過瀏覽器操作網站](./webconf-2026-agentic-ai-insights.html#browser-agent) · [判斷收藏狀態](./webconf-2026-agentic-ai-insights.html#accessibility) |
| WebMCP | [三種接入方式](./webconf-2026-kuro-webmcp.html#s3) · [收藏與冪等性](./webconf-2026-kuro-webmcp.html#s7) · [工具生命週期](./webconf-2026-kuro-webmcp.html#s8) |
| Subagent | [任務拆分](./webconf-2026-gugu-subagent.html#s10) · [獨立審查](./webconf-2026-gugu-subagent.html#s8) · [交叉驗證提示詞](./webconf-2026-gugu-subagent.html#s11) |
| 檢索工程（RAG） | [混合搜尋](./webconf-2026-ihower-retrieval.html#s4) · [檢索品質評估](./webconf-2026-ihower-retrieval.html#s5) · [決策模型](./webconf-2026-ihower-retrieval.html#s9) |
| SSE | [串流事件設計](./webconf-2026-agentic-ai-insights.html#s3) · [區分完成、斷線與主動停止](./webconf-2026-agentic-ai-frontend.html#s6) |
| MCP | [從任務設計工具](./webconf-2026-ian-agent-as-user.html#s6) · [MCP 與 SSE 的分工](./webconf-2026-agentic-ai-insights.html#s5) |
| 工具呼叫（Tool Calling） | [三種工具執行方式](./webconf-2026-pjchender-agent.html#s11) · [退款前的人工確認](./webconf-2026-pjchender-agent.html#s10) |
| 脈絡與記憶（Context、Memory） | [跨對話記憶](./webconf-2026-agentic-ai-frontend.html#s9) · [文件權限變更後的處理](./webconf-2026-ian-agent-as-user.html#s8) |
| Agentic DevOps | [自動化等級](./webconf-2026-chen-agentic-devops.html#s4) · [交付瓶頸模擬器](./webconf-2026-chen-agentic-devops.html#s7) · [軟體工廠案例](./webconf-2026-chen-agentic-devops.html#s11) |
| 資料治理 | [營收口徑模擬器](./webconf-2026-liao-data-governance.html#s5) · [資料管理四大支柱](./webconf-2026-liao-data-governance.html#s6) · [開案與結案檢查清單](./webconf-2026-liao-data-governance.html#s12) |
| AI 轉型 | [部署與發佈](./webconf-2026-jalex-ai-transformation.html#s6) · [Golden Questions 測驗](./webconf-2026-jalex-ai-transformation.html#s11) · [精簡規則與選模型](./webconf-2026-jalex-ai-transformation.html#s12) |
| AI 治理 | [CI 品質門檻](./webconf-2026-appleboy-ai-governance.html#s5) · [MCP Gateway](./webconf-2026-appleboy-ai-governance.html#s8) · [八週導入路線](./webconf-2026-appleboy-ai-governance.html#s11) |
| ASP.NET Core | [既有訂單網站如何從唯讀查詢開始](./webconf-2026-agentic-ai-insights.html#s9) |

## 如何閱讀

在 GitHub 點開 HTML 會看到原始碼。要操作互動範例，請下載並解壓縮整個專案，或用 Git 取得檔案，再用瀏覽器直接開啟任一篇 `.html`。

```sh
git clone https://github.com/HyperLee/webconf.git
cd webconf
```

每篇都把樣式、圖解和 JavaScript 放在同一份 HTML，無需安裝套件、啟動伺服器或設定 API 金鑰。正文與互動範例可離線使用，外部共筆、照片與講者網站則需要網路。

- **查閱投影片**　請保留三份 PDF 的原檔名，並與 HTML 放在同一層。Summer、Ian 和艦長篇的章節頁碼會連到對應投影片。Bo Yi Wu、ihower、Kuro Hsu 與 Jalex Chang 篇的頁碼連到線上簡報。若閱讀器未自動跳頁，可依連結標示手動翻頁。
- **快速複習**　十一篇議程筆記都從「三分鐘掌握重點」開始。筆記與跨場心得都可用章節目錄跳讀、切換深色模式，或用「列印」開啟瀏覽器的列印預覽。
- **自我檢查**　各篇文末都有可勾選、計數與重設的清單。頁面沒有永久儲存勾選進度的功能。

## 八個值得動手試的案例

### 用鍵盤收藏議程

在蔡承軒篇的[無障礙樹模擬器](./webconf-2026-web-a11y.html#s4)切換 HTML 和語意資訊，再到[按鈕比較](./webconf-2026-web-a11y.html#s5)按 Tab，觀察焦點略過哪一項。用 Enter 或空白鍵切換收藏，檢查按鈕名稱和狀態各有什麼變化。

### 重複收藏同一場議程

在 Kuro Hsu 的[議程小幫手](./webconf-2026-kuro-webmcp.html#s4)連按兩次「切換收藏」，再連按兩次「設為已收藏」，比較四次回傳的 `favorited`。接著確認提問草稿，返回修改，觀察送出按鈕何時消失。

### 讓 Subagent 找出反例

在古古的[程式碼審查示範](./webconf-2026-gugu-subagent.html#s8)依序切換「撰寫、審查、修正、驗證」，看看審查者提出的反例如何變成測試。接著到[提示詞範本](./webconf-2026-gugu-subagent.html#s11)，複製三方辯論、獨立 Code Review、平行調查或交叉驗證的指令，換成自己的任務。最後用[六項檢查清單](./webconf-2026-gugu-subagent.html#s12)確認分工是否清楚。

### 找到答案需要的證據

在 ihower 篇的[混合搜尋](./webconf-2026-ihower-retrieval.html#s4)比較型錄與手冊的名次，再到[檢索指標計算器](./webconf-2026-ihower-retrieval.html#s5)把 Top-K 從 3 調到 5，觀察召回率和精確率如何變化。最後展開[手冊原文](./webconf-2026-ihower-retrieval.html#s6)，看看哪兩個條件會改變回答。

### 看懂部分失敗與中途停止

在 Summer 的[職涯顧問示範](./webconf-2026-agentic-ai-frontend.html#s7)切換「部分失敗」與「中途停止」。前者保留兩份分析並標示缺少的建議，後者保留使用者停止前已完成的工作。再回看 [SSE 串流事件](./webconf-2026-agentic-ai-frontend.html#s6)，思考前端需要收到哪些訊息，才能區分正常結束、斷線和主動停止。

### 分清楚「已核准」和「已退款」

先播放 PJCHENder 的[串流比較](./webconf-2026-pjchender-agent.html#s5)，觀察第一個字出現的時間與整段回答完成的時間。再到[退款確認卡](./webconf-2026-pjchender-agent.html#s10)按「同意退款」，留意等待工具回報的階段。按「重新示範」後改選「拒絕退款」，比較兩條流程的結果。

### 追查一封會議邀請的權限

在 Ian 的[會議安排示範](./webconf-2026-ian-agent-as-user.html#s2)切換三種入口，追蹤同一句「幫我找時間」如何被處理。對照[身分與授權](./webconf-2026-ian-agent-as-user.html#s5)和[決策證據鏈](./webconf-2026-ian-agent-as-user.html#s11)，檢查能否說清楚 Agent 代表誰、能否寄出邀請，以及事後如何還原推薦時段的依據。

### 找到卡住的交付階段

在艦長篇的[交付瓶頸模擬器](./webconf-2026-chen-agentic-devops.html#s7)按「開發翻倍」，觀察待審件數，再按「再提高審查量」，找出下一個排隊的地方。對照[月底查詢案例](./webconf-2026-chen-agentic-devops.html#s10)，看看如何把需求變成可重跑的測試。

## 來源與示範範圍

各篇頁尾列出整理依據與延伸閱讀。ihower、廖力寬、Kuro Hsu 與 Jalex Chang 四篇依官方議程、線上投影片與 HackMD 共筆整理。Bo Yi Wu 篇依講者文章、線上投影片與 HackMD 共筆整理。Summer 篇可對照講者逐字稿與投影片，艦長篇依公開版投影片和 HackMD 共筆整理，Ian 篇可對照講者分享的簡報。蔡承軒、古古與 PJCHENder 三篇以官方議程和 HackMD 共筆為主，PJCHENder 篇另附現場投影片照片連結。

跨場心得以四篇議程筆記為基礎，整體架構圖、收藏互動、事件範例與 ASP.NET Core 導入路線均為編者延伸整理。

圖解、互動情境與延伸練習包含編者整理的教學內容。頁面使用預設資料在瀏覽器中模擬流程，不會呼叫 AI 服務、執行退款或寄出會議邀請。
