# Glypha

[English](README.md) | 日本語

> 「私の日差しを遮らないでくれ。」\
> — ディオゲネス

最後に正常に表示できたシーンを保持することを中心に据えた、小さなデジタルサイネージシステムです。
サーバーはGo、ブラウザーレンダラーはPixiJS 8とTypeScriptで実装しています。

まずは[Glyphaツアー](docs/tour.ja.md)で、テキスト、画像、毎日のスケジュール、公開方法、現在のフォーマットの制約を確認してください。

## AIにサイネージを壊させてみる

![破壊テスト：契約に反する5種類の更新を拒否して天気予報を表示し続け、その後の正しい更新は受け付ける](docs/demo/glypha-radical-test-ja.gif)

画面外へのタートル坊やの配置、不正なJSON、巨大なテキストの大量投入、PNGを装ったGIFデータ、画面外にはみ出す更新の50連続送信。これら5種類の過激な更新をすべて拒否し、最後に正常に表示できたシーンを維持します。その後の正しい更新はすぐに受け付けます。契約に反する更新は画面に届かない。それがGlyphaの設計の中心にある契約です。

## 現在の実装

コンテンツの受け付けから表示までの最初の実装が完成しています。

- 厳密なmultipart/JSON検証とPNG/JPEGアセット検証。
- Noto Sans JP Regular（400）のグリフ検証とシーンASTのコンパイル。
- SQLiteによる原子的な公開、時計の巻き戻りに対応した永続的な日次スケジューリング。
- 自己完結した表示エンベロープ、SHA-256アセットハッシュ、条件付きETag。
- PixiJSによる候補シーンの準備、キャンバス全体の置き換え、失敗時の最後の正常なシーンの保持。
- 永続コンテンツ用ボリュームを分離したDocker本番環境と開発環境。

最初のパッケージが受理されるまで、`GET /display`は`204`を返します。日次スケジュールのサンプルをアップロードします。

```sh
curl --fail-with-body -X PUT http://localhost:8080/content \
  -F 'content=@examples/daily/content.json;type=application/json'
```

パッケージに指定された固定UTCオフセットと毎日の時刻に従ってシーンを選択します。参照画像がある場合は`-F 'assets=@path/to/image.png'`を繰り返し指定します。アップロードは現在のパッケージ全体を置き換えます。不正なアップロードでは以前のパッケージを保持します。[プロトコル](design/http-and-rendering.ja.md)を参照してください。

## ビルド済みアプリケーションを実行する

前提条件は、Linuxコンテナーを実行するDocker Engine/DesktopとCompose v2です。ホストへのGoやNodeのインストールは不要です。

```sh
docker compose up --build -d
```

