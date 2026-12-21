# macOSとWindows WSLでGlypha用Playwrightをセットアップする

[English](playwright-setup.md) | 日本語

## このガイドについて

任意の`e2e/`ディレクトリに、ヘルスチェック、表示確認、スクリーンショット、レンダラーの25件のブラウザーチェックの自動実行用Playwrightテストを置けます。Playwright MCPを使えば、AIエージェントもブラウザーでGlyphaを開いて外観を確認できます。

| 用途 | 機能 | 節 |
|---|---|---|
| 自動テスト | サーバーのヘルス・描画確認、画像保存、`renderer/tests/`実行 | 2〜3 |
| AIエージェントのブラウザー操作 | Claude CodeやCodexによる表示確認と制作支援 | 4 |

対象はmacOSとUbuntu上のWSL2です。元ガイドはLinux、Node 22、Playwright 1.56でのGlyphaビルドと4テスト成功、Playwright MCPによる画像取得を報告しています。macOSやWSL実機での検証報告はありません。これは原資料の観測であり、このガイド追加時の検証ではありません。

以下は任意のセットアップ手順です。文書が存在するだけで、提案する`e2e/`やMCP設定がリポジトリに含まれるわけではありません。CIと対象機器試験は延期中です。[実装状況](../RELEASE_STATUS.ja.md)を参照してください。

Playwrightは独立した`e2e/`パッケージに置き、レンダラーの固定依存関係とDocker手順を維持します。以下の例は原資料から少し調整し、HTMLレポートを設定し、チェックの待ち時間を確保し、固定待機ではなく公開シーンのキャンバスを待ちます。

## 1. 前提条件とGlyphaの起動

PlaywrightはNode.jsで動きます。ホスト手順ではGlyphaに必要なGoとNodeもインストールします。

| 要件 | macOS | Ubuntu上のWSL2 |
|---|---|---|
| Go 1.26以降 | `brew install go` | [Go downloads](https://go.dev/dl/)のLinuxアーカイブ。配布パッケージは古い場合あり |
| 推奨Node 24 | `brew install node@24`またはnvm | nvm導入後に`nvm install 24` |
| Git | Xcode Command Line Tools | `sudo apt install git` |

WSLでは`/mnt/c/`ではなく`~/`などLinuxファイルシステムに置きます。Windows側をまたぐ操作は依存関係の導入やテストを遅くすることがあります。

[README](../README.ja.md)のホスト手順で起動します。最後のコマンドを実行した端末は動かしたままにします。

```sh
git clone https://github.com/kuny/glypha.git ~/glypha
cd ~/glypha/renderer
npm ci
npm run build
cd ..
go run ./cmd/glypha          # Leave this terminal running.
```

別端末でヘルスチェック（`200`と`{"status":"ok"}`）を確認し、サンプルを公開します。現行内容を置き換えるため開発インスタンスを使います。

```sh
cd ~/glypha
curl -i http://localhost:8080/healthz        # Expect 200 and {"status":"ok"}.
curl --fail-with-body -X PUT http://localhost:8080/content \
  -F 'content=@examples/daily/content.json;type=application/json'
```

第3節の自動チェックには、さらに別端末でViteを起動します。

```sh
cd ~/glypha/renderer
npm run dev                               # http://localhost:5173
```

WSL2は通常localhostを転送し、Windowsブラウザーから`http://localhost:8080`を開けますが、ネットワーク設定に依存します。Docker本番は8080、開発はさらに5173を公開します。その場合は[Docker手順](../README.ja.md#dockerで開発する)を使い、同じポートでサービスを重複起動しないでください。

## 2. Playwrightをインストールする

リポジトリルートに独立パッケージを作ります。

```sh
cd ~/glypha
mkdir -p e2e
cd e2e
npm init -y
npm install -D @playwright/test
```

まずテスト用Chromiumをインストールします。

| 環境 | コマンド | 備考 |
|---|---|---|
| macOS | `npx playwright install chromium` | テストブラウザーを導入 |
| Ubuntu上のWSL2 | `npx playwright install --with-deps chromium` | Linux依存関係も導入。sudoが必要な場合あり |

`e2e/package.json`へ次のスクリプトを統合します。

```json
{
  "scripts": {
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "report": "playwright show-report"
  }
}
```

生成物を`.gitignore`に追加します。

```gitignore
e2e/node_modules/
e2e/test-results/
e2e/playwright-report/
e2e/screenshots/
```

採用する場合はマニフェストとロックファイルを一緒に管理し、以降は`npm ci`を使えるようにします。

`e2e/playwright.config.ts`を作成します。

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 60_000,
  reporter: [['list'], ['html', { open: 'never' }]],
  use: {
    baseURL: process.env.GLYPHA_URL ?? 'http://localhost:8080',
    screenshot: 'only-on-failure',
    trace: 'retain-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        viewport: { width: 1280, height: 720 },
      },
    },
  ],
});
```

この設定は別途起動したサーバーへ接続します。後でPlaywrightの`webServer`を使う場合、リポジトリルートから起動し、`GLYPHA_DB_PATH`は通常の`data/glypha.db`ではなくテスト専用DBにします。

## 3. 最初のテストを作成・実行する

`e2e/tests/`に次の3ファイルを作成します。合計4テストです。元ガイドは元の4テストの成功を報告していますが、ここで調整した例はこの文書変更の一環として実行していません。

### `tests/display.spec.ts`：ヘルスと基本描画

```ts
import { test, expect } from '@playwright/test';

