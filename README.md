# WebConf Taiwan 2026｜AI Agent 議程筆記

這裡收錄 2026 年 12 月 11、12 日的五場繁體中文互動筆記。從讓人與 AI 讀懂網頁，到拆分任務、呈現執行進度、確認操作與追查決策，每篇都用一個案例說明設計取捨。

## 從你想解決的問題開始

| 想解決的問題 | 講者與筆記 | 投影片或共筆 |
| --- | --- | --- |
| 如何讓鍵盤使用者、螢幕閱讀器與 AI 辨識收藏按鈕？ | 蔡承軒 · [Web a11y: For Humans, and Now AI](./webconf-2026-web-a11y.html) | [場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2FuLNFpgV5Qoabek_Kiq0dwg) |
| 工作怎麼拆，才能讓另一位 Agent 獨立找出盲點？ | 古古 · [一個 AI 不夠，那就再來幾個：Subagent 的分工與協作](./webconf-2026-gugu-subagent.html) | [場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2FW1xDaGM6SiOI2cbUkdJTlQ) |
| 三位顧問只有兩位完成，畫面該顯示哪些結果？ | Summer Tang · [從畫資料到畫過程：Agentic AI 如何改寫前端](./webconf-2026-agentic-ai-frontend.html) | [PDF · 20 頁](./how-agentic-ai-rewrites-frontend.pdf) |
| Agent 提出退款後，怎麼讓使用者確認或拒絕？ | PJCHENder 陳柏融 · [AI 都會寫程式了，前端還剩下什麼？從串接 Agent 看前端的新戰場](./webconf-2026-pjchender-agent.html) | [場次共筆](https://hackmd.io/@webconf/S1trYGikXx/%2FskWnpXILT3201qLNHUaezg) |
| 產品 UI、內建 Agent 和外部 Agent 如何遵守同一套權限規則？ | Ian 陳葵懋 · [當 Agent 成為另一個 User：AI 時代的產品架構重構](./webconf-2026-ian-agent-as-user.html) | [PDF · 42 頁](./當%20Agent%20成為另一個%20User：AI%20時代的產品架構重構.pdf) |

## 如何閱讀

在 GitHub 點開 HTML 會看到原始碼。要操作互動範例，請下載並解壓縮整個專案，或用 Git 取得檔案，再用瀏覽器直接開啟任一篇 `.html`。

```sh
git clone https://github.com/HyperLee/webconf.git
cd webconf
```

每篇都把樣式、圖解和 JavaScript 放在同一份 HTML，無需安裝套件、啟動伺服器或設定 API 金鑰。正文與互動範例可離線使用，外部共筆、照片與講者網站則需要網路。

- **查閱投影片**　請保留兩份 PDF 的原檔名，並與 HTML 放在同一層。Summer 和 Ian 篇的章節頁碼會連到對應投影片。若閱讀器未自動跳頁，可依連結標示手動翻頁。
- **快速複習**　每篇都從「三分鐘掌握重點」開始。可用章節目錄跳讀、切換深色模式，或用「列印」開啟瀏覽器的列印預覽。
- **自我檢查**　各篇文末都有可勾選、計數與重設的清單。頁面沒有永久儲存勾選進度的功能。

## 五個值得動手試的案例

### 用鍵盤收藏議程

在蔡承軒篇的[無障礙樹模擬器](./webconf-2026-web-a11y.html#s4)切換 HTML 和語意資訊，再到[按鈕比較](./webconf-2026-web-a11y.html#s5)按 Tab，觀察焦點略過哪一項。用 Enter 或空白鍵切換收藏，檢查按鈕名稱和狀態各有什麼變化。

### 讓 Subagent 找出反例

在古古的[程式碼審查示範](./webconf-2026-gugu-subagent.html#s8)依序切換「撰寫、審查、修正、驗證」，看看審查者提出的反例如何變成測試。接著到[提示詞範本](./webconf-2026-gugu-subagent.html#s11)，複製三方辯論、獨立 Code Review、平行調查或交叉驗證的指令，換成自己的任務。

> 古古篇的目錄列出 13 項，正文有 12 節，部分目錄標題與正文錯位。以上連結直接指向正文。找不到檢查清單時，可直接前往[最後一節](./webconf-2026-gugu-subagent.html#s12)。

### 看懂部分失敗與中途停止

在 Summer 的[職涯顧問示範](./webconf-2026-agentic-ai-frontend.html#s7)切換「部分失敗」與「中途停止」。前者保留兩份分析並標示缺少的建議，後者保留使用者停止前已完成的工作。再回看 [SSE 串流事件](./webconf-2026-agentic-ai-frontend.html#s6)，思考前端需要收到哪些訊息，才能區分正常結束、斷線和主動停止。

### 分清楚「已核准」和「已退款」

先播放 PJCHENder 的[串流比較](./webconf-2026-pjchender-agent.html#s5)，觀察第一個字出現的時間與整段回答完成的時間。再到[退款確認卡](./webconf-2026-pjchender-agent.html#s10)按「同意退款」，留意等待工具回報的階段。按「重新示範」後改選「拒絕退款」，比較兩條流程的結果。

### 追查一封會議邀請的權限

在 Ian 的[會議安排示範](./webconf-2026-ian-agent-as-user.html#s2)切換三種入口，追蹤同一句「幫我找時間」如何被處理。對照[身分與授權](./webconf-2026-ian-agent-as-user.html#s5)和[決策證據鏈](./webconf-2026-ian-agent-as-user.html#s11)，檢查能否說清楚 Agent 代表誰、能否寄出邀請，以及事後如何還原推薦時段的依據。

## 來源與示範範圍

各篇頁尾列出整理依據與延伸閱讀。Summer 篇可對照講者逐字稿與投影片，Ian 篇可對照講者分享的簡報。蔡承軒、古古與 PJCHENder 三篇以官方議程和 HackMD 共筆為主，PJCHENder 篇另附現場投影片照片連結。

圖解、互動情境與延伸練習包含編者整理的教學內容。頁面使用預設資料在瀏覽器中模擬流程，不會呼叫 AI 服務、執行退款或寄出會議邀請。
