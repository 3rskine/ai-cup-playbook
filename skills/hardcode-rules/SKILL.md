---
name: hardcode-rules
description: Turn a process rule into a program check with failing tests and a registry entry, so agents cannot skip it. Use when the user says /hardcode, when the same agent mistake happens twice, or when a rule exists only in documentation.
---

# hardcode-rules：把流程規則寫成程式

只寫在文件裡的規則，對 agent 等於沒有。每條規則要有「程式檢查 + 會失敗的測試 + 總表登錄」，三樣都有才算完成。

## 一、拆成可判定的規則

| 欄位 | 內容 |
|---|---|
| 觸發條件 | 什麼情況適用 |
| 檢查內容 | 程式能用數字或字串判定的條件 |
| 失敗處理 | 拒絕、標無效、或停下要求更正 |

不能留「適當」「充分」這種無法判定的詞。

## 二、選一個檢查點

| 檢查點 | 適合的規則 |
|---|---|
| CI | 工單欄位、文件與程式一致、資料路徑 |
| 派工入口 | worker 數、模型、思考程度、brief 欄位 |
| job 啟動前 | 資源計畫、GPU 身分、輸入檔存在、不准在 CPU 做反向傳播 |
| agent 工具呼叫前的 hook | 讀取禁區資料、危險指令 |

要改 hook、CI workflow 或權限設定時，先列出來給使用者決定，不要自己改。

## 三、寫檢查與測試

1. 檢查寫成純函式：輸入明確，回傳問題清單。
2. 每條規則至少一個應失敗、一個應通過的測試，名稱 `test_<規則>_<錯誤簡述>`。

## 四、登錄總表

總表列出：規則、檢查位置、狀態（已接上 CI／只有函式）、測試名稱。總表由程式產生，並有測試確認總表、文件與測試三者一致。

## 禁止

- 為了讓測試通過而放寬檢查。
- 只檢查文字是否存在，不驗證內容。
- 加規則前沒問：它擋的錯誤真的發生過嗎？
