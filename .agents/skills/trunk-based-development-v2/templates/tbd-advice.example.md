# 40 人每日發布團隊主幹開發診斷與建議

## 現況摘要

- 團隊規模：40 人同時寫入（站上建議：約 15 人以下可直接進 trunk，更多人用短命分支加 PR）
- 發布：每日發布，且長期維護 release 分支、與 trunk 雙向合併（站上建議：高頻發布從 trunk 發，低頻發布前才切 release 分支）
- 審查：PR 平均等 3 小時（站上建議：數分鐘最好，超過一兩小時傷害週期）
- build：25 分鐘（站上建議：約 1 分鐘快、10 分鐘以上慢）
- 分支壽命：待確認
- 修 bug：待確認

## 最大落差與理由

- 最大落差：發布
- 理由：你們每日發布，已屬高頻發布，卻長期維護 release 分支並雙向合併；每次合併都可能帶進與 trunk 不一致的變更，也多出一條要長期照顧的線，這與站上高頻發布直接從 trunk 發的建議差距最大。
- 其他落差（只簡述）：PR 等 3 小時、build 25 分鐘，兩者都偏慢，等發布流程收斂後再談；分支壽命與修 bug 方式尚待確認。

## 第一步

先挑一個明確的日期，之後的每日發布改從 trunk 打 tag 發出，不再往 release 分支合併新變更。
既有的 release 分支先凍結成只做舊版本維護，不再與 trunk 雙向合併；發布後發現的 bug，改成在 trunk 修好再發新版。

## 配套

- 未完成的功能要藏在預設關閉的開關後面，trunk 才能隨時發布。
- 開關開與關兩邊都要有測試，並定期清掉不用的開關。
- build 要縮短，審查要維持在小時內，否則每日從 trunk 發布會被拖慢。

## 來源標註

- 站上明示 [branch-for-release]：高頻率持續交付的團隊可以完全不開 release 分支，對應 https://trunkbaseddevelopment.com/branch-for-release/。
- 站上明示 [release-from-trunk]：高頻發布直接從 trunk 發布，bug 以往前修（fix forward）處理，對應 https://trunkbaseddevelopment.com/release-from-trunk/。
- 站上明示 [continuous-review]：審查數分鐘最好，超過一兩小時傷害週期，對應 https://trunkbaseddevelopment.com/continuous-review/。
- 站上明示 [fast-green-builds]：build 約 1 分鐘算快、10 分鐘以上算慢，對應 https://trunkbaseddevelopment.com/fast-green-builds/。
- 站上明示 [5-min-overview]：「release ready」指隨時能在短時間（文中舉例一小時）上線，對應 https://trunkbaseddevelopment.com/5-min-overview/。
- 我的補充：站上提到約 15 人以下可直接進 trunk，這是經驗值不是定律；你們 40 人，我推論採短命分支加 PR 較合適。
- 我的補充：你們 PR 等 3 小時、build 25 分鐘，我推論兩者互相拖累，build 慢使審查也難以更快，但這是推測，需要實際數據確認。
