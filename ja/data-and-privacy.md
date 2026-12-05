---
title: "あなたのデータ"
description: "Zenyth がコンピュータに保存するもの、何をどこへ送るか、MCP サーバーからツールを追加する方法。"
---

Zenyth のデータは、お使いのコンピュータのひとつのフォルダーにまとめて保存されます：

- Windows：`%LOCALAPPDATA%\Zenyth\`
- macOS：`~/Library/Application Support/Zenyth/`
- Linux：`~/.local/share/Zenyth/`

| ファイル | 内容 |
|---|---|
| `chats.json` とセッション | 会話と、選んだゲートウェイとモデル |
| `keys.json` | ゲートウェイごとの API キー（お使いのディスク上にのみ、プレーンテキストで保存） |
| `account.json` | このコンピュータでの Zenyth のログイン情報 |
| `SOUL.md` | Zenyth がどんな存在かを、あなたの言葉で（任意） |
| `USER.md`、`MEMORY.md` | あなたについて知っていることと、エージェント自身のメモ（いつでも編集可） |
| `mcp.json` | ツールを使ってよい MCP サーバー（任意） |
| `media/` | プロジェクトを開かずに作った画像、音声、動画 |

プロジェクトフォルダーを開いている場合、その中の `AGENTS.md` がプロジェクトの指示として読み込まれます。チャットの内容が送られるのは、選んだゲートウェイだけです。Zenyth ゲートウェイの場合、送り先は api.zenyth.sbs で、使用量ページのために各リクエストのモデルと費用が記録されます。[Zenyth Cloud](cloud.md) に送ったタスクは、Zenyth のサーバー上で、タスク自身が持っているものだけを使って実行されます。

## MCP サーバーのツール

ローカルコマンドとして動く MCP サーバーを、Claude Desktop や Cursor と同じ形式で `mcp.json` に記述します：

```sh
{
  "mcpServers": {
    "everything": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-everything"],
      "autoApprove": ["echo"]
    }
  }
}
```

サーバーが応答すると、そのツールが使えるようになります。ツールが `autoApprove` にない限り、呼び出しのたびに確認します。`"disabled": true` を付けると、そのサーバーは無効のままになります。
