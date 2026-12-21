# AIエージェントでGlyphaを動かす

[English](using-ai-agents.md) | 日本語

## はじめに

Claude CodeやCodexへ自然言語で依頼して、Glyphaを起動し表示を作成できます。エージェントは起動、コンテンツ作成、アップロード、確認を担当できます。このガイドは再利用可能なプロンプトで手順を説明します。手動起動と実装詳細は[README](../README.ja.md)と[設計文書](../design/README.ja.md)を参照してください。

コンテンツは1つのJSON（`content.json`）と任意のPNG/JPEGです。JSONはキャンバス寸法、シーン（背景と文字・画像の配置）、毎日の切り替え時刻を記述します。検証は厳密で、画面外の要素やフォントにない文字を理由付きで拒否します。エージェントは作成、送信、エラー読み取り、修正の反復を支援できます。

| エージェント | 提供元 | このガイドでの使い方 |
|---|---|---|
| Claude Code | Anthropic | 画像やデザイン資料を入力し、対話でコンテンツを制作 |
| Codex CLI | OpenAI | 対話セッション、または`codex exec`でタスクを送信 |

両者の流れは同じです。例はClaude Codeを使い、必要に応じてCodexの代替を示します。

## 1. 準備

エージェントと、Go・NodeまたはDockerによるGlyphaの実行環境が必要です。実行環境の準備は依頼できますが、エージェント自体は先にインストールします。

| 要件 | インストール | 備考 |
|---|---|---|
| Claude Code | `curl -fsSL https://claude.ai/install.sh \| bash`または`npm install -g @anthropic-ai/claude-code` | 初回の`claude`実行時にサインイン |
| Codex CLI | `npm install -g @openai/codex` | 初回の`codex`実行時にサインイン |
| Go 1.26以降とNode | 公式インストーラーやHomebrewなど | 推奨はNode 24。元ガイドはNode 22でのビルド成功を報告 |
| 代替としてDocker | Docker Desktop、またはCompose v2付きDocker Engine | ホストのGo・Nodeは不要。元ガイドはホスト手順を使用。Dockerはリポジトリの手順を参照 |

リポジトリを複製し、そのルートを作業ディレクトリとしてエージェントを起動します。

```sh
git clone https://github.com/kuny/glypha.git
cd glypha
claude        # Codexの場合はcodex
```

## 2. 起動を依頼する

次のように依頼します。権限設定により実行前の承認を求める場合があります。コマンドを確認して承認してください。

```text
README.ja.mdを読み、Dockerを使わずローカルでGlyphaを起動してください。
1. renderer/でnpm ciとnpm run buildを実行。
2. リポジトリルートでgo run ./cmd/glyphaをバックグラウンド実行。
3. curl http://localhost:8080/healthzが{"status":"ok"}を返すことを確認。
GoやNodeがなければインストール方法を提案してください。
```

