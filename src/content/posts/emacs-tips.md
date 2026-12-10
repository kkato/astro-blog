---
title: "Emacs tips"
date: 2026-12-10T16:35:13+09:00
category: "devtools"
draft: false
---

最近 HHKB を購入したのですが、矢印キーがなくて少し困ってます。\
なので、なるべく矢印キーを使わずに色々乗り切ろうとしています。\
そこで、macOS の様々な場面で使える Emacs キーバインドを覚えることにしました。

## macOS 標準で使えるもの

### 移動

| キー | 意味 | 説明 |
|------|------|------|
| `Ctrl + f` / `Ctrl + b` | forward / backward | 1文字右へ移動 / 1文字左へ移動 |
| `Ctrl + n` / `Ctrl + p` | next / previous | 次の行へ移動 / 前の行へ移動 |
| `Ctrl + a` / `Ctrl + e` | a（アルファベットの最初）/ end | 行頭へ移動 / 行末へ移動 |

### 編集

| キー | 意味 | 説明 |
|------|------|------|
| `Ctrl + h` / `Delete` | vim の `h` と同じく左 | カーソル左の1文字を削除 |
| `Ctrl + d` | delete | カーソル右の1文字を削除 |
| `Ctrl + k` | kill | カーソルから行末までを削除 |
| `Ctrl + y` | yank（引っぱり出す） | `Ctrl + k` で削除した文字列を貼り付け |
| `Ctrl + t` | transpose | カーソル前後の文字を入れ替え |
| `Ctrl + o` | open line | カーソル位置で改行（カーソルは動かない） |
| `Option + Delete` | | カーソル左の1単語を削除 |
| `Cmd + Delete` | | カーソルから行頭までを削除 |

## Option で単語ごとに動かす（Ghostty / VSCode）

`Ctrl` の代わりに `Option` を押すと、同じ動きが1単語ごとになります。

| キー | 意味 | 説明 |
|------|------|------|
| `Option + f` / `Option + b` | forward / backward | 1単語右へ移動 / 1単語左へ移動 |
| `Option + d` | delete | カーソル右の1単語を削除 |

## Ghostty で使うもの

| キー | 意味 | 説明 |
|------|------|------|
| `Ctrl + w` / `Option + Delete` | word | カーソル左の1単語を削除 |
| `Ctrl + u` / `Cmd + Delete` | undo the line | カーソルから行頭までを削除（zsh では行全体を削除） |

`Option + f` などを使うには、設定ファイルに以下を追加します。`Option` キーが Emacs の Meta キーとして動きます。

```
macos-option-as-alt = true
```

## VSCode で設定して使うもの

| キー | 意味 | 説明 |
|------|------|------|
| `Option + }` / `Option + {` | かっこの向き | 次の空行へ移動 / 前の空行へ移動 |
| `Option + <` / `Option + >` | 矢印の向き | ファイルの先頭へ移動 / ファイルの末尾へ移動 |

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
