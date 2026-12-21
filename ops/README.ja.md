# 運用

[English](README.md) | 日本語

この手順書は、ローカルのGoサーバー1つ、SQLiteボリューム1つ、ブラウザー表示を対象にします。コマンドはリポジトリルートで実行します。Docker Engine/DesktopとCompose v2が必要です。ブラウザーは閲覧用機器で実行します。

## 起動と停止

開発と本番は8080番ポートを共用するため、本番の前に開発を停止します。

```sh
docker compose -p glypha-dev -f compose.dev.yml down
docker compose up --build -d --wait
curl --fail http://localhost:8080/healthz
```

表示ブラウザーで`http://localhost:8080`を開き、READMEの`curl`例で公開します。初回公開前の`GET /display`は`204`を返し、ブラウザーはBuiltinを表示します。

本番は`restart: unless-stopped`を使います。明示的に停止していなければ、コンテナー終了後やエンジン再起動後にDockerが再起動します。Docker Desktop/Engine自体のホスト起動は必要です。ブラウザーの起動、キオスク、ホストのスリープ、物理表示設定は機器固有の作業で、実機試験とともに延期しています。異常判定でも動作中のコンテナーは、この方針だけでは自動再起動しません。

```sh
docker compose ps
docker compose logs --tail=100 glypha
docker compose stop glypha
docker compose start --wait glypha
```

`docker compose down`はコンテナーを削除しますがコンテンツボリュームは残します。保持する場合は`-v`を付けないでください。別プロジェクトで空のDBに見えることを避けるため、Composeプロジェクト名とリポジトリ位置を固定するか、常に同じ`-p`名を指定します。同じSQLiteボリュームで2つのサーバーを動かしてはいけません。

## ヘルスと復旧

| 観測 | 対応 |
|---|---|
| `/healthz`が`200` | ストレージは利用可能。ただしブラウザー表示の証明ではない |
| アップロードが`400`、`413`、`415`、`422` | 送信内容を修正。以前のパッケージは現行のまま |
| ビジーの`503` | `Retry-After`後に再試行。受け付け数は意図的に制限 |
| ストレージエラー／異常サービス | ログと空き容量を調べ、原因解決後に`docker compose restart glypha` |
| 起動時の未対応スキーマ、フォント不一致、保存内容破損 | ボリュームとログを保全。互換ビルドを使うか、別ボリュームへ正常なバックアップを復元。起動させるために状態を消さない |
| ブラウザーの取得・準備エラー | 最後の正常フレームが残る。パッケージとサーバーを確認し、ポーリングの再試行を待つ |

コミット失敗で再起動まで状態提供を停止します。アップロード応答を失ってもコミット済みの場合があります。現在表示を確認するか、再試行は新しい公開になると理解して送信します。サーバー再起動は消費カーソルを保持します。ブラウザー再起動はBuiltinから始まり、保持された対象を再取得します。

Docker容量を確認します。

```sh
docker system df
docker builder prune
```

2つ目は再生成可能なビルドキャッシュの削除前に確認し、他プロジェクトのキャッシュにも影響し得ます。コンテンツボリュームは削除しません。このアプリのディスク保守としてボリュームの一括削除は行いません。

## オフラインバックアップ

SQLiteをコピーする前にサーバーを止めます。ロールバックジャーナルがあればそれも含め、`/data`全体をコピーします。動作中の`glypha.db`だけのコピーは対応手順ではありません。この保守中もブラウザーは保持したフレームを表示できます。

新しい保存先を選び、アプリのリビジョンを記録し、停止コンテナーからコピーします。

```sh
backup_dir="backups/$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "$backup_dir"
git rev-parse HEAD > "$backup_dir/revision.txt"
docker compose stop glypha
mkdir "$backup_dir/data"
docker compose cp glypha:/data/. "$backup_dir/data/"
docker compose start --wait glypha
curl --fail http://localhost:8080/healthz
```