起動後に[http://localhost:8080](http://localhost:8080)を開きます。公開前の`/display`は本文なしの`204`を返します。

Dockerなら[READMEの実行手順](../README.ja.md#ビルド済みアプリケーションを実行する)に従い、`docker compose up --build -d`を使うよう依頼します。

- サーバーは動き続けるため、バックグラウンド実行を明示します。そうしないとエージェントが終了を待つ場合があります。別端末で自分で`go run ./cmd/glypha`を実行しても構いません。
- ホストでは再起動後も残る`data/glypha.db`、Dockerでは永続ボリュームに保存します。
- サンドボックスやネットワーク制限で`npm ci`やGo依存関係の取得が止まる場合、権限の仕組みで対象操作を承認するか、自分で実行します。

## 3. コンテンツを作る

希望する表示を説明し、JSON作成、アップロード、検証エラー修正を依頼します。実際の規則に従えるよう形式文書を指定します。

### 手順

1. 画像を使うなら、`content/cafe/`などリポジトリ内の作業場所にPNG/JPEGを置きます。アニメーションPNG、GIF、WebPは未対応です。
2. 次のように依頼します。
3. エージェントが`content.json`を書き、`curl`で送信し、拒否されたらエラーを読んで修正します。
4. [http://localhost:8080](http://localhost:8080)で確認します。

```text
Glypha用コンテンツを作成して公開してください。
design/content-and-scheduling.ja.mdとexamples/daily/content.jsonを読み、
形式の規則に従ってください。

要件：
- カフェの店頭看板、1920x1080、日本時間（+09:00）。
- 10:00から19:00は「いらっしゃいませ」と本日のおすすめを表示し、
  右上にcontent/cafe/logo.pngを配置。
- 時間外は「本日の営業は終了しました」を中央揃えで表示。
- 落ち着いた濃緑とクリーム色を使用。

content/cafe/content.jsonに保存し、README.ja.mdのcurl例でPUT /contentへ送信。
422の場合は各issueのpathとcodeを調べ、修正して200になるまで再試行。
最後にGET /displayで現在選択されているシーンを教えてください。
```

### JSONの例

日本語フォントへの対応を示す表示例です。元ガイドは、このJSONと400×400のPNGが`200`で受理され、日本語を正常表示したと報告しています。

```json
{"format":1,"canvas":{"width":1920,"height":1080},
 "schedule":{"utcOffset":"+09:00","defaultScene":"closed",
   "daily":[{"at":"10:00:00","scene":"open"},{"at":"19:00:00","scene":"closed"}]},
 "scenes":{
  "open":{"background":{"color":"#1E3A2F"},"elements":[
    {"type":"text","x":120,"y":120,"width":1200,"height":200,"text":"いらっしゃいませ","fontSize":120,"color":"#FFFFFF","align":"left"},
    {"type":"text","x":120,"y":400,"width":1200,"height":300,"text":"本日のおすすめ\n季節のブレンド 480円","fontSize":80,"color":"#F5E6C8","align":"left"},
    {"type":"image","x":1400,"y":120,"width":400,"height":400,"asset":"logo.png","fit":"contain"}]},
  "closed":{"background":{"color":"#182028"},"elements":[
    {"type":"text","x":120,"y":120,"width":1680,"height":200,"text":"本日の営業は終了しました","fontSize":100,"color":"#FFFFFF","align":"center"}]}}}
```

画像ファイル名を`asset`と一致させて送信します。

```sh
cd content/cafe
curl --fail-with-body -X PUT http://localhost:8080/content \
  -F 'content=@content.json;type=application/json' \
  -F 'assets=@logo.png'
```

### プロンプトに含めるとよい規則

文書に記載済みですが、繰り返し伝えることで検証エラーを減らせます。

| 規則 | 詳細 |
|---|---|
| 自動折り返しなし | 収まらない文字は拒否。明示的に`\n`を入れる。行高は文字サイズの1.2倍 |
| 矩形はキャンバス内 | `x`、`y`、`width`、`height`は整数で、はみ出さない |
| 色 | 不透明な`#RRGGBB`のみ |
| フォント | Noto Sans JP Regularのみ。未収録の絵文字などは拒否 |
| 画像 | 静止PNG/JPEGのみ。JSONから参照されない画像も拒否 |
| スケジュール | `HH:MM:SS`。午前0時は`defaultScene`を使う。曜日・祝日は未対応 |
| 置き換え | 毎回パッケージ全体を置き換える。拒否時は以前の内容を保持 |

## 4. 確認と繰り返し更新を楽にする

### 任意のシーンをすぐ確認する

現在時刻に選択されるシーンを表示します。別シーンを見るには、そのシーンを`defaultScene`にし`daily`を空にした一時コピーの公開を依頼します。全体を置き換えるため、確認後は本来のスケジュールを復元します。

```text
プレビュー用にopenシーンを常時表示するコピーを/tmpに作り、必要な画像と公開してください。
私が「OK」と言ったら、content/cafe/content.jsonと画像を再公開してください。
```

ブラウザーツールのあるエージェントには、1920×1080で開き、スクリーンショットを撮り、配置・余白・色を確認するよう依頼できます。Playwrightなどのブラウザー自動操作機能が必要です。任意のテストランナーとMCPのmacOS・WSL設定は[Playwrightセットアップ](playwright-setup.ja.md)を参照してください。

### 規則の繰り返しを省く

Claude Codeの`CLAUDE.md`、Codexの`AGENTS.md`などに継続的なコンテキストを置けます。既存ファイルがあれば、無関係な指示を置き換えず統合します。

```markdown
# Glyphaコンテンツ制作規則

- 起動：renderer/でnpm ciとnpm run buildを実行後、ルートでgo run ./cmd/glyphaをバックグラウンド実行。
- 形式：design/content-and-scheduling.ja.mdに従い、examples/daily/content.jsonを参考にする。
- content/<name>/content.jsonと画像を同じディレクトリに置く。
- 1920x1080、utcOffset +09:00を使う。
- curl --fail-with-body -X PUT http://localhost:8080/content -F 'content=@content.json;type=application/json' -F 'assets=@<image>'で公開。
- 422では各issueのpathとcodeを調べ、修正して200まで再試行。
- 絵文字を避け、文字枠に余白を残し、明示的な\nで改行。
- 制作タスクでGoやレンダラーのソースを変更しない。
```

これがあれば「明日向けに秋のおすすめ版を用意して」のように短く依頼できます。ただしGlyphaは毎日繰り返すスケジュールだけに対応し、一度限りの将来公開を対応機能として扱ってはいけません。

### 非対話で1件実行する

定型更新はコマンドラインからも依頼できます。編集・実行権限の承認が必要な場合はあります。

```sh
claude -p "content/cafeのおすすめを『栗のモンブラン 620円』に変更して公開してください。"
codex exec "content/cafeのおすすめを『栗のモンブラン 620円』に変更して公開してください。"
```

## 5. トラブル対応と運用上の注意

検証で拒否されると`422`と問題のパス・コードが返ります。たとえば`{"path":"/scenes/open/elements/0/text","code":"invalid_text_layout"}`は、`open`の最初の文字要素が収まらないなどのレイアウト不正です。エラーをエージェントに渡して調査・修正します。

| 症状 | よくある原因 | 対応 |
|---|---|---|
| `invalid_text_layout` | 文字が大きい、枠が小さい | 枠を広げるか`fontSize`を下げる。高さは少なくとも行数×サイズ×1.2とし、実際のグリフ境界にも余裕を持たせる |
| `missing_asset` | ファイル名不一致や送信漏れ | `-F 'assets=@filename'`を追加し名前を合わせる |
| 未対応文字 | フォントにない絵文字・記号 | 別文字や画像にする |
| 予定時刻に切り替わらない | `utcOffset`の誤り | 日本は`+09:00`を確認 |
| 公開内容が出ない | まだ公開成功していない | `curl -i http://localhost:8080/display`の`204`は公開パッケージなし |
| curlが接続できない | サーバー停止 | `/healthz`の確認と必要なら起動を依頼 |

稼働中の看板へ公開する前に送信先URLを確認します。受理されると現行パッケージが変わり、レンダラーは次の取得・準備成功後に採用します。

制作にGoやレンダラーの変更は不要です。アプリコードを変更し始めたら制作タスクへ戻します。話題変更時には新しい会話も有用です。

### 検証範囲

元ガイドはDockerなしのホスト起動と日本語JSON例のテストを報告していますが、実際のClaude Code・Codexとの対話を検証したとは報告していません。これらは原資料の観測として残したもので、翻訳時に新しく検証した結果ではありません。プロジェクト自身の完了項目と延期事項は[実装状況](../RELEASE_STATUS.ja.md)を参照してください。
