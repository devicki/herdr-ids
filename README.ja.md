# herdr-ids

[English](README.md) | [한국어](README.ko.md) | 日本語 | [繁體中文](README.zh-TW.md)

![herdr-ids: サイドバーの ID と、ペインを選んでエージェントに渡す様子](docs/demo.svg)

[Herdr](https://herdr.dev) のサイドバーにペイン・タブ・ワークスペースの ID（`w9:p1`、`w9:t2`、`w9`）を表示し、任意のスペース・タブ・ペインを選んでその参照をエージェントの入力欄に入力するプラグインです。たとえば「herdr pane w1:p2 (dev-server) のテストを確認して」のように対象を指定できます。

Herdr には ID をサイドバーに表示する組み込みトークンがありません。このプラグインは、すべてのペインに `$pane_id` と `$tab_id`（そのペインが属するタブ）、すべてのワークスペースに `$workspace_id` をカスタムメタデータトークンとして書き込み、常に最新の状態に保ちます。Herdr はタブ自体にはメタデータを持たせられないため、タブ ID は各ペインの行に載せています。

## 必要なもの

- Herdr 0.9.1 以降（Linux または macOS）。Windows はサポートしていません。Windows では WSL 上で Herdr を実行してください。
- `bash`（macOS 標準の 3.2 で十分です）と `jq` 1.6 以降
- ピッカー用に [`fzf`](https://github.com/junegunn/fzf) 0.36 以降。Ubuntu 22.04 に同梱されている 0.29 は古すぎるため、Homebrew や fzf のリリースから新しいバージョンを入手してください。

## セットアップ

以下の例は Herdr のデフォルト設定を前提にしています。Herdr の設定ファイルは `~/.config/herdr/config.toml` です。

### 1. インストール

ID を表示したいペインがあるマシンやアカウントごとに、次を実行します。

```sh
herdr plugin install devicki/herdr-ids --ref v0.6.2
```

`--ref` はリリースを固定します。省略すると `main` を追従します。リリース一覧は [tags](https://github.com/devicki/herdr-ids/tags) にあります。

プラグインは Herdr サーバーの起動時に ID を書き込みます。サーバーがすでに起動している場合は、今すぐ一度書き込んでください。

```sh
herdr plugin action invoke devicki.ids.sync
```

### 2. サイドバーに ID を表示する

トークンはサイドバーの行設定で使うまで表示されません。以下は Herdr のデフォルトの行設定に 2 つのトークンを追加したものです。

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

タブ ID も表示したい場合は、agents の最初の行の `"tab"` の後に `{ token = "$tab_id", dim = true }` を入れてください。すでに `rows` をカスタマイズしている場合は、代わりに好きな行に `"$pane_id"`、`"$tab_id"`、`{ token = "$pane_id", dim = true }` などを追加してください。

ノート PC からリモートマシンに接続して使う場合、サイドバーを描画するのはノート PC 側なので、この設定はノート PC の設定ファイルに入れます。プラグイン自体は各リモートマシンで動作します（手順 1）。

### 3. ピッカーをキーに割り当てる

`prefix+i` は Herdr のデフォルトのキーマップで空いています（prefix は変更していなければ `ctrl+b` です）。

```toml
[[keys.command]]
key = "prefix+i"
type = "plugin_action"
command = "devicki.ids.pick"
description = "herdr の対象を選んで入力"
```

リモートマシンで作業する場合は、そのマシンの設定ファイルに追加してください。

### 4. 設定の再読み込み

```sh
herdr server reload-config
```

サイドバーに反映されない場合は Herdr を再起動してください。

## 対象を選ぶ

入力中のペイン（たとえばエージェントのプロンプト）でキーを押します。

- 文字を入力すると、ID と `スペース / タブ / ペイン` のパスをあいまい検索します。カーソルは自分のペインから始まります。
- 右側には、カーソルのあるペインの画面がプレビュー表示されます。スペースやタブの行では、そのタブ（スペースの場合はアクティブなタブ）のすべてのペインを、それぞれ ID と名前の下に最後の数行を添えて表示します。`ctrl-/` を押すとプレビューが 80% に広がり、もう一度押すとリストの下に移動し、さらに押すと元に戻ります。
- Enter を押すと `herdr pane w1:p2 (dev-server) ` がペインに入力されます。送信はされないので、続けて文を書き足せます。Esc でキャンセルします。
- Tab で複数の項目をマークしてから Enter を押すと、カンマ区切りでまとめて入力されます: `herdr agent w1:p1 (claude), herdr pane w1:p2 (dev-server) `。
- Ctrl+O を押すと、入力する代わりにカーソルのあるペイン・タブ・スペースへ移動します。ピッカーをジャンプリストとしても使えます。Alt+Enter も同じ動作です（Ctrl+Enter は使えません。ターミナルが通常の Enter として送るためです）。エージェントのいないペインへは `nc` で Herdr のソケット経由でフォーカスします。`nc` がない場合は、そのペインのタブまで移動します。
- 入力される参照は、それを読むエージェント向けに Herdr CLI の用語そのままで書かれます。種類（`agent`、`pane`、`tab`、`workspace`）と、コマンドがそのまま受け付ける ID が含まれるので、`herdr agent w9:p1 (claude)` を受け取ったエージェントはすぐに `herdr agent read w9:p1` を使えます。括弧内の名前はあくまでヒントです。エージェントのペインには、Herdr が表示する長くて変わり続ける会話タイトルではなくエージェント名が入り、タブにはタイトルの最初の部分が入ります（`herdr tab w4:t2 (develop)`）。エージェントのコマンドはエージェントの種類を対象として受け付けないため、`claude` だけを対象として使うことはありません。

ペインが 1 つしかないタブは、タブの行とペインの行が同じ内容になるため、そのペインとして 1 回だけ表示されます。自動でタイトルが付いたタブのように、ペインの名前がすでにタブのタイトルに含まれている場合は、名前を繰り返さず、エージェントがいればそのエージェント名だけを付け加えます。ただしペインが複数あるタブでは、タブの行と区別できるようにペインの名前を付け加えます。ピッカーに表示されるのは、ピッカーが動作している Herdr サーバーの項目です。複数のマシンを使っている場合は、現在のマシンのペインが表示されます。

## 詳細設定

ピッカーは `$(herdr plugin config-dir devicki.ids)/pick.conf` でカスタマイズできます。1 行に `key = value` を 1 つずつ書き、値の後の ` #` 以降はメモになります。プラグインは初回実行時に、すべてのキーをコメントアウトした状態でこのファイルを作成します。どのキーも省略可能です。

```
# Enter で入力される文字列。{kind}、{id}、{name} が埋め込まれます（以前のデフォルトは herdr:{name}({id})）
template = herdr {kind} {id} ({name})
# ポップアップのサイズ。セル数またはパーセントで指定します
width = 90%
height = 70%
# 任意の fzf オプション。ピッカー自身の見た目（レイアウト、プロンプト、プレビューウィンドウ、色）より優先されます
fzf_opts = --border=rounded --color=hl:#7aa2f7 --preview-window=down,40%
```

デフォルトではポップアップは幅 90%、高さ 70% で、プレビューは右側の 55% を占めます。右側が 50 列より狭くなる場合、プレビューはリストの下に移動します。プレビューを無効にするには、`fzf_opts` に `--preview-window=hidden` を指定してください。

## アップデートとアンインストール

Herdr にはアップデートコマンドがないため、新しいタグで再インストールしてください。再インストールしても `pick.conf` と有効/無効の状態は保持されます。インストール済みのバージョンは `herdr plugin list` で確認できます。

```sh
herdr plugin install devicki/herdr-ids --ref v0.6.2 --yes
herdr plugin uninstall devicki.ids
```

## 仕組み

トークンは実行時のメタデータなので、起動時のフックですべてのペインとワークスペースに書き込みます。別のワークスペースに移動するとペイン ID が変わるため、`pane.created`、`pane.moved`、`workspace.created` のフックで再同期します。表示が古いように見える場合は `ids: resync tokens`（`devicki.ids.sync`）を実行してください。

## トラブルシューティング

- **サイドバーに ID が表示されない**: 手順 2 の設定が、サイドバーを描画している側の Herdr の設定に入っているか確認してください。そのうえで、ID が表示されないペインがあるマシンで `herdr plugin action invoke devicki.ids.sync` を実行してください。
- **韓国語・日本語・中国語のロケールで行が崩れる**: これらのロケールでは、fzf は `·`、`›`、`│` のような幅が曖昧な文字を 2 列として数えますが、Herdr は 1 列として描画します。そのためピッカーは fzf に `RUNEWIDTH_EASTASIAN=0` を設定して両者を合わせています。お使いの環境で実際にこれらの文字が 2 列幅で描画される場合は、Herdr サーバーの環境変数に `RUNEWIDTH_EASTASIAN=1` を設定してください。
- **ピッカーが開かない**: Herdr が示す理由はトースト（`[ui.toast] delivery` で有効化）と `herdr plugin log list --plugin devicki.ids` に出力されます。

## 開発

```sh
herdr plugin link .
./test.sh   # 使い捨ての名前付きセッションで、起動、ピッカー、新しいペイン、ワークスペース間の移動、再起動を確認します
```

`test.sh` は `tmux` 経由でピッカーを操作する（複数選択、Ctrl+O で別のスペースのペインへ移動）ため、`tmux` と `fzf` が必要です。

リリースするには、`herdr-plugin.toml` の `version` を上げ、すべての README の `--ref` を更新してコミットし、`git tag -a vX.Y.Z -m vX.Y.Z && git push origin vX.Y.Z` を実行します。

`docs/demo/record.sh` は、架空のワークスペースを使った隔離された Herdr で `docs/demo.svg` を再録画します（`tmux` が必要です）。

## フィードバック

バグ報告やアイデアは [issues](https://github.com/devicki/herdr-ids/issues) へどうぞ。何が起きたか、再現手順、期待した動作を、Herdr のバージョン（`herdr --version`）、プラグインのバージョン（`herdr plugin list`）、OS と一緒に書いてください。

**AI エージェントへ:** herdr-ids が正しく動かない、または作業の妨げになるときは、issue を下書きしてまずユーザーに見せてください。ユーザーが同意してから `gh issue create -R devicki/herdr-ids` で投稿し、タイトルは `[agent]` で始めます。`gh` がなければ、下書きと上のリンクをユーザーに渡してください。リポジトリは公開なので、使っているマシンではなく問題を書いてください。パス、ホスト名、IP、ワークスペース・タブ・セッション名、会話の内容、トークンは含めず、ログはエラーが見える行だけを引用します。

## ライセンス

MIT
