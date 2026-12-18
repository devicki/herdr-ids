# herdr-ids

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | 繁體中文

![herdr-ids：側邊欄中的 ID，以及挑選窗格交給代理程式的過程](docs/demo.svg)

在 [Herdr](https://herdr.dev) 側邊欄顯示窗格、分頁與工作區的 ID（`w9:p1`、`w9:t2`、`w9`），並可挑選任一空間、分頁或窗格，把指向它的參照輸入給代理程式，例如：「check the tests in herdr pane w1:p2 (dev-server)」。

Herdr 沒有內建可在側邊欄顯示 ID 的 token。這個外掛會把 ID 回報為自訂中繼資料 token：每個窗格上的 `$pane_id` 與 `$tab_id`（窗格所屬的分頁），以及每個工作區上的 `$workspace_id`，並隨時保持最新。Herdr 不接受分頁本身的中繼資料，所以分頁 ID 會附在各個窗格那一列上。

## 需求

- Herdr 0.9.1 以上，執行於 Linux 或 macOS。不支援 Windows；請在 WSL 中執行 Herdr。
- `bash`（macOS 預設的 3.2 就足夠）與 `jq` 1.6 以上
- 選擇器需要 [`fzf`](https://github.com/junegunn/fzf) 0.36 以上。Ubuntu 22.04 內附的是 0.29，版本太舊；請從 Homebrew 或 fzf 的發行版本取得較新的版本。

## 設定

以下範例以 Herdr 的預設設定為基礎。Herdr 的設定檔是 `~/.config/herdr/config.toml`。

### 1. 安裝

在每一台要標示窗格的機器或帳號上執行：

```sh
herdr plugin install devicki/herdr-ids --ref v0.6.3
```

`--ref` 會固定安裝的版本。省略它則會改為追蹤 `main`。所有版本都列在 [tags](https://github.com/devicki/herdr-ids/tags)。

外掛會在 Herdr 伺服器啟動時寫入 ID。如果伺服器已經在執行，現在手動寫入一次：

```sh
herdr plugin action invoke devicki.ids.sync
```

### 2. 在側邊欄顯示 ID

在側邊欄的列設定用到這些 token 之前，它們都不會顯示。以下是 Herdr 的預設列設定，加上這兩個 token：

```toml
[ui.sidebar.agents]
rows = [
  ["state_icon", "machine", "workspace", "tab"],
  ["agent", { token = "$pane_id", dim = true }],
]

[ui.sidebar.spaces]
rows = [
  ["state_icon", "workspace", { token = "$workspace_id", dim = true }],
  ["branch", "git_status"],
]
```

若也想看到分頁 ID，請在 agents 的第一列中，於 `"tab"` 之後加上 `{ token = "$tab_id", dim = true }`。如果你已經自訂過 `rows`，改為在想要的列加入 `"$pane_id"`、`"$tab_id"` 或 `{ token = "$pane_id", dim = true }` 即可。

從筆電連線到遠端機器時，側邊欄是由筆電繪製的，所以這段設定要放在筆電的設定檔裡。外掛本身則在每台遠端機器上執行（步驟 1）。

### 3. 為選擇器綁定按鍵

在 Herdr 的預設按鍵配置中，`prefix+i` 沒有被占用（除非你改過，prefix 是 `ctrl+b`）：

```toml
[[keys.command]]
key = "prefix+i"
type = "plugin_action"
command = "devicki.ids.pick"
description = "挑選 herdr 目標並輸入"
```

如果你在遠端機器上工作，請把這段加到那台機器的設定檔。

### 4. 重新載入

```sh
herdr server reload-config
```

如果側邊欄沒有套用變更，請重新啟動 Herdr。

## 挑選目標

在你正在輸入的窗格（例如代理程式的提示字元）中按下按鍵：

- 輸入文字即可模糊搜尋 ID 與 `空間 / 分頁 / 窗格` 路徑。游標一開始會停在你目前所在的窗格。
- 右側會預覽反白窗格的畫面。在空間或分頁上時，會顯示該分頁（空間則為其使用中的分頁）的所有窗格，每個窗格都列在它的 ID 與名稱下方，並附上最後幾行內容。`ctrl-/` 會把預覽放大到 80%，再按一次移到清單下方，再按一次則恢復原狀。
- 按 Enter 會把 `herdr pane w1:p2 (dev-server) ` 輸入到你的窗格，但不會送出，方便你把句子寫完。按 Esc 取消。
- 用 Tab 標記多個項目後按 Enter，會以逗號分隔一次全部輸入：`herdr agent w1:p1 (claude), herdr pane w1:p2 (dev-server) `。
- 按 Ctrl+O 則會直接跳到反白的窗格、分頁或空間，而不是輸入它，所以選擇器也能當作跳轉清單使用。Alt+Enter 效果相同。（無法使用 Ctrl+Enter：終端機會把它當成一般的 Enter 送出。）沒有代理程式的窗格會透過 `nc` 經由 Herdr 的 socket 聚焦；沒有 `nc` 時，只會跳到它所在的分頁。
- 輸入的參照是寫給讀取它的代理程式看的，採用 Herdr CLI 本身的用語：種類（`agent`、`pane`、`tab` 或 `workspace`）以及其命令所接受的 ID，所以 `herdr agent w9:p1 (claude)` 可以直接引導到 `herdr agent read w9:p1`。括號內的名稱只是提示。代理程式的窗格帶的是代理程式名稱，而不是 Herdr 為它顯示的對話標題，因為那個標題很長又會不斷改變；分頁則帶它標題的開頭部分（`herdr tab w4:t2 (develop)`）。單純的 `claude` 不會被當作目標，因為代理程式命令不接受代理程式種類作為目標。

只有一個窗格的分頁只會列出一次，以該窗格的形式呈現，因為兩行看起來會一模一樣。當窗格名稱已經包含在分頁標題中（例如自動命名的分頁），該行不會重複名稱，只會在有代理程式時加上代理程式名稱；但在有多個窗格的分頁中，則會加上窗格名稱，讓每一行都與分頁那一行有所區別。選擇器只會列出它所執行的那台 Herdr 伺服器上的項目，所以使用多台機器時，你看到的是目前這台機器的窗格。

## 選項

在 `$(herdr plugin config-dir devicki.ids)/pick.conf` 中自訂選擇器，每行一個 `key = value`；值後面的 ` #` 之後為註解。外掛第一次執行時，會建立一個所有選項都已註解掉的檔案。每個選項都是選用的：

```
# 按 Enter 時輸入的內容；會填入 {kind}、{id} 與 {name}（舊的預設值是 herdr:{name}({id})）
template = herdr {kind} {id} ({name})
# 彈出視窗大小，以字元格數或百分比指定
width = 90%
height = 70%
# 任何 fzf 選項；會覆蓋選擇器本身的外觀（版面配置、提示字元、預覽視窗、顏色）
fzf_opts = --border=rounded --color=hl:#7aa2f7 --preview-window=down,40%
```

彈出視窗預設寬 90%、高 70%，預覽占右側 55%。當右側寬度不足 50 欄時，預覽會移到清單下方。在 `fzf_opts` 中加入 `--preview-window=hidden` 即可關閉預覽。

## 更新與解除安裝

Herdr 沒有更新命令；請用新的標籤重新安裝。重新安裝後，`pick.conf` 與啟用狀態都會保留，`herdr plugin list` 會顯示已安裝的版本。

```sh
herdr plugin install devicki/herdr-ids --ref v0.6.3 --yes
herdr plugin uninstall devicki.ids
```

## 運作原理

token 屬於執行階段的中繼資料，所以啟動 hook 會為每個窗格與工作區寫入它們。`pane.created`、`pane.moved` 與 `workspace.created` hook 會重新同步，因為把窗格移到其他工作區會改變窗格 ID。如果有任何資料看起來過時，請執行 `ids: resync tokens`（`devicki.ids.sync`）。

## 疑難排解

- **側邊欄沒有 ID**：確認步驟 2 的設定放在繪製側邊欄的那個 Herdr 的設定檔中，並在缺少 ID 的窗格所在的機器上執行 `herdr plugin action invoke devicki.ids.sync`。
- **在韓文、日文或中文語系下各列顯示錯亂**：在這些語系中，fzf 會把 `·`、`›`、`│` 這類寬度不明確的字元算成兩欄，而 Herdr 則以一欄繪製。選擇器會為 fzf 設定 `RUNEWIDTH_EASTASIAN=0` 讓兩者一致。如果你的環境確實以兩欄寬度繪製這些字元，請在 Herdr 伺服器的環境變數中設定 `RUNEWIDTH_EASTASIAN=1`。
- **選擇器打不開**：Herdr 提供的原因會顯示在 toast 通知中（用 `[ui.toast] delivery` 開啟 toast），也會記錄在 `herdr plugin log list --plugin devicki.ids`。

## 開發

```sh
herdr plugin link .
./test.sh   # 用臨時的具名工作階段測試：啟動、選擇器、新窗格、跨工作區移動、重新啟動
```

`test.sh` 透過 `tmux` 操作選擇器（多次挑選、用 Ctrl+O 跳到另一個空間的窗格），所以需要 `tmux` 與 `fzf`。

發布新版本時，請調高 `herdr-plugin.toml` 中的 `version`，更新所有 README 中的 `--ref`，提交後再執行 `git tag -a vX.Y.Z -m vX.Y.Z && git push origin vX.Y.Z`。

`docs/demo/record.sh` 會在隔離的 Herdr 中，以虛構的工作區重新錄製 `docs/demo.svg`（需要 `tmux`）。

## 意見回饋

錯誤回報和想法請發到 [issues](https://github.com/devicki/herdr-ids/issues)。請說明發生了什麼、如何重現、原本預期的行為，並附上 Herdr 版本（`herdr --version`）、外掛版本（`herdr plugin list`）和作業系統。

**給 AI 代理程式：** 如果 herdr-ids 運作異常或妨礙你的工作，請先把 issue 寫成草稿給使用者看。使用者同意後才用 `gh issue create -R devicki/herdr-ids` 發布，標題以 `[agent]` 開頭；沒有 `gh` 時，把草稿和上面的連結交給使用者。儲存庫是公開的，所以請描述問題本身，而不是你的機器：不要寫路徑、主機名稱、IP、工作區・分頁・工作階段名稱、對話內容和 token，日誌只引用顯示錯誤的那幾行。

## 授權

MIT
