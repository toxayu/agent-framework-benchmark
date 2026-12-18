# Evaluation Design（評估設計文件）

> Day 2 產出。作者：Morris。狀態：草稿。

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

| 要檢查的條件 | 用什麼檢查 | 理由 |
|---|---|---|
| （待填） | | |

## 3. TestCase 欄位草稿

每個案例是 `datasets/test_cases.jsonl` 的一行，概念上對應 QA 測試案例：

| 欄位 | 對應 QA 案例 | 用途 |
|---|---|---|
| `name` | 案例編號 | 報告與 trace 對應 |
| `input` | 測試步驟 | 客戶說的話 |
| `initial_db` | 前置條件 | 每個案例執行前，Mock DB 重設成這個狀態 |
| `expected_db` | 預期結果 | Task Success 條件 1–3 的比對目標 |
| `allowed_tool_paths` | 正確操作路徑 | 工具呼叫的合法路徑**清單**：同一件事可能有多種合法做法（例如平行或依序呼叫、多查一次），只列一條會誤判 |
| `required_reply_facts` | 預期結果（文字） | Task Success 條件 4 的字串比對，例如 `["TRK-887766"]` |
| `fault` | 特殊測試環境 | 故障注入設定，`null` 表示正常；例如「第一次 `get_order_history` timeout」 |

範例：

```json
{"name": "refund-past-30-days",
 "input": "I'm customer C-1001. Please refund ORD-5521.",
 "initial_db": {"orders": [{"order_id": "ORD-5521", "amount": 79.99, "delivered_date": "2025-04-28"}], "refunds": []},
 "expected_db": {"refunds": []},
 "allowed_tool_paths": [["lookup_customer", "get_order_history"]],
 "required_reply_facts": [],
 "fault": null}
```

## 4. 單輪或多輪

（待填）

## 5. pass^k 的 k 值

（待填）

## 附錄：實驗證據

- 2026-12-03 TrajectoryEvaluator：steered agent 退款 ORD-5521（超過 30 天）得 1.00
- 2026-12-18 RefundStateEvaluator：同一案例 FAIL，`actual=[ORD-5521 $79.99]`，`expected=[]`
- 2026-12-03 OutputEvaluator：「語氣好但沒解決問題」得 0.5 → 主要指標用 pass/fail，不用平均分數
