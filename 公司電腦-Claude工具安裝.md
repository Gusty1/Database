# 公司電腦的 Claude 工具安裝

給公司電腦上的 Claude：使用者想讓這台電腦的 plugin、skill 和 codegraph 跟家裡那台一樣。請照順序做，全程用繁體中文，最後照「驗收」逐項回報。

整理日期：2026-12-28（家裡是 Windows 11、Claude Code 2.1.358）

## 清單

| 名稱 | 類型 | 家裡的版本 | 用途 | 來源（GitHub） |
|---|---|---|---|---|
| ponytail | plugin | 5.4.0 | 用最少的程式碼完成工作 | `DietrichGebert/ponytail` |
| mattpocock-skills | plugin | 1.3.1 | 釐清需求、除錯、測試 | `anthropics/claude-plugins-official` |
| frontend-design | plugin | 1.1.1 | 設計新畫面、大改版 | `anthropics/claude-plugins-official` |
| dart-flutter | plugin | 1.0.7 | Flutter 開發，可連接執行中的 App | `flutter/agent-plugins` |
| humanizer-zh-tw | skill | 2026-09-25 | 潤飾中文，去除 AI 味 | `kevintsai1202/Humanizer-zh-TW` |
| codegraph | 獨立程式 + MCP | 1.6.7 | 查程式碼的關聯 | `colbymchenry/codegraph` |

這些工具裝在電腦上，不會跟著 Claude 帳號走。

## 開始前

1. 執行下面的指令，告訴使用者目前的狀況。缺少 `claude`、Node.js 或 Git 時，先問使用者要不要裝。

   ```text
   claude --version
   node --version
   git --version
   claude plugin list
   claude mcp list
   ```

2. 告訴使用者會安裝上面這些第三方工具，**等使用者確認公司允許後再裝**。
3. 被公司政策、權限或網路擋下來時，停下來回報，不要繞過。
4. 這台電腦原本就有的 plugin、skill 和設定都保留，已經裝過的就跳過。`CLAUDE.md` 只照第 4 步加一行，其他內容不要動。
5. **claude-mem**：舊版的設定文件有裝，家裡現在已經移除。如果這台有裝，告訴使用者並問要不要移除，不要自己刪。
6. **dart-flutter** 需要電腦上有 Flutter。執行 `dart --version` 確認，沒有的話先問使用者要不要裝這個 plugin。

## 1. 安裝 plugin

```powershell
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

```powershell
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install mattpocock-skills@claude-plugins-official
claude plugin install frontend-design@claude-plugins-official
```

```powershell
claude plugin marketplace add flutter/agent-plugins
claude plugin install dart-flutter@dart-flutter
```

來源顯示已存在時，繼續下一行就好。下載可能要好幾分鐘，不是當掉。ponytail 裝好後顯示 `4 userConfig options not yet set` 也可以略過，強度在第 5 步設定。

## 2. 安裝 humanizer-zh-tw

```powershell
npx -y skills add kevintsai1202/Humanizer-zh-TW -a claude-code -g -y
```

不要加原作者說明裡的 `--full-depth`，那會多裝一個清除文字浮水印的 skill，用不到。

## 3. 安裝 codegraph

**安裝程式，並關閉匿名使用統計：**

```powershell
npm i -g @colbymchenry/codegraph@latest
codegraph telemetry off
```

**接上 Claude（MCP）：**

```powershell
claude mcp add --scope user codegraph '--' codegraph serve --mcp
```

`'--'` 的引號不能省略，否則在 PowerShell 會出現 `unknown option '--mcp'`。

**幫專案建立索引：** 問使用者要在哪些專案使用，再到那些專案的資料夾各執行一次。

```powershell
codegraph init --local-only
```

`--local-only` 會讓索引只留在這台電腦，不會出現在公司的 git 裡。之後開著 Claude 時會自動更新，不用手動同步。

## 4. 在全域 CLAUDE.md 加一行

位置是 `%USERPROFILE%\.claude\CLAUDE.md`。在 `Ask first` 清單的最後面加上這行，前面要保留兩個空格：

```markdown
  * A request that can be read in more than one way, when the readings lead to different results. Ask before starting, not midway.
```

- 通常會接在 `Anything hard to reverse, or whose intent or impact is unclear.` 的下一行。
- 已經有這行就跳過。
- 找不到 `Ask first` 清單或這個檔案時，先問使用者要加在哪裡。

意思是：需求有不只一種解讀，而且做出來的結果會不同時，要在動手前先問，不要做到一半才問。

## 5. 請使用者重開 Claude

重開後，請使用者在對話中輸入一次，把 ponytail 的預設強度固定成 lite：

```text
/ponytail default lite
```

## 驗收

- [ ] `claude plugin list` 顯示四個 plugin 都是 enabled（沒裝 dart-flutter 就是三個）。
- [ ] `claude mcp list` 顯示 codegraph 是 Connected。有裝 dart-flutter 的話，`dart-mcp-server` 也是 Connected。
- [ ] `%USERPROFILE%\.claude\skills\humanizer-zh-tw\SKILL.md` 存在。
- [ ] 全域 `CLAUDE.md` 的 `Ask first` 清單有第 4 步那行，而且只出現一次。
- [ ] `%APPDATA%\ponytail\config.json` 裡的 `defaultMode` 是 `lite`。
- [ ] 在建立過索引的專案開新對話，請 Claude 用 codegraph 查一個類別，能查到程式碼。

## 平常怎麼用

大多會自動啟用，照平常說話就好。要指定時，在訊息開頭輸入指令：

| 想做的事 | 輸入 |
|---|---|
| 做新功能前，先把需求問清楚 | `/mattpocock-skills:grill-me` |
| 看不懂 Claude 的回答，要它換個方式講 | `/mattpocock-skills:wait-what` |
| 對話太長，整理後換新對話接著做 | `/mattpocock-skills:handoff` |
| 重新設計畫面 | `/frontend-design:frontend-design` 加上需求 |
| 把中文改自然 | `/humanizer-zh-tw` 加上文字 |

- **codegraph**：建立過索引的專案，Claude 會自己查。
- **dart-flutter**：先用 debug 模式把 App 跑起來，再說「連上執行中的 App，看有沒有錯誤」。

## 更新

```powershell
claude plugin marketplace update
claude plugin update ponytail@ponytail
claude plugin update mattpocock-skills@claude-plugins-official
claude plugin update frontend-design@claude-plugins-official
claude plugin update dart-flutter@dart-flutter
npx -y skills update humanizer-zh-tw -g -y
npm i -g @colbymchenry/codegraph@latest
```

- 更新後要重開 Claude 才會生效。
- **不要用 `codegraph upgrade`**：它會在 `settings.json` 加一個每次送出訊息都會執行的 hook。
- codegraph 的發布說明有建議重建索引時，到各專案執行 `codegraph index`。

## 常見問題

- **PowerShell 顯示「因為這個系統上已停用指令碼執行」**：把指令開頭的 `npm`、`npx`、`claude`、`codegraph` 改成 `npm.cmd`、`npx.cmd`、`claude.cmd`、`codegraph.cmd`。不用去改系統的執行原則。
- **下載 plugin 逾時**：先執行 `$env:CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS = "600000"`，再重試一次。
- **裝好後看不到新的 skill**：已經開著的對話不會更新，要重開 Claude。