test('the server responds successfully', async ({ request }) => {
  const res = await request.get('/healthz');
  expect(res.status()).toBe(200);
  expect(await res.json()).toEqual({ status: 'ok' });
});

test('the home page displays a rendering canvas', async ({ page }) => {
  await page.goto('/');
  // Successful PixiJS initialization adds a canvas and hides the HTML fallback.
  await expect(page.locator('#display canvas')).toBeVisible({ timeout: 30_000 });
  await expect(page.locator('#builtin')).toBeHidden();
  await page.screenshot({ path: 'screenshots/top.png' });
});
```

### `tests/content.spec.ts`：公開内容を撮影する

```ts
import { test, expect } from '@playwright/test';

test('published content is displayed', async ({ page, request }) => {
  const display = await request.get('/display');
  expect(display.status(), 'Unpublished content returns 204.').toBe(200);

  // Register before navigation so the initial response cannot be missed.
  const fetched = page.waitForResponse(
    (r) => new URL(r.url()).pathname === '/display' && r.status() === 200,
  );
  await page.goto('/');
  await fetched;
  // This label belongs to a prepared content scene, not the startup canvas.
  await expect(page.locator('#display canvas[aria-label="Glypha scene"]'))
    .toBeVisible({ timeout: 30_000 });
  await page.screenshot({ path: 'screenshots/content.png' });
});
```

公開シーンが表示に到達することを確認します。特定世代や厳密な画素配置の証明ではありません。画像を目視するか、コンテンツに合わせた明示的な視覚検証を追加してください。

### `tests/renderer-checks.spec.ts`：ブラウザーチェックを自動化する

開発専用`/tests/`は本番ビルドではなくViteが提供します。ページを開き**Run checks**を選ぶ操作を自動化します。

```ts
import { test, expect } from '@playwright/test';

