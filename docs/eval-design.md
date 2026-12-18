# Evaluation Design（評估設計文件）

> Day 2 產出。作者：Morris。狀態：草稿。

## 1. Task Success 的定義

（待填：以 Mock DB 最終狀態判定。成功 = ？失敗 = ？）

## 2. 評估方式分工：確定性 evaluator vs LLM-as-a-Judge

| 要檢查的條件 | 用什麼檢查 | 理由 |
|---|---|---|
| （待填） | | |

## 3. TestCase 欄位草稿

（待填：輸入、初始 DB 狀態、預期最終狀態、允許的工具路徑、是否觸發故障）

## 4. 單輪或多輪

（待填）

## 5. pass^k 的 k 值

（待填）

## 附錄：實驗證據

- 2026-12-03 TrajectoryEvaluator：steered agent 退款 ORD-5521（超過 30 天）得 1.00
- 2026-12-18 RefundStateEvaluator：同一案例 FAIL，`actual=[ORD-5521 $79.99]`，`expected=[]`
- 2026-12-03 OutputEvaluator：「語氣好但沒解決問題」得 0.5 → 主要指標用 pass/fail，不用平均分數
