# Amethyst と Karabiner-Elements の設定

macOS でウインドウの整列を切り替える設定です。表の Control はキーボードに印字されたキーを指します。

| キー操作 | 動作 |
| --- | --- |
| Shift + Control + Page Down | 次のレイアウトに切り替え、整列を再開します。 |
| Shift + Control + Page Up | 現在の配置を保ったまま、自動整列を止めます。 |

レイアウトは Tall → Wide → BSP → Column の順に切り替わります。

## 設定を使う前に

両アプリの設定をバックアップしてください。

- [karabiner.json](karabiner.json) はプロファイル全体を含みます。既存の設定を残す場合は、先頭の Amethyst 用ルールだけを取り込んでください。このルールは Command + Shift を受け取ります。物理キーの Control で操作するには、同梱の Control と Command を入れ替えるルールも必要です。左右の Option を単独で押すと、それぞれ英数とかなに切り替わるルールも含みます。機器別の設定は各自の環境に合わせてください。
- [amethyst.plist](amethyst.plist) は Amethyst 0.25.1 用の設定です。既存の環境設定の一部だけを収録しています。手動で設定する場合は、Layouts を上記の順に並べ、Shortcuts で次の3つを割り当ててください。

| Amethyst の操作 | キー |
| --- | --- |
| 次のレイアウト | Shift + Command + F16 |
| 自動整列の再開 | Shift + Command + F17 |
| 自動整列の停止 | Shift + Command + F18 |
