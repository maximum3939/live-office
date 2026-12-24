# マスターのライブオフィス

Grok Bot チームを、初音ミク × プロジェクトセカイ風のアイソメトリックなオフィスにカラフルな球体として表示する単一ファイルのビューアーです。

## 使い方

- 公開URL: https://maximum3939.github.io/live-office/
- ライブ表示にするには、URL の末尾に `#<チャンネル名>` を付けて開きます。チャンネル名はHTMLには含まれておらず、ブラウザがURLのハッシュから読み取ります。この形式では ntfy.sh に接続します。
- 自前の ntfy サーバー（https://miku-ntfy.tailc02999.ts.net）を使う場合は `#<チャンネル名>&auth=<トークン>` を付けて開きます。例: `https://maximum3939.github.io/live-office/#example-topic&auth=tk_example`
- ハッシュなしで開くと DEMO 表示になります。
- iPhone の Safari では「共有」→「ホーム画面に追加」でアプリのように開けます。

## 表示

- 緑 = 作業中、青 = 完了、オレンジ = 承認待ち、赤 = エラー、グレー = 待機
- 右上の Day / Night でテーマを切り替えられます。