コピー失敗時でも、元サービスを安全に再開できるなら再起動コマンドを実行します。バックアップの別コピーをDocker VM外、できればホスト外にも置きます。`backups/`はGitとDockerビルド対象から除外されています。コピー成功後に初めてバックアップが成立します。定期的に別ボリュームへの復元を検証してください。

## 新しいボリュームへ復元する

バックアップに対応するリビジョンを使います。保守イメージにはファイル操作ツールがありますが、本番には意図的にシェルを含めていません。停止前にビルドします。

```sh
docker build --target server-dev -t glypha-maintenance .
```

バックアップの`data`への絶対パスと、新しい未使用のボリューム名を設定します。

```sh
backup_data="$PWD/backups/REPLACE_WITH_BACKUP_DIRECTORY/data"
export GLYPHA_RESTORE_VOLUME=glypha-restored-REPLACE_WITH_UNIQUE_NAME
docker volume create "$GLYPHA_RESTORE_VOLUME"
docker run --rm \
  --mount "type=bind,source=$backup_data,target=/backup,readonly" \
  --mount "type=volume,source=$GLYPHA_RESTORE_VOLUME,target=/data" \
  glypha-maintenance \
  sh -c 'test -z "$(ls -A /data)" && cp -a /backup/. /data/ && chown -R 65532:65532 /data'
```

コピー先が空でなければ拒否します。失敗したら先へ進まないでください。元ボリュームは復旧用に保持します。コピー成功後に実行します。

```sh
docker compose stop glypha
docker compose -f compose.yml -f ops/compose.restore.yml up -d --wait
curl --fail http://localhost:8080/healthz
curl --fail http://localhost:8080/display
```

オーバーライドは`/data`マウントだけを復元済み外部ボリュームへ変更します。表示とログを確認します。`GLYPHA_RESTORE_VOLUME`をローカルの`.env`に保存し、以後のバックアップ、再起動、更新を含む全操作で両方のComposeファイルを指定します。`compose.yml`だけの手順は既定ボリューム用です。復元ボリューム採用後は一貫してオーバーライドを使い、省略して元ボリュームに戻らないようにします。

古いバックアップは消費カーソルも古くします。災害復旧ではバックアップ後に消費した遷移を再び訪れる可能性があります。通常再起動の再生禁止保証は、バックアップにない状態を再構築しません。復元後は現在の実時間に応じて追いつきます。

## 更新

1. 稼働リビジョンを記録してオフラインバックアップを作ります。
2. 新リビジョンのスキーマ・プロファイル互換性を確認します。汎用DB移行機能は現在ありません。
3. 選んだリビジョンへ更新し、稼働コンテナーを置き換える前にビルドします。
4. サービスを再作成し、ヘルス・ログ・ブラウザーを確認します。

```sh
docker compose build
docker compose up -d --wait
curl --fail http://localhost:8080/healthz
```

復元ボリューム環境では両方のComposeコマンドに`-f compose.yml -f ops/compose.restore.yml`を追加します。新バージョンが状態を読めなければボリュームを保持し、互換のある以前の版を使います。復元が必要なら上記の別ボリュームを使います。古いバイナリーが新DB形式を理解すると仮定してはいけません。

## ランタイムチェックを再現する

```sh
docker build --target server-dev -t glypha-ci-server .
docker build --target runtime -t glypha-ci-runtime .
sh scripts/smoke.sh glypha-ci-runtime glypha-ci-server
```

スクリプトは動的に割り当てたループバックポートで使い捨てコンテナー・ボリュームを作ります。空の起動、公開、再起動、停止コンテナーからのオフラインコピー、本番UIDでの復元、復元レスポンスのバイト一致を確認します。削除対象は自身の一時リソースだけです。ホストの`curl`と標準シェルツールが必要で、稼働アプリのボリュームには触れません。

既定の待ち受けはループバックだけです。この境界を越える配置には別途アクセス制御・TLS方針が必要です。この手順書は認証のないアップロードAPIを公開インターネットへ露出させません。
