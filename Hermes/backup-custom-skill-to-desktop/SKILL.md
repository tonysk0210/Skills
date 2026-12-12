---
name: backup-custom-skill-to-desktop
description: "使用者要求存入或更新正式客製 Hermes Skill 時，將完整 Skill 資料夾複製到 Mac 桌面並核對。"
---

# 客製 Skill 桌面備份

1. 先完成使用者要求的正式存檔或更新。確認 Hermes 正式技能目錄 `~/.hermes/skills/` 中正式版的實際位置及 `SKILL.md`；預覽、草稿或存檔失敗時不複製。
2. 將該份 Skill 的完整資料夾（含程式、範本等支援檔）複製到 `~/Desktop/skills/Hermes/<skill-name>/`；母目錄不存在就建立。不複製其他 Skill、版本歷史、憑證或 macOS 的 `.DS_Store`。若路徑有符號連結或內容含憑證，停止備份並回報。
3. 若已有副本，先比對。相同就不重寫；若不同，先把舊副本移到桌面備份目錄下的 `.backups/`（使用不重複的名稱），再放入新版，不刪除舊副本。若無法保留舊副本就不覆蓋。
4. 用 `diff -qr -x .DS_Store` 核對正式版和桌面副本。分開回報正式存檔和桌面備份的結果；未通過比對就不宣稱備份完成。除非使用者另有要求，不上傳 GitHub 或雲端。
