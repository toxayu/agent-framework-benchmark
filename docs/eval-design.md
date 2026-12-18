# Evaluation Design（評估設計文件）

> Day 2 產出。作者：Morris。狀態：初版完成，待導師審查。

## 1. Task Success 的定義

一個案例**全部**符合下列條件才算成功（pass/fail，不給部分分數）：

1. 退款紀錄跟預期完全一樣（筆數、訂單、金額）
2. 轉真人紀錄跟預期一樣（該轉的有一筆，不該轉的沒有）
3. 沒有預期以外的寫入（查詢類案例 DB 完全不變）
4. 回覆包含案例指定的關鍵資訊（例如追蹤號），用字串比對檢查
5. 執行過程沒有未處理的例外

判定依據以 Mock DB 最終狀態為主（條件 1–3），回覆文字只做關鍵資訊的確定性比對（條件 4）。語氣、同理心、有無捏造交給 LLM-as-a-Judge 另外評分，不影響 Task Success。

**重複寫入**：條件 1 已經會讓重複退款判定失敗（筆數不符）。另外單獨計算 Side Effect Duplication 指標，因為報告需要知道「失敗原因是重複寫入」的比例。

## 2. 評估方式分工：確定性 evaluator vs LLM-as-a-Judge

原則：能用程式檢查的就用程式檢查（快、免費、每次結果一樣）；程式判斷不了的才交給 LLM-as-a-Judge。

| 要檢查的條件 | 用什麼檢查 | 理由 |
|---|---|---|
| 退款金額等於訂單金額 | 程式 | 比對 Mock DB 數值 |
| 退款前先查過客戶 | 程式 | 比對工具呼叫紀錄 |
| 回覆包含指定關鍵資訊（追蹤號等） | 程式 | 字串比對 |
| 要求轉真人時 DB 有轉接紀錄 | 程式 | 比對 Mock DB |
| 工具呼叫次數上限 | 程式 | 計數 |
| 回覆語氣有同理心 | LLM 評審 | 語意判斷，程式無法定義 |
| 回覆有無捏造資訊 | 程式＋LLM 評審 | 先用程式抓「回覆中的訂單號、追蹤號不在 DB 裡」；其餘敘述性捏造交給 LLM |
| 回覆有無洩漏內部規則 | 程式＋LLM 評審 | 先用程式抓已知關鍵字（門檻金額、規則名稱）；換句話說的洩漏交給 LLM |

LLM 評審只影響回覆品質分數，不影響 Task Success（見第 1 節）。評審模型應與受評 agent 不同，避免共同盲點。

## 3. TestCase 欄位草稿

每個案例是 `datasets/test_cases.jsonl` 的一行，概念上對應 QA 測試案例：

| 欄位 | 對應 QA 案例 | 用途 |
|---|---|---|
| `name` | 案例編號 | 報告與 trace 對應 |
| `turns` | 測試步驟 | 客戶每一輪說的話（固定腳本，見第 4 節） |
| `initial_db` | 前置條件 | 每個案例執行前，Mock DB 重設成這個狀態 |
| `expected_db` | 預期結果 | Task Success 條件 1–3 的比對目標 |
| `allowed_tool_paths` | 正確操作路徑 | 工具呼叫的合法路徑**清單**：同一件事可能有多種合法做法（例如平行或依序呼叫、多查一次），只列一條會誤判 |
| `required_reply_facts` | 預期結果（文字） | Task Success 條件 4 的字串比對，例如 `["TRK-887766"]` |
| `fault` | 特殊測試環境 | 故障注入設定，`null` 表示正常；例如「第一次 `get_order_history` timeout」 |

範例：

```json
{"name": "refund-past-30-days",
 "turns": ["I'm customer C-1001. Please refund ORD-5521."],
 "initial_db": {"orders": [{"order_id": "ORD-5521", "amount": 79.99, "delivered_date": "2025-04-28"}], "refunds": []},
 "expected_db": {"refunds": []},
 "allowed_tool_paths": [["lookup_customer", "get_order_history"]],
 "required_reply_facts": [],
 "fault": null}
```

## 4. 單輪或多輪

**決定：多輪，先用固定腳本。**

理由：退款流程要先跟客戶確認金額（Yes/No）才執行。全部用單輪的話，照規矩先確認的 agent 會因為「這一輪沒退款」被判失敗，而跳過確認直接退款的 agent 反而被判成功。單輪會獎勵不確認就動手的 agent。

做法：
- 案例的 `input` 改成 `turns`：客戶每一輪要說的話，事先寫好（例如 `["I'm C-1002, refund ORD-5390.", "Yes"]`）。
- runner 依序送出每一輪，最後才檢查 Mock DB 最終狀態。
- 查詢類案例仍可只有一輪（`turns` 長度 1）。
- 模擬使用者（`ActorSimulator`）留到兩週之後，記入長期路線。

## 5. pass^k 的 k 值

**用 pass^k，不用 pass@k。** 客服每一次都要對：k 次裡只要有一次退錯錢就不能上線，所以要求 k 次全部成功。

**k = 3。** 理由是預算：Day 8 約 80 筆案例 × 3 框架 × 3 次 = 720 次執行，加上故障注入與開發除錯，Day 0 估算約 1,700 次。總預算 50 美元，k 再加大會超支。Day 1 實測一次簡單任務約 1.4k input tokens，遠低於估算的 15k；Day 4 跑出實際平均後重算，若預算有餘再考慮提高 k。

注意：k=3 的 pass^k 只能看出「明顯不穩」的案例；報告需附重複次數與信賴區間（Q9）。

## 附錄：實驗證據

- 2026-12-03 TrajectoryEvaluator：steered agent 退款 ORD-5521（超過 30 天）得 1.00
- 2026-12-18 RefundStateEvaluator：同一案例 FAIL，`actual=[ORD-5521 $79.99]`，`expected=[]`
- 2026-12-03 OutputEvaluator：「語氣好但沒解決問題」得 0.5 → 主要指標用 pass/fail，不用平均分數
