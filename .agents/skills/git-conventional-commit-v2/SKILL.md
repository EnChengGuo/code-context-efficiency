---
name: git-conventional-commit-v2
description: 當要為變更撰寫、檢查或修正 git commit 訊息並判斷版本升哪一碼時使用，例如「幫我寫 commit」「review 這則 commit 訊息」「這次變更版本該升幾」，或貼出 git diff／暫存區想提交、提到 commitlint、semantic-release、squash merge 訊息、feat/fix/BREAKING CHANGE。依固定流程判定 type 與破壞性，用樣板產出訊息並以腳本檢查。只要輕量的對話式建議請改用 git-conventional-commit。
compatibility: 需要 uv 與 Python 3.9 以上,各腳本的第三方套件宣告在 scripts/*.py 開頭的 PEP 723 區塊
---

# SOP

## Phase 1 -- 取得變更與專案慣例

1. READ 讀取使用者貼出的變更；沒貼時讀取 git status 與暫存區的 diff，沒有暫存內容再讀未暫存的 diff。
2. READ 讀取近 10 筆 commit 與 commitlint 設定，團隊既有的 type、scope 與語言優先於預設；讀不到 diff 或 commit 歷史時，只依使用者描述寫，scope 省略、語言跟隨使用者，並在交付時說明沒有依據。

## Phase 2 -- 完成 type 與版本影響判定

1. READ 讀取 `rules/type判定-規範.md`，將其視為唯一 type 判定規範來源。
2. THINK 依 type 判定規範判斷這次變更要不要拆成多個 commit。
3. ASK 需要拆分時，說明理由並詢問使用者要拆開還是合併。
4. THINK 依 type 判定規範選出 type，判定是否為破壞性變更，推出版本升哪一碼。

## Phase 3 -- 完成 commit 訊息

1. READ 讀取 `rules/訊息撰寫-規範.md`，將其視為唯一訊息撰寫規範來源。
2. READ 讀取 `templates/commit-message.md`（骨架）與 `templates/commit-message.example.md`（範例），兩個檔案都必須讀取，將其視為唯一 commit 訊息樣板來源。
3. WRITE 依訊息撰寫規範與 commit 訊息樣板，複製骨架並參照範例填寫，輸出 commit 訊息，存成暫存檔；scope、body、footer 用不到時整段省略，連同多餘的空行一起拿掉。
4. READ 讀取 `rules/腳本執行-格式規範.md`，將其視為唯一腳本執行規範來源。
5. DELEGATE 依腳本執行規範執行 `scripts/lint_commit.py`，傳入訊息檔路徑，取回規格錯誤、慣例提醒與版本影響。
6. WRITE 把最終訊息放在 code block 交給使用者，說明選了什麼 type、為什麼、版本會升哪一碼；使用者沒有要求時不自行執行 git commit。
