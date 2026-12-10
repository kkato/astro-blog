---
title: "emacs tips"
date: 2026-12-10T16:35:13+09:00
category: "devtools"
draft: false
---

最近 HHKB を購入したのですが、矢印キーがなくて困っています。\
Vim も良いですが、モードの切り替えや VSCode 上でエミュレータを動かすぶん少し遅くなるのが気になります。\
そこで、macOS の標準テキスト入力でもそのまま使える Emacs キーバインドを覚えることにしました。

## macOS 標準で使えるもの

### 移動

| キー | 説明 |
|------|------|
| `Ctrl + f` / `Ctrl + b` | 1文字右へ移動 / 1文字左へ移動 |
| `Ctrl + n` / `Ctrl + p` | 次の行へ移動 / 前の行へ移動 |
| `Ctrl + a` / `Ctrl + e` | 行頭へ移動 / 行末へ移動 |

### 編集

| キー | 説明 |
|------|------|
| `Ctrl + h` | カーソル左の1文字を削除（Backspace） |
| `Ctrl + d` | カーソル右の1文字を削除（Delete） |
| `Ctrl + k` | カーソルから行末までを削除（カット） |
| `Ctrl + y` | `Ctrl + k` で削除した文字列を貼り付け |
| `Ctrl + t` | カーソル前後の文字を入れ替え |
| `Ctrl + o` | カーソル位置で改行（カーソルは動かない） |
| `Option + Delete` | カーソル左の1単語を削除 |
| `Cmd + Delete` | カーソルから行頭までを削除 |

## Ghostty で設定して使うもの

| キー | 説明 |
|------|------|
| `Option + f` / `Option + b` | 1単語右へ移動 / 1単語左へ移動 |
| `Option + d` | カーソル右の1単語を削除 |

設定ファイルに以下を追加すると、`Option` キーが Emacs の Meta キーとして動きます。

```
macos-option-as-alt = true
```

## VSCode で設定して使うもの

| キー | 説明 |
|------|------|
| `Option + f` / `Option + b` | 1単語右へ移動 / 1単語左へ移動 |
| `Option + d` | カーソル右の1単語を削除 |
| `Option + }` / `Option + {` | 次の空行へ移動 / 前の空行へ移動 |
| `Ctrl + v` / `Option + v` | 1ページ下へ移動 / 1ページ上へ移動 |
| `Option + <` / `Option + >` | ファイルの先頭へ移動 / ファイルの末尾へ移動 |

`keybindings.json` に以下を追加します。

```json
[
  { "key": "alt+f", "command": "cursorWordEndRight", "when": "textInputFocus" },
  { "key": "alt+b", "command": "cursorWordStartLeft", "when": "textInputFocus" },
  { "key": "alt+d", "command": "deleteWordRight", "when": "textInputFocus && !editorReadonly" },
  { "key": "alt+shift+]", "command": "cursorMove", "args": { "to": "nextBlankLine" }, "when": "textInputFocus" },
  { "key": "alt+shift+[", "command": "cursorMove", "args": { "to": "prevBlankLine" }, "when": "textInputFocus" },
  { "key": "ctrl+v", "command": "cursorPageDown", "when": "textInputFocus" },
  { "key": "alt+v", "command": "cursorPageUp", "when": "textInputFocus" },
  { "key": "alt+shift+,", "command": "cursorTop", "when": "textInputFocus" },
  { "key": "alt+shift+.", "command": "cursorBottom", "when": "textInputFocus" }
]
```
