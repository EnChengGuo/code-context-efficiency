---
name: trunk-based-development-v2
description: 當要診斷團隊分支流程、評估或導入 Trunk-Based Development（主幹開發）時使用，例如「GitFlow 的功能分支活太久」「合併地獄」「要不要用 merge queue」「怎麼導入 feature flag」，或描述人數、發布頻率、分支壽命想改善流程，也用於教學。依固定流程盤點現況、找出最大落差並給第一步，附來源標註。只要輕量問答或要查原站筆記細節請改用 trunk-based-development。
---

# SOP

## Phase 1 -- 完成現況盤點

1. READ 讀取 `rules/診斷-規範.md`，將其視為唯一診斷規範來源。
2. ASK 詢問使用者缺的現況：分支流程、團隊人數與同時寫入者、分支壽命與 PR 等待時間、發布頻率與發布後 bug 在哪裡修、build 時間與提交前是否在本機跑完整 build，已知的不重問。
3. THINK 依診斷規範判斷使用者的情境是否符合主幹開發的前提。

## Phase 2 -- 完成落差診斷與建議

1. THINK 依診斷規範對照現況找出落差，只取最大的一個落差。
2. THINK 依診斷規範決定第一步與配套。
3. READ 讀取 `rules/來源標註-規範.md`，將其視為唯一來源標註規範來源。
4. READ 讀取 `templates/tbd-advice.md`（骨架）與 `templates/tbd-advice.example.md`（範例），兩個檔案都必須讀取，將其視為唯一建議單樣板來源。
5. WRITE 依建議單樣板與來源標註規範，複製骨架並參照範例填寫，輸出診斷與建議。

## Phase 3 -- 完成教學驗收（只在使用者要求教學時進行）

1. ASK 講一個概念並出一個小題，請使用者用自己的話回答。
2. THINK 依回答找出缺口並補上。
3. ASK 請使用者練習向他人說明，作為驗收。