[http://localhost:8080](http://localhost:8080)を開きます。Goサーバーがビルド済みレンダラーとAPIの両方を提供します。
描画はブラウザーが行います。コンテナーはグラフィカルデスクトップを実行せず、GPUへの直接アクセスも必要としません。
WebGL/WebGPUに対応した新しいブラウザーを想定しています。グラフィックスの初期化に失敗した場合は、HTML版の組み込みシーン（Builtin）が表示されたままになります。

```sh
curl -i http://localhost:8080/healthz
curl -i http://localhost:8080/display
docker compose ps
docker compose logs -f
```

ストレージが利用可能な場合、ヘルスチェックは`200`と`{"status":"ok"}`を返します。ランタイムは非rootユーザーで動作し、ルートファイルシステムは読み取り専用です。書き込み可能な`/data`ボリュームにSQLiteの状態を保存します。コミットに失敗すると状態の提供を停止し、サーバーの再起動が必要になります。

どちらのモードもホストの8080番ポートを使うため、開発環境を起動する前に停止します。

```sh
docker compose down
```

## Dockerで開発する

```sh
docker compose -p glypha-dev -f compose.dev.yml up --build -d
```

[http://localhost:5173](http://localhost:5173)を開きます。Viteが`/display`、`/content`、`/healthz`をGoコンテナーへ転送します。
ブラウザーのリクエストは同一オリジンに保たれるため、制限の緩いCORS設定は不要です。

レンダラーのソース変更はViteが再読み込みします。Goのソースはバインドマウントされているため、変更後はGoサービスを再起動します。

```sh
docker compose -p glypha-dev -f compose.dev.yml restart server
```

レンダラーのLinux用依存関係は名前付きボリュームに置き、ホストの依存関係との競合を防ぎます。
起動時に`npm ci`を実行してロックファイルと同期します。依存関係を変更したら`renderer/package-lock.json`を更新し、レンダラーを再起動してください。

```sh
docker compose -p glypha-dev -f compose.dev.yml down
```

開発用キャッシュ、依存関係、サーバーコンテンツはボリュームに残ります。停止コマンドでは削除しません。本番用と開発用のコンテンツボリュームは別です。
Composeはループバックにのみポートを公開します。ポート転送が機能するように、コンテナー内部では全インターフェースで待ち受けます。

## チェック

アプリケーションイメージのビルド時に、Goのコンパイラー、コンテンツ、スケジュール、永続化、ハンドラーのテストを実行します。レンダラーのビルドではTypeScriptの型チェックを行います。
ホストにランタイムをインストールせず、明示的にチェックするには次を実行します。

```sh
docker compose -p glypha-dev -f compose.dev.yml run --rm --no-deps server go test ./...
docker compose -p glypha-dev -f compose.dev.yml run --rm --no-deps renderer sh -c 'npm ci && npm run build'
```

Dockerfileや依存関係のマニフェストを変更した後は、対象イメージを再ビルドしてからチェックしてください。
スケジューラーのテストは、負のUnix秒、境界時刻、時計の巻き戻りを含め、追いつき処理の検索結果を独立した発生時刻の列挙と比較します。コンテンツのテストは、不正なJSON、参照の欠落、PNG/JPEGデコード、アニメーションの拒否、リソース上限を確認します。
永続化テストでは、公開・消費処理の12か所の境界で子プロセスを強制終了し、SQLiteを開き直して完全な状態と画像スナップショットを確認します。公開とスケジュール更新の両方でコミットエラーを検証します。一時データベースを使用するため、稼働中のサービスのコンテンツには触れません。
HTTP統合テストでは、決定的な境界でレスポンスの書き込みとリクエストの読み込みを一時停止します。同時受け付け数の上限、低速転送中の公開、置き換えをまたいだ画像スナップショットの整合性、中断アップロードからの復旧、条件付き`304`レスポンス前のスケジュール永続化を確認します。並行処理のチェックは次で実行します。

```sh
docker compose -p glypha-dev -f compose.dev.yml exec -T server go test -race ./...
```

ブラウザーの障害チェックは、開発環境の実際のPixiJSレンダラーで実行します。[レンダラーのチェック](http://localhost:5173/tests/)を開き、**Run checks**を選択してください。全25件が成功するはずです。独立したフィクスチャのレスポンスを使い、サーバーコンテンツのアップロードや変更は行いません。最後のテストフレームは目視確認用に残ります。このページは本番ビルドに含まれません。

任意のブラウザー自動操作とスクリーンショットについては、[macOSとWindows WSLでのPlaywrightセットアップ](docs/playwright-setup.ja.md)を参照してください。独立したテストパッケージとAIエージェント用ブラウザー設定を説明しています。既定ではインストールも有効化もされません。

チェックの対象は、失敗レスポンス、不正なペイロード・画像、フォント・レイアウト・描画の失敗、置き換えの失敗、キャンセル、直列ポーリング、ETagの所有、再試行のバックオフ、復旧、繰り返しのリソース破棄です。型チェックにはテストソースも含みますが、`npm run build`はブラウザーチェックを実行しません。

ホストで作業する場合はGo 1.26以降とNode 24を使用します。

```sh
go test ./...
cd renderer
npm ci
npm run build
```

その後、リポジトリルートで`go run ./cmd/glypha`を実行します。サーバーの既定値は`127.0.0.1:8080`と`renderer/dist`です。
ホストでViteを使う場合は、サーバーと並行して`renderer/`で`npm run dev`を実行します。

## 設定

| 変数 | ホストの既定値 | コンテナー内の値 |
|---|---|---|
| `GLYPHA_ADDR` | `127.0.0.1:8080` | `:8080` |
| `GLYPHA_WEB_DIR` | `renderer/dist` | ランタイムイメージでは`/web` |
| `GLYPHA_DB_PATH` | `data/glypha.db` | `/data/glypha.db` |
| `GLYPHA_FONT_PATH` | `renderer/public/fonts/noto-sans-jp/NotoSansJP.ttf` | ランタイムでは`/web/fonts/noto-sans-jp/NotoSansJP.ttf` |
| `GLYPHA_API_URL` | `http://127.0.0.1:8080` | Vite開発環境では`http://server:8080` |

イメージのヘルスチェックコマンドは内部ポート8080を対象にします。内部ポートを変更する場合は、ヘルスチェックも更新してください。
`GLYPHA_API_URL`はViteプロキシの設定であり、ブラウザーコードへ埋め込むURLではありません。

依存関係は`renderer/package.json`とロックファイルで固定しています。DockerビルドはGo 1.27.1とNode 24のDebian系イメージを使います。ベースイメージの更新は、意図的に再ビルドして行います。
Builtinはローカルに同梱したNoto Sans JPのRegular（400）を使います。PixiJSはフォントの読み込みを待ってからテキストを計測・描画します。フォントの読み込みに失敗してもHTMLの起動シーンは表示可能です。フォントのバイト列、バージョン、選択したバリエーション、チェックサム、ライセンスは[フォントの出典](renderer/public/fonts/noto-sans-jp/PROVENANCE.ja.txt)に記録しています。コンパイラーはフォントのチェックサム、グリフの収録範囲、シェーピング後のインク境界を検証します。ブラウザーも表示前に実際のインク境界を確認しますが、ラスタライズの違いによって候補を拒否する場合があります。
エラーはサーバーまたはブラウザーのコンソールに記録し、表示中のシーンを置き換えることはありません。

## 運用と完了範囲

Claude CodeやCodexで起動、コンテンツ作成、アップロード、検証エラーの調査を行うプロンプト例は、[AIエージェントでGlyphaを動かす](docs/using-ai-agents.ja.md)を参照してください。

起動、更新、ヘルスチェックからの復旧、オフラインバックアップ、復元は[運用](ops/README.ja.md)を参照してください。[初期実装の状況](RELEASE_STATUS.ja.md)では、完了済みのソフトウェアチェックと延期した実機試験を区別しています。CIの導入は延期しており、GitHub Actionsワークフローは有効にしていません。記載されたDocker、ブラウザー、Alloyのチェックをローカルで実行してください。

## 設計とモデル

- [コンセプト](Concept.ja.md)
- [開発手法](DevelopmentMethod.ja.md)
- [合意済みの振る舞いの決定](DesignDecisions.ja.md)
- [実装設計](design/README.ja.md)
- [Alloyモデルと検証](model/README.ja.md)

描画バックエンドにはブラウザーベースのPixiJSを、フォントにはNoto Sans JP Regular（400）を選定済みです。対象機器でのメモリー・性能試験と、より広範なブラウザー障害注入の検証は今後の課題です。

## 関連記事

Glyphaの設計の背景を書いた記事です。

- [デジタルサイネージ「Glypha」記事まとめ](https://qiita.com/atelier-kame/items/da316efb62fecf87b987)
- [AIエージェント向けAPIを設計して分かった「自由にさせるための制約」](https://qiita.com/atelier-kame/items/b0c6262a46be8ef416e1)
- [Codex × MCP × Glypha：AIにデジタルサイネージを運用させてみた](https://qiita.com/atelier-kame/items/c11ade2fa797ae68cb9a)
- [AIに制約を守らせるのではなく、制約を破れない道具を与える](https://qiita.com/atelier-kame/items/08b433f8e44828f5da04)

## ライセンス

Glyphaは[MITライセンス](LICENSE.ja.md)で提供します。
同梱のNoto Sans JPフォントには引き続き[SIL Open Font License 1.1](renderer/public/fonts/noto-sans-jp/OFL.ja.md)が適用されます。サードパーティー依存関係にはそれぞれのライセンスが適用されます。リンク先の日本語版は参考訳です。
