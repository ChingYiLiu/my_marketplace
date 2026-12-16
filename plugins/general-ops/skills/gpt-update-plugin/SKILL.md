---
name: gpt-update-plugin
description: "更新 ChatGPT／Codex 外掛時使用，例如「把 repo 裡最新的技能同步到我的私人 General Ops 外掛」、「更新手機上的 General Ops」或「Codex 的 my-marketplace 還是舊版」。涵蓋 GitHub 原始碼發版、更新同一個 ChatGPT 私人外掛，以及重新整理 Codex 本機市集。"
---

# 更新 ChatGPT 與 Codex 外掛

General Ops 的技能原始碼位於 `ChingYiLiu/my_marketplace` 的 `plugins/general-ops/skills/`。GitHub、ChatGPT 私人外掛與 Codex 本機市集各自有更新步驟。依使用者要求執行對應步驟，最後逐一回報結果。

| 使用者要做的事 | 更新位置 |
| --- | --- |
| 修改或新增 repo 裡的技能 | 修改 Git 工作目錄。使用者要求發版時，再提交並推送到市集追蹤的分支。 |
| 讓網頁或手機上的私人 General Ops 使用新版 | 以 repo 的目標版本為來源，透過 Plugin Creator 更新既有的 ChatGPT 私人外掛。 |
| 讓 Codex 本機讀到 GitHub 上的新版 | 重新整理 `my-marketplace`，確認 General Ops 載入新版。 |

## 1. 確認 GitHub 原始碼

1. 確認要同步的 plugin、技能範圍及來源 commit。若以最新 repo 為準，確認分支與遠端狀態，避免打包工作目錄裡無關的變更。
2. 修改 repo 時，檢查技能的 `SKILL.md`、`agents/openai.yaml`（如有），以及相對路徑引用的資料和圖片。General Ops 的 `family-comic` 有風格參考圖，`credit-card-query` 有更新流程參考檔。
3. Plugin 內容變更時，依 repo 慣例同步遞增該 plugin 根目錄的 `plugin.json` 與 `.claude-plugin/plugin.json` 版本。驗證兩份 JSON 可解析、版本一致、技能 frontmatter 的名稱與目錄相符。
4. 若使用者要求 Git 發版，在推送後確認遠端分支包含目標 commit。GitHub 推送只會更新市集的來源，私人外掛須另行上傳新版。

## 2. 更新同一個 ChatGPT 私人外掛

1. 用 Plugin Creator 查找既有的 **General Ops**，確認外掛的 `plugin_id`、名稱、擁有範圍及 `current_release_id`。可從既有外掛連結或擁有的外掛清單解析 ID。比對名稱與範圍後，用 `get_plugin_files` 讀取目前的 manifest 和檔案清單。
2. 以目前的雲端套件為基礎，合併這次要同步的技能檔案與引用資產。保留既有的外掛 ID、網址、私人範圍、manifest 設定及未涉及的技能。雲端套件版本須高於目前雲端版本，並同步套件內現有的相容 manifest。
3. 把更新後的根目錄 `plugin.json` 和變更檔案依套件內原本的相對路徑放入 ZIP 或 tar.gz。檔案根層應可直接找到 `plugin.json` 和 `skills/`。在外掛來源目錄外建立壓縮檔，檢查檔案列表與引用資產。部分更新會覆蓋上傳的路徑，其餘已上傳檔案由平台保留。只有使用者要求移除時才傳入明確的 `delete_paths`。
4. 用 Plugin Creator 的 `update_plugin`，傳入既有 `plugin_id`、壓縮檔路徑與 `expected_release_id`。如果發版期間版本有變動，重新讀取雲端來源並合併，再產生新版套件。
5. 上傳後讀回更新的檔案，核對 release ID、版本及技能清單。打開回傳的外掛網址檢查技能，另開 ChatGPT 對話輸入 `@General Ops`，選取後用簡短的請求驗證。手機與網頁各自回報實測結果。

## 3. 重新整理 Codex 本機市集

確認 Codex 使用的是 `my-marketplace`，且其追蹤的 Git ref 已包含目標 commit。在使用者的 Codex 環境執行：

```powershell
codex plugin marketplace list
codex plugin marketplace upgrade my-marketplace
```

如果市集尚未註冊，依 repo README 加入 `ChingYiLiu/my_marketplace`。重新整理後，在 Codex 外掛介面檢查 General Ops 的版本及啟用狀態。若仍讀到舊版，先對照市集實際來源與 ref，再查看目前版本支援的安裝或更新方式（`codex plugin --help` 或桌面外掛介面）。完成後開新會話，確認新技能可選取與執行。有專案層設定時，確認該受信任專案的 `.codex/config.toml` 已啟用 `general-ops@my-marketplace`。

## 回報

依這次執行範圍提供來源 commit、ChatGPT 私人外掛連結與版本，或 Codex 市集實際載入的版本。分別標明上傳成功、讀回確認與實際試用的結果。

[Codex 官方市集指令](https://developers.openai.com/plugins/build/plugins)
