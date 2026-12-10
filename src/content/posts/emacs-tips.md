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

| キー | 説明 |
|------|------|
| `Ctrl + f` / `Ctrl + b` | 1文字右へ移動 / 1文字左へ移動 |
| `Ctrl + n` / `Ctrl + p` | 次の行へ移動 / 前の行へ移動 |
| `Ctrl + a` / `Ctrl + e` | 行頭へ移動 / 行末へ移動 |

### 編集

| キー | 説明 |
|------|------|
| `Ctrl + h` / `Delete` | カーソル左の1文字を削除 |
| `Ctrl + d` | カーソル右の1文字を削除 |
| `Ctrl + k` | カーソルから行末までを削除 |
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
| `Ctrl + w` / `Option + Delete` | カーソル左の1単語を削除 |
| `Ctrl + u` / `Cmd + Delete` | カーソルから行頭までを削除（zsh では行全体を削除） |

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
| `Option + <` / `Option + >` | ファイルの先頭へ移動 / ファイルの末尾へ移動 |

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

## 覚え方

| キー | 元の単語 |
|------|------|
| `Ctrl + f` / `Ctrl + b` | forward / backward |
| `Ctrl + n` / `Ctrl + p` | next / previous |
| `Ctrl + a` / `Ctrl + e` | a（アルファベットの最初）/ end |
| `Ctrl + h` | 決まった単語はない（vim の `h` と同じく左と覚える） |
| `Ctrl + d` | delete |
| `Ctrl + k` | kill |
| `Ctrl + y` | yank（`Ctrl + k` で消した文字列を引っぱり出す） |
| `Ctrl + t` | transpose |
| `Ctrl + o` | open line |
| `Ctrl + w` | word |
| `Ctrl + u` | 決まった単語はない（undo the line と覚える） |

`Option` を使うキーは、次のように覚えます。

- `Option + f` / `b` / `d` は、`Ctrl` と同じ動きを1単語ごとにします
- `Option + {` / `}` は、かっこの向きのとおり前の空行 / 次の空行へ移動します
- `Option + <` / `>` は、矢印の向きのとおりファイルの先頭 / 末尾へ移動します
