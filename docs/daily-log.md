# Daily Log

## Day 0（2026-11-26）

- 今日目標：完成診斷與環境準備
- 完成項目：
  - 診斷 6 題：async 寫過但生疏；pytest 沒用過；Pydantic 會；docker-compose 會；OpenTelemetry 沒聽過；Dify 用 idempotent check（key 用後端資料，金額要正規化後比對）
  - 環境：Python 用 uv；模型走 OpenRouter；預算 50 USD；公司規範已確認；GitHub repo `agent-framework-benchmark` 已建立
  - 預算試算：1,700 次 × 每次約 0.04 USD（輸入 15k × $2/M + 輸出 1k × $10/M）≈ 68 USD，超出預算
  - 決定：換更便宜的模型，三套框架用同一個；開發時只跑 5 筆案例
- 未完成與原因：
  - 具體模型尚未選定（條件：OpenRouter 上支援 tool calling、輸入約 ≤ $1.4/M）→ 模型名稱：google/gemini-4-hydrogen
  - 留到 Day 3 的問題：同一訂單合法分兩次退 50 元，idempotency key 還需要什麼？resquest-key
- 預期 vs 實際（最意外的一件事）：忘了async
- 今天學到最重要的概念：還沒有
- 卡關與解法：
- 明天第一件事：clone Strands Workshop，把模型換成 OpenRouter（參考課程 `02-model-providers`），跑 Module 1 前先預測「問 C-1001 最近的訂單，模型會被呼叫幾次？工具會被呼叫幾次？」
- 實際花費時間：閱讀 5 / 實作 5 / 整理 5 min

## Day 1（2026-11-27）

- 今日目標：Day 1 上午：Strands Workshop 01–04、07，建立 Agent Loop、Hooks、Steering、Session、Evals 的整體印象
- 完成項目：
  - 環境：Workshop clone 到 `~/Projects`；01–04 的 `chat.py` 改用 OpenRouter（`strands-agents[openai]==1.67.0`，`OpenAIModel` + `base_url=https://openrouter.ai/api/v1`，`temperature=0`）
  - Module 01 Agent Loop：「C-1001 最近的訂單」實測 3 cycles、2 次工具、1,427 input / 362 output tokens。模型呼叫次數 = 工具輪數 + 1；每輪都重送 system prompt、tool schema、對話歷史
  - 驗收 Q1 通過：模型不再要求呼叫工具時停止；需用程式碼設上限
  - Module 02 Hooks：查 5 位客戶，模型一次送出 5 個平行工具呼叫，`RateLimiterHook` 擋下第 4、5 次；`cancel_tool` 文字會當成工具結果回給模型，模型回覆部分結果，並把內部限制告訴使用者
  - Module 03 Skills + Steering：30 天退貨規則只寫在 skill（prompt）裡，`RefundWorkflowHandler` 和 `process_refund` 都沒檢查。模型不知道今天日期，誤判 ORD-5521（2025-04-28 交貨）仍在退貨期內並主動提議退 $79.99；客戶回 YES 後模型回覆空白，沒有呼叫 `process_refund`
- 未完成與原因：Module 04 Session Managers、07 Evals、Agent Loop 流程圖、驗收 Q2，時間不足，留到下次
- 預期 vs 實際（最意外的一件事）：
  - Module 02 預測模型會說「整個請求無法完成」，實際是回覆部分結果
  - Module 03 模型因為不知道日期而違反 30 天政策；只看 Mock DB 最終狀態時，這個案例「沒有退款」看起來反而正確
- 今天學到最重要的概念：必須保證的規則要寫在工具層，hook 和 prompt 只是額外防線。
- 卡關與解法：
  - Bedrock → OpenRouter：Strands `OpenAIModel` 的 `client_args` 指定 `base_url` 與 `api_key`（從環境變數讀）
  - `reasoningContent is not supported...` 警告：Chat Completions 格式無法回傳上一輪思考內容，Strands 會丟掉並計數；不影響執行，需在報告實驗設計中註明
- 觀察筆記（benchmark 用）：
  - prompt 是機率，hook／工具層才是保證
  - 確定性政策檢查應寫在工具層，用系統時間判斷，不依賴模型知道日期
  - Task Success 看最終狀態，回覆品質（錯誤事實、沉默）另外用 LLM-as-a-Judge 評
  - `ToneGuardrailHandler` 每次模型回覆後都多一次 LLM 呼叫，成本約翻倍
  - reasoning token 照輸出計費；temperature=0 仍有非確定性（訂單順序、reasoning 有無）
