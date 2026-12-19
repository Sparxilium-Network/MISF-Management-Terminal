# Agent 規則與文件放置

2026-11-07

- 使用者要求移除根目錄 `AGENTS.md`。原內容（專案命名、遠端、完成即 commit、禁止 push、保留使用者既有變更、提交後執行 `package.ps1`）移到 `docs/PROJECT-DEV.md` 的「專案慣例」。
- 依 `.claude/Common-dev-instruct-v4.md`（人工維護，Agent 不得修改；2026-12-17 起為 v4，取代 v2 的 `Common-dev-instruct.md`）：
  - `README.md` 只放使用者說明；進階用法在 `docs/user-guide.md`；開發文件入口是 `docs/PROJECT-DEV.md`。
  - `README.md` 與 `docs/` 每份文件標題下方標註最後修改日期與修改前的 `HEAD` 短雜湊。
  - 決策、驗證結果、推論放 `.cowork/`，不放 `docs/`。
  - commit message：英文標題 + 空行 + 繁體中文說明；以明確路徑 `git add`。
- 2026-11-07 已把 `docs/` 中的驗證紀錄（測試數、實測結果、日期化的檢查紀錄、「不推論」類判斷）搬到 `.cowork/verification/`。
- `docs/luksbox-evaluation.md` 改名為 `docs/luksbox-design.md`，只保留設計、限制與測試範圍。
- `.daybrake/` 是 DayBrake 安全測試的專屬目錄，維持原樣，不搬進 `.cowork/`；摘要見 `verification/storage-security-daybrake.md`。
- `assets/README.md` 與 `third_party/LUKSbox/PATCHES.md` 是素材／上游修改說明（PATCHES 為 Apache-2.0 修改聲明），不套用 docs 標頭規則，未改動。
- `.claude/` 已被 `.gitignore` 排除；其中 `AGENT.md`、`Common-dev-instruct-v4.md` 不會被 Claude Code 自動載入。
- 2026-11-10 使用者同意 Claude 的記憶放在 Claude Code 自己的記憶目錄（`~/.claude/projects/<專案>/memory/`），但必須與 `.claude/MEMORY.md` 保持同步：任一邊新增、修改或刪除記憶時，同一次工作中更新另一邊。
- 2026-12-19 套用 v4：
  - 記憶：v4 預設只寫 `.claude/MEMORY.md`，但使用者決定維持上一條的兩邊同步（v4 第 4 章允許專案規定優先）。
  - 參考資料目錄由 `reference-only-no-leak/` 改名為 `.reference-only/`，並列入 `.gitignore`。
  - `.cowork/` 視為公開內容：實際主機名稱改寫為「測試主機 A～D」等代稱，之後只寫代稱。

2026-12-19

- 使用者要求 README 與 docs 改成雙語，版面比照 Sparxilium-Network/ABMPT-TestDummy：
  - 英文為主：根目錄 `README.md` 與 `docs/*.md`、`docs/test/*.md` 是英文版；繁體中文版放在 `docs/zh-tw/` 下的同名檔案（`docs/zh-tw/README.md`、`docs/zh-tw/test/`）。
  - 每份文件標題下方有語言切換列（`English | [繁體中文](...)`／`[English](...) | 繁體中文`）；README 開頭置中顯示 `assets/icons/misf-128.png`。
  - 英文版標頭為 `> Last modified: <日期> | Base commit: \`<短雜湊>\``，繁中版維持原格式。
  - 改文件時兩種語言一起改；英文版的介面名稱以 `app/locales/en-us.json` 的字串為準。
  - `sshtest/` 底下的 README 維持繁體中文，未做雙語。
  - `scripts/package.ps1` 另外複製 `docs/zh-tw/*.md`；`docs/test/` 與以前一樣不打包。