test('all renderer browser checks pass', async ({ page }) => {
  test.setTimeout(150_000);
  const devURL = process.env.GLYPHA_DEV_URL ?? 'http://localhost:5173';
  await page.goto(new URL('/tests/', devURL).toString());
  await page.getByRole('button', { name: 'Run checks' }).click();
  const status = page.locator('#status');
  // The final status is currently "PASS: 25 passed, 0 failed" on success.
  await expect(status).toHaveText(/^(PASS|FAIL):/, { timeout: 120_000 });
  await page.screenshot({ path: 'screenshots/renderer-checks.png', fullPage: true });
  await expect(status).toHaveAttribute('data-result', 'pass');
  await expect(status).toHaveText('PASS: 25 passed, 0 failed');
});
```

チェックの追加・削除時には期待する件数も意図的に更新します。`e2e/`から実行します。

```sh
cd ~/glypha/e2e
npx playwright test                 # Run all tests headlessly.
npx playwright test --headed        # Watch the browser run.
npx playwright test --ui            # Explore tests in UI mode.
npx playwright show-report          # Open the generated HTML report.
```

元ガイドは元の例で`4 passed (10.8s)`を記録しています。日次パッケージ公開後の`screenshots/content.png`には「Welcome」など現在時刻の選択シーンが写ります。チェック画像には最終結果とテストフレームが写ります。

ヘッドレスChromiumはソフトウェア描画を使えますが、WebGLの可否は環境と設定に依存します。ソフトウェア描画の成功は物理機器やGPUの適格性を保証しません。

自動画像比較には`await expect(page).toHaveScreenshot()`を使います。時刻で変わらない内容を使い、macOSとLinuxでは文字のラスタライズが異なるためOS別に適切な基準画像を管理します。

## 4. Playwright MCPでAIにブラウザーを操作させる

Playwright MCPはページ移動、クリック、スクリーンショット、コンソール確認などを提供します。[AIエージェントの手順](using-ai-agents.ja.md)に視覚確認を加えられます。

MCPと`e2e/`テストランナーは別設定です。エージェントの閲覧だけなら第2〜3節のテスト群は不要ですが、MCPサーバーにも対応ブラウザーとシステム依存関係は必要です。

### サーバーを登録する

次は元ガイドの設定例です。エージェントのコマンド、対応環境、ブラウザー要件は導入バージョンにより異なるため、設定時に各ツールの最新文書を参照してください。リポジトリルートから実行します。

| エージェント | 登録 | 確認 |
|---|---|---|
| Claude Code | `claude mcp add playwright -- npx @playwright/mcp@latest` | `claude mcp list`またはセッション内の`/mcp` |
| Codex CLI | 下記を`~/.codex/config.toml`へ追加 | セッション内の`/mcp` |

```toml
[mcp_servers.playwright]
command = "npx"
args = ["@playwright/mcp@latest"]
```

Claude Codeの`--scope project`は共有用設定を`.mcp.json`へ保存します。例は`@latest`を使いますが、再現性が必要なチームは検証済みMCPバージョンを選んで記録してください。

### 環境ごとの注意

元の手順は画面付きChromeを使います。WSL内のローカルMCPならブラウザーもWSL内に導入・実行します。Windows Chromeには別の接続設定が必要で、この基本設定ではありません。

| 項目 | macOS | Ubuntu上のWSL2 |
|---|---|---|
| ブラウザー | インストール済みの対応Chrome | 元ガイドはWSL内で`npx playwright install --with-deps chrome`を使用 |
| ウィンドウ | ローカルで開く | WSLgなどのGUI対応が必要。なければヘッドレス |
| ヘッドレス | 任意でMCP引数に`--headless` | GUIがなければ`--headless` |

便利なオプションは`--headless`、別プロファイルの`--isolated`、`--viewport-size 1920x1080`、出力先の`--output-dir`です。

```sh
claude mcp add playwright -- npx @playwright/mcp@latest --headless --isolated --viewport-size 1920x1080
```

### プロンプト例

```text
Playwright MCPでhttp://localhost:8080を開き、表示シーンのスクリーンショットを撮ってください。
文字の切れを確認し、配置と色を要件と照合してください。
必要ならcontent.jsonを修正して再公開し、もう一度確認してください。
```

```text
レンダラーの開発サーバーは起動済みです。
Playwright MCPでhttp://localhost:5173/tests/を開き、Run checksを選択し、
結果が「PASS: 25 passed, 0 failed」であることを確認してください。
失敗したらチェック名と関連するコンソールエラーを報告してください。
```

元ガイドはMCPでのGlypha表示と撮影に成功したと報告しています。`favicon.ico`の404とWebGLの`GPU stall due to ReadPixels`警告も観測しましたが、目に見える描画問題はありませんでした。それだけでコンテンツ失敗とは断定せず、アプリを自動修正する前に状況を調べてください。

## 5. トラブル対応

| 症状 | 原因候補 | 対応 |
|---|---|---|
| `Executable doesn't exist`とブラウザー導入要求 | Playwrightとブラウザーのバージョン不一致 | `e2e/`で`npx playwright install chromium`。WSLでは必要に応じ`--with-deps` |
| `libnss3.so`などがない | Linux依存関係不足 | `npx playwright install-deps chromium`。必要なら導入を承認 |
| WSLでウィンドウが開かない | GUI非対応 | ヘッドレスで実行し画像やHTMLレポートを見る |
| Windowsブラウザーでレポートが開かない | WSLからの起動失敗 | 表示されたURL（通常`http://localhost:9323`）をWindows側へコピー |
| `content.spec.ts`が`204` | 未公開 | 開発インスタンスへサンプル公開 |
| チェックで`ERR_CONNECTION_REFUSED` | Vite停止またはURL不一致 | `renderer/`で`npm run dev`、Docker開発、または`GLYPHA_DEV_URL`指定 |
| アプリテストが接続不能 | 停止またはポート相違 | `/healthz`確認。`GLYPHA_URL=http://localhost:PORT npx playwright test`で指定 |
| WSLの導入・テストが遅い | `/mnt/c/`に配置 | `~/glypha`などLinux側へ複製 |
| 原因を調べにくい | 実行情報不足 | `npx playwright show-trace <path-to-trace.zip>`で保存トレースを見る |

診断はログやブラウザーコンソールに出ます。候補準備が失敗すると表示中シーンを保持します。公開後に画面が変わらない場合は、まずアップロード応答で受理されたか確認してください。