- 明天第一件事：Module 04 Session Managers（用同一個 `session_id` 關掉重開 `chat.py`），先預測「工具執行到一半當掉，session manager 能恢復嗎？」
- 實際花費時間：共約 2 小時（14:50–16:55，依對話時間推估）

## Day 1 續（2026-12-03）

- 今日目標：完成 Day 1 剩餘部分（Workshop 04、07、流程圖、Q2），並進入 Day 1 下午親手寫 hook 與 steering
- 完成項目：
  - Module 04 Session Managers：預測 Restored 4、實際 4（user → assistant 工具呼叫 → user 工具結果 → assistant 回覆）；重開後記得客戶身分。`SnapshotSessionManager` 預設 `save_latest_on="invocation"`，整輪結束才存檔
  - Module 07 Evals（改寫成 `eval_demo.py` 走 OpenRouter）：
    - Output：weak 0.50 vs good 1.00；weak agent 誠實說「沒有工具」而非亂猜；三題 0.5 都是「語氣好但沒解決問題」
    - Trajectory：naive 0.67 vs steered 1.00；naive 只錯退款那題；steered 的 ORD-5521 退款違反 30 天政策卻拿滿分
  - Agent Loop 流程圖（見下）
  - 驗收 Q1、Q2、Q3 通過
  - Day 1 下午實作（程式在 Workshop 資料夾 `samples/02-hooks/`）：
    - `approval_hook.py`：`BeforeToolCallEvent` 上的人工核准 hook，超過 $100 用 `input()` 問 y/n；核准、拒絕都驗證過，拒絕時模型未重試、未洩漏門檻
    - `approval_steering.py`：同一條規則的 `SteeringHandler` 版本，超過門檻回傳 `Guide`，模型改為告知客戶需專人審核
- 未完成與原因：無（Day 1 驗收標準皆達成）
- 預期 vs 實際（最意外的一件事）：
  - Trajectory evaluator 給一筆違反政策的退款滿分：檢查順序不等於檢查業務正確性
  - 平均分數會稀釋最危險的失敗（naive 0.67 看起來還好，但錯的是唯一動到錢的那題）
- 今天學到最重要的概念：Trajectory 檢查流程很重要。（補充：只看 trajectory 不夠，steered agent 違反 30 天政策的退款也拿了滿分，要搭配最終狀態檢查。）
- 卡關與解法：
  - 新終端機要重新 `source .venv/bin/activate` 並 `export OPENROUTER_API_KEY`；`get_model()` 用 `os.environ[...]`，沒設定就立刻報錯
  - Module 07 只有 notebook 且預設 Bedrock：改寫成腳本，`OutputEvaluator` / `TrajectoryEvaluator` 傳入 `model=get_model()`
- 觀察筆記（benchmark 用）：
  - Session persistence 只負責記得對話，不保證不重複寫入；工具執行中當機時該輪不會存檔，重試可能重複退款 → 工具層必須有 idempotency（Q8，Day 5 深入）
  - 主要指標用 pass/fail（Task Success Rate），不用平均分數；部分分數會讓「沒解決問題」看起來太樂觀
  - 三種評估各抓不同的錯：Output（回覆品質）、Trajectory（工具順序）、最終狀態（Mock DB 該不該有這筆退款）
  - 評審模型與受評 agent 同一個模型會有共同盲點；正式 benchmark 用不同模型當評審，或盡量用確定性檢查
  - 同一套評估換模型會抓到不同問題（強模型較少亂掰）
  - fail-open vs fail-closed：`amount` 缺少時預設 0 會被放行（fail-open）；`float(None)` 會讓 hook 丟例外、整輪當掉（安全但粗暴）。Day 3 在工具層用 Pydantic 驗證參數，缺少時回傳明確錯誤
  - 拒絕訊息要寫清楚：發生什麼、接下來做什麼、不要重試、不要洩漏內部規則
  - Hook vs Steering：hook 修改 event（`cancel_tool`），可接人工決策；steering 回傳 `Proceed` / `Guide`，讓模型自我修正；`LLMSteeringHandler` 有非確定性
  - Q3：必須保證的規則寫在工具層（三套框架共用、不怕忘了註冊 hook）；hook／steering 是提早攔截的額外防線；prompt 只是引導
  - 寫 handler 時要加 log，否則無法從輸出證明工具被擋下
- 明天第一件事：Day 2，課程 `13-evals`（clone Building with Strands 課程），寫評估設計文件
- 實際花費時間：共約 1 小時 15 分（16:40–17:55）

### Agent Loop 流程圖

