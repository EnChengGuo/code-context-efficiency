# Rule 1 - 一個 commit 只做一種性質的事

- Level: `SHOULD`
- 一個 commit 只做一種性質的事；同時有新功能與修 bug，或功能與無關的重構，建議拆開
- type 只有一個，混在一起會讓另一件事從 changelog 消失
- 同一檔案混合多種變更時，可用 `git add -p` 分段暫存
- 規格說的是「盡量拆」，不是強制
- 「同一種性質」的判準：目的相同、必須一起上線也一起還原的變更，算同一種性質，不必拆
- 拆開後各自可以單獨上線或單獨還原的變更，算不同性質，建議拆開

## Good Example

- 新功能與修 bug 拆成兩個 commit，各自有一個 type

```text
feat(cart): add coupon field
fix(cart): correct total when quantity is zero
```

- 新增登入並移除舊登入路徑，目的相同且必須一起上線、一起還原，算同一種性質，合為一個 commit

```text
feat(auth)!: replace legacy login with token login
```

## Bad Example

- 兩件事混成一個 commit，修 bug 那件事會從 changelog 消失

```text
feat(cart): add coupon field and fix zero quantity total
```

- 目的不同、可單獨還原的兩件事硬塞進同一個 commit，以「都在 auth 底下」當作同一種性質

```text
feat(auth): add token login and fix typo in password error message
```

# Rule 2 - 拆不開時選影響最大的 type，並由使用者決定拆或合

- Level: `MUST`
- 拆分的理由必須告訴使用者，由使用者決定要拆開還是合併，不自行替使用者決定
- 拆不開時，選版本影響最大的 type，另一件事寫進 body

## Good Example

- 拆不開時以 `feat` 為 type，修 bug 寫進 body

```text
feat(cart): add coupon field

Also fix the total when quantity is zero.
```

## Bad Example

- 拆不開卻選了影響較小的 `fix`，且 body 沒提新功能，MINOR 變更被漏掉

```text
fix(cart): correct total when quantity is zero
```

# Rule 3 - type 依「對使用者的行為變化」選擇

- Level: `MUST`
- 先問「對使用這個專案的人，行為有什麼變化」，再依下表選 type
- 新增能力、舊用法照舊：用 `feat`，升 MINOR
- 修正錯誤行為、介面不變：用 `fix`，升 PATCH
- 舊用法會壞：任何 type 都可能，加 `!` 或 `BREAKING CHANGE:`，升 MAJOR
- `docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`、`revert`：不升版
- 依賴更新、開發工具調整通常是 `build` 或 `chore`

## Good Example

- 依行為變化選 type：新增匯出能力用 `feat`，升 MINOR

```text
feat(export): add CSV export
```

## Bad Example

- 依檔案位置選 type，把修改使用者可見行為的變更當成 `chore`

```text
chore(export): add CSV export
```

# Rule 4 - 不升版的 type 名稱是慣例，自訂 type 的版本影響要另外設定

- Level: `MUST`
- `feat` 與 `fix` 以外的 type 名稱是 Angular / commitlint 的慣例，規格只要求 `feat`、`fix` 的語意，其他 type 允許自訂
- 使用自訂 type 時，版本影響與檢查要另外在工具設定，不可假設工具會自動認得
- 專案已有的 type 慣例優先於預設表

## Good Example

- 自訂 type 並說明版本影響需在工具設定

```text
Custom type `deps` is allowed by the spec. Its version impact (none) must be set in the
release tool config, since the tool does not know it by default.
```

## Bad Example

- 自創 type 卻假設工具會自動處理版本

```text
deps(lodash): bump to 4.17.21
(assumes the release tool will bump PATCH automatically)
```

# Rule 5 - 破壞性判定看「舊用法會不會壞」，不看改動大小

- Level: `MUST`
- 破壞性是「舊用法會不會壞」，不是改動大不大
- 內部重寫但對外介面不變，不是破壞性
- 只改一個參數名但外部會報錯，就是破壞性

## Good Example

- 內部重寫、對外介面不變，不標破壞性

```text
refactor(parser): rewrite tokenizer without changing the public API
```

## Bad Example

- 改動只有一個參數名，外部呼叫會報錯，卻沒標破壞性

```text
refactor(api): rename parameter userId to id
```

# Rule 6 - 版本影響取該次變更中最高的一碼

- Level: `MUST`
- 有破壞性變更升 MAJOR，否則有 `feat` 升 MINOR，否則有 `fix` 升 PATCH，其餘不升版
- 必須在回報中寫出版本升哪一碼與理由

## Good Example

- 同時有破壞性變更，版本影響取 MAJOR

```text
feat(auth)!: drop legacy /auth path
Version impact: MAJOR (old /auth callers break)
```

## Bad Example

- 有破壞性變更卻只回報 MINOR

```text
feat(auth)!: drop legacy /auth path
Version impact: MINOR
```

# Rule 7 - squash merge 看合併後的淨結果

- Level: `MUST`
- squash merge 的訊息依合併後的淨結果判定 type 與版本影響
- 分支上的 wip 與中間 commit 不進訊息
- type 依最終對外影響決定

## Good Example

- 分支上先 wip 再修正，合併訊息只描述最終結果

```text
feat(search): add fuzzy matching
```

## Bad Example

- 把分支上的 wip 寫進合併訊息

```text
feat(search): wip fuzzy matching, fix typo, retry, add fuzzy matching
```

# Rule 8 - 選錯 type 時依是否已發佈處理

- Level: `MUST`
- 未發佈（僅限未推送或自己的分支）可用 `git rebase -i` 改寫訊息
- 已發佈不退版本，往前補正確級別的 commit

## Good Example

- 已發佈的 `fix` 其實是破壞性變更，往前補正確級別

```text
feat(api)!: remove deprecated endpoint

BREAKING CHANGE: the endpoint removed in the earlier fix is no longer available.
```

## Bad Example

- 已推送到共用分支還用 rebase 改寫歷史

```text
git rebase -i origin/main~5   (on a shared, already pushed branch)
```

# Rule 9 - revert 先確認專案怎麼做

- Level: `SHOULD`
- 規格未定義 revert，先確認專案既有做法
- 常見寫法是 `revert:` 開頭，並用 footer 引用被還原的 SHA

## Good Example

- 以 `revert:` 開頭並在 footer 引用 SHA

```text
revert: feat(search): add fuzzy matching

Refs: 676104e
```

## Bad Example

- 沒說明是還原，也沒引用被還原的 commit

```text
chore: undo search change
```

# Rule 10 - 0.x 階段仍照規則判定

- Level: `MUST`
- 版本在 0.x 時，type 與破壞性判定仍照上述規則，不因 0.x 就省略 `!` 或 `BREAKING CHANGE:`
- 是否讓 0.x 的破壞性變更只升 MINOR，屬專案工具設定，不影響訊息怎麼寫

## Good Example

- 0.x 階段的破壞性變更仍標示

```text
feat(api)!: rename config key timeout to timeoutMs
```

## Bad Example

- 以「還在 0.x」為由，不標破壞性

```text
feat(api): rename config key timeout to timeoutMs
```
