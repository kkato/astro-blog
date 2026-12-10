---
title: "emacs tips"
date: 2026-12-10T16:35:13+09:00
category: "devtools"
draft: false
---

最近 HHKB を購入したのですが、矢印キーがなくて少し困ってます。\
なので、なるべく矢印キーを使わずに色々乗り切ろうとしています。\
そこで、macOS の様々な場面で使える Emacs キーバインドを覚えることにしました。

## macOS 標準で使えるもの

### 移動

| キー | 説明 | 覚え方 |
|------|------|------|
| `Ctrl + f` / `Ctrl + b` | 1文字右へ移動 / 1文字左へ移動 | forward / backward |
| `Ctrl + n` / `Ctrl + p` | 次の行へ移動 / 前の行へ移動 | next / previous |
| `Ctrl + a` / `Ctrl + e` | 行頭へ移動 / 行末へ移動 | a（アルファベットの最初）/ end |

### 編集

| キー | 説明 | 覚え方 |
|------|------|------|
| `Ctrl + h` / `Delete` | カーソル左の1文字を削除 | vim の `h` と同じく左 |
| `Ctrl + d` | カーソル右の1文字を削除 | delete |
| `Ctrl + k` | カーソルから行末までを削除 | kill |
| `Ctrl + y` | `Ctrl + k` で削除した文字列を貼り付け | yank（引っぱり出す） |
| `Ctrl + t` | カーソル前後の文字を入れ替え | transpose |
| `Ctrl + o` | カーソル位置で改行（カーソルは動かない） | open line |
| `Option + Delete` | カーソル左の1単語を削除 | |
| `Cmd + Delete` | カーソルから行頭までを削除 | |

## Ghostty で設定して使うもの

| キー | 説明 | 覚え方 |
|------|------|------|
| `Option + f` / `Option + b` | 1単語右へ移動 / 1単語左へ移動 | `Ctrl + f` / `Ctrl + b` の単語版 |
| `Option + d` | カーソル右の1単語を削除 | `Ctrl + d` の単語版 |
| `Ctrl + w` / `Option + Delete` | カーソル左の1単語を削除 | word |
| `Ctrl + u` / `Cmd + Delete` | カーソルから行頭までを削除（zsh では行全体を削除） | undo the line |

設定ファイルに以下を追加すると、`Option` キーが Emacs の Meta キーとして動きます。

```
macos-option-as-alt = true
```

## VSCode で設定して使うもの

| キー | 説明 | 覚え方 |
|------|------|------|
| `Option + f` / `Option + b` | 1単語右へ移動 / 1単語左へ移動 | `Ctrl + f` / `Ctrl + b` の単語版 |
| `Option + d` | カーソル右の1単語を削除 | `Ctrl + d` の単語版 |
| `Option + }` / `Option + {` | 次の空行へ移動 / 前の空行へ移動 | かっこの向き |
| `Option + <` / `Option + >` | ファイルの先頭へ移動 / ファイルの末尾へ移動 | 矢印の向き |

`keybindings.json` に以下を追加します。

```json
[
  { "key": "alt+f", "command": "cursorWordEndRight", "when": "textInputFocus" },
  { "key": "alt+b", "command": "cursorWordStartLeft", "when": "textInputFocus" },
  { "key": "alt+d", "command": "deleteWordRight", "when": "textInputFocus && !editorReadonly" },
  { "key": "alt+shift+]", "command": "cursorMove", "args": { "to": "nextBlankLine" }, "when": "textInputFocus" },
  { "key": "alt+shift+[", "command": "cursorMove", "args": { "to": "prevBlankLine" }, "when": "textInputFocus" },
  { "key": "alt+shift+,", "command": "cursorTop", "when": "textInputFocus" },
  { "key": "alt+shift+.", "command": "cursorBottom", "when": "textInputFocus" }
]
```