```
User
 │
 ▼
┌──────────── 一次 agent 呼叫（invocation）────────────┐
│                                                      │
│  LLM ──► ToneGuardrailHandler（steer_after_model）   │
│   │                                                  │
│   ├─ 回傳文字、沒有工具呼叫 ──► 迴圈結束 ───────────┼──► Response
│   │                                                  │
│   └─ 要求呼叫工具                                    │
│        │                                             │
│        ▼                                             │
│      RateLimiterHook（BeforeToolCallEvent）          │
│      RefundWorkflowHandler（steer_before_tool）      │
│        │  被擋 → 理由當成工具結果回給 LLM            │
│        ▼                                             │
│      Tool 執行 ──► Tool Result ──► 回到 LLM          │
│                                                      │
└──────────────────────────────────────────────────────┘
 │
 ▼
SnapshotSessionManager 存檔（整輪結束後）
```

## Day 2（2026-12-18，前半）

- 今日目標：Day 2 評估方法；今天 1 小時，先做確定性 evaluator 與評估設計文件
- 完成項目：
  - Clone Building with Strands 課程（`~/Projects/sample-building-with-strands-course`），讀 `13-evals/custom_evaluator.py`
  - 自己寫 `RefundStateEvaluator`（Workshop `samples/07-evals/refund_state_eval.py`）：以 Mock DB 最終狀態判定
  - 評估設計文件 `docs/eval-design.md`：第 1 節 Task Success、第 3 節 TestCase 欄位、第 4 節多輪、第 5 節 pass^k
  - 驗收 Q4、Q5 通過
- 未完成與原因：評估設計文件第 2 節（確定性 vs LLM-as-a-Judge 分工）；13-evals 的 trajectory／chaos／simulator；AWS 客服範例閱讀。時間不足，下次接續
- 預期 vs 實際（最意外的一件事）：預測 steered agent 會 PASS，實際 FAIL：`actual=[ORD-5521 $79.99]`，`expected=[]`。同一個案例 trajectory 給 1.00，最終狀態給 0.00
- 今天學到最重要的概念：（請自己寫）
- 卡關與解法：
  - 照抄範例 `export OPENROUTER_API_KEY=你的key` 把真 key 蓋成中文，HTTP header 只接受 ASCII → `'ascii' codec can't encode`。評估流程判兩題 FAIL 而非誤判 PASS
  - API key 不小心貼進對話：到 OpenRouter 刪除並重建
- 觀察筆記（benchmark 用）：
  - 確定性 evaluator 不呼叫 LLM：快、免費、每次結果一樣
  - 單輪案例會獎勵「不確認就退款」的 agent → 採固定腳本多輪
  - `allowed_tool_paths` 要是路徑清單，同一件事有多種合法做法
  - 重複寫入已被「退款紀錄完全相同」抓到，另外計算 Side Effect Duplication 指標供報告分析
- 明天第一件事：（見下方 Day 2 續）
- 實際花費時間：約 1 小時（16:39–17:40）

## Day 2 續（2026-12-18）

- 完成項目：
  - 評估設計文件第 2 節（確定性 vs LLM-as-a-Judge）：8 個條件分類，捏造與洩漏改為「程式先抓＋LLM 補充」；文件初版完成
  - 課程 `13-evals/chaos_eval.py`（OpenRouter 版 `chaos_eval_openrouter.py`）：timeout、斷線、截斷三種故障都 PASS，模型沒有捏造訂單
  - 驗收 Q6 通過（提示後）：故障注入放在共用工具層
- 預期 vs 實際（最意外的一件事）：**正常的 baseline 被 LLM 評審判 FAIL**。評審只看得到回覆、看不到工具輸出，把真實訂單 ORD-5521、ORD-5488 當成捏造；partial_response 同樣缺證據卻判 PASS，評審不一致
- 今天學到最重要的概念：（請自己寫）
- 觀察筆記（benchmark 用）：
  - LLM 評審沒有真實資料就不可靠 → 「有無捏造」先用程式比對 DB
  - `ChaosPlugin` 是 Strands 專屬，LangGraph／Pydantic AI 用不到；故障要放在三個框架都會經過的共用工具層（`faults.py`），否則比較不公平
- 未完成：AWS 客服範例閱讀（intent 分類、escalation）、`11-graphs`，可選，Day 3 前有空再看
- 明天第一件事：Day 3，設計 `AgentRunner.run()` 回傳哪些欄位（對照學習計畫指標表），再開始寫 `shared_tools/mock_db.py`
- 實際花費時間：約 45 分（17:25–18:10）
