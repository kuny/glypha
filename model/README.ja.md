# 設計に先立つ不変条件 — Alloy 6

[English](README.md) | 日本語

これらのモデルは[コンセプト](../Concept.ja.md)と6つの[合意済み設計判断](../DesignDecisions.ja.md)を表します。3つのモデルで個別責務を分離し、統合モデルで境界を扱います。仕様上の契約、必要な前提、反例を調べるもので、実装の正しさを証明するものではありません。Alloy 6の`var`、`always`、`eventually`、`after`、次状態演算子`'`を使います。

## モデルと性質

| モデル | 範囲 | 不変条件とチェック |
|---|---|---|
| [content.als](content.als) | 検証と公開 | 未検証を公開しない。ASTと画像を同時公開。別アップロードに検証結果を流用しない。拒否時に現行を保持 |
| [scheduler.als](scheduler.als) | 時刻と有限バッチ | 保留と消費済みを分離。単調な消費。過去の再生成と早すぎる遷移を防止。最新の未消費シーンへ追いつく |
| [renderer.als](renderer.als) | 描画と障害 | 起動から有効内容を表示。描画成功後だけ変更。失敗時保持。明示的条件下で復旧後に収束 |
| [lifecycle.als](lifecycle.als) | 世代・再起動・アセット | パッケージ、保留、対象の整合。再起動後の消費保持。古い応答と表示の画像保持。再試行と直列処理 |

アサーションは事実として仮定せず、初期状態と操作のガード・更新に対して検証します。各操作は変更しないフィールドを明示的に保持します。JSON構文、画素配置、HTTP形式、ファイルシステム挙動は対象外です。

## 合意した決定のモデル化

### 1. 追いつき処理と時計の巻き戻り

`scheduler.als`は1つのコンテンツ世代を扱い、時刻停止、後退、前方ジャンプを許します。`due`は開始秒が現在以前の未消費エントリー、`winner`はその最新です。照合ウィンドウの期限切れはありません。ポーリングは期限到来分をすべて消費し、winnerのASTを対象にします。同世代・同開始秒で競合する入力は禁止します。

`consumed`には表示したものだけでなく飛ばした中間シーンも含み、配信・描画済みを意味しません。pendingが空なら既発行区間の後に次バッチを追加できます。**新バッチを現在時刻以降に限定しません。** 時計が生成期間を越えた場合、追いつく前に経過区間の遷移も追加する必要があります。`RefillPastDue`は枯渇後に追加したバッチの経過済みエントリー消費を探索します。

期間の連続的網羅と無期限生成能力は証明していません。抽象モデルは任意の部分集合をバッチにできるため、必要な全エントリーの生成は実装契約です。`issued`と`consumed`は検証履歴であり、実装に全履歴保存を要求しません。生成済み境界と消費境界を区別し、簡潔な表現に対応させる必要があります。

### 2. 初期シーン選択と世代交換

`content.als`は`upload → validate → commit`をモデル化します。別アップロードは検証結果を破棄し、コミットはASTと画像を原子的に公開します。パッケージは不変です。検証は正しいJSON、AST構築、参照画像の存在を抽象化します。初回公開前は空、以後の現行は最大1つです。準備領域は作業場であり履歴ではありません。

`lifecycle.als`のactivateは検証済みだけを受理し、公開時に適用される最新シーンを決められることも要求します。現行パッケージ、対象、保留、消費状態を同時に交換し、旧世代の保留は捨てます。静的なPackageアトムはアップロード世代を表し、同アトムを再公開しません。同じ内容の再アップロードを禁じるものではなく、新世代で表現します。単独contentモデルの単一ASTと異なり、統合モデルはパッケージごとに複数エントリーを許します。

### 3. 繰り返し取得

消費後も対象は残り、取得や失敗で失われません。統合モデルの`RetryAfterLoss`は取得→失敗→取得→描画の到達可能性を確認します。サーバー停止中はactivate、advance、fetchを実行できません。

### 4. アセットの保持

responseとcopiedフィールドはレンダラー所有の取得済みスナップショットです。参照画像がある場合だけ描画でき、表示と保持アセットを同時更新します。表示アセットはパッケージ置換と独立に存続します。`ReplaceDuringFetch`は新パッケージにない画像を旧応答が保持し、置換後も描画できる例を探索します。

fetchは完全なスナップショット転送成功を1操作に抽象化します。部分転送や世代不一致は交換前の他の失敗と同様に破棄します。転送中の旧ファイル削除競合や画像デコードは直接探索しません。実装は整合した転送を完了するか安全に失敗する必要があり、原子的fetchはその契約を表します。

### 5. 永続化と再起動

統合モデルはcurrent、target、pending、consumed、usedを永続状態とします。再起動はこれらを保持してUpとDownを切り替えます。原子的操作の前後のクラッシュが部分公開を露出しないと仮定し、部分書き込みや永続化順序は検証しません。`RestartThenRollback`は消費後の停止、時計後退、復旧を探索します。

保留エントリーは保存するか、同じ集合を得る保存状態から再構築します。統合モデルは公開時に有限集合を準備し、バッチ再生成は単独スケジューラーモデルが扱います。そのため生成器と永続化層を含む完全な合成証明ではありません。レンダラー再起動、ディスク破損、物理表示への電源断は対象外です。

### 6. 直列処理と一時的な古さ

統合モデルのfetchはresponseが空のときだけ有効です。前の取得が描画または失敗するまで次を始めません。取得中に対象が変わっても旧応答を描画できます。単独レンダラーモデルは有効ASTの描画失敗、不正応答、組み込み初期シーンを扱います。Builtinは有効な初期内容であり、技術的なエラー画面は導入しません。

## 反例と合意した決定

元モデルの`EveryDuePollChangesTarget`は、start=8に対してnow=18で要求すると対象が空のままという反例を示しました。一致ウィンドウを削除し、現在は`EveryDuePollHasTarget`を`expect 0`で検証します。`CatchUpAfterGap`は10秒以上遅れた要求でも対象を選ぶ到達可能な例を確認します。

次の2仮説は意図的に偽のままで、`check ... expect 1`によって反例を要求します。

- **UnconditionalDelivery**：通信や描画が失敗し続ければ対象が一度も表示されない場合があります。`DeliveryWithRecovery`は、対象が最終的に安定し、取得成功に続く描画成功が繰り返されるという強い仮定の下で収束を検証します。一度の通信復旧だけではこの仮定を満たしません。
- **AlwaysLatest**：取得後に対象が変わっても、古い有効応答を正常描画できます。一時的な古さを許す合意済み方針に一致します。

## 実装テストとの対応

アサーション名はテストソースには現れません。各式と実際の観測を比較して対応を記録します。[検証と実装順序](../design/verification-and-delivery.ja.md)は実装境界と必要な証拠を示し、ここでは証拠を生むチェックへ対応付けます。

略称：`content` = `internal/content/validate_test.go`、`compiler` = `internal/compiler/compiler_test.go`、`schedule` = `internal/schedule/daily_test.go`、`store` = `internal/store/store_test.go`、`crash` = `internal/store/crash_test.go`、`api` = `internal/httpserver/api_test.go`、`integration` = `internal/httpserver/integration_test.go`、`network` = `internal/httpserver/network_test.go`、`browser` = `renderer/tests/renderer.ts`。

**直接**はアサーションの結論自体の観測、**部分的**は対象遷移・フィールドの一部だけの観測、**間接**はモデル状態が実装に存在せず具体化した性質で代替、**なし**は対応チェックなしを意味します。`expect 1`の2仮説は意図的に偽であり、実装テストが反例を例示する場合があります。分類は有限テストの観測であり、全実行に対する式の証明ではありません。

### content.als

| アサーション | 実装チェック | 対応 |
|---|---|---|
| `OnlyValidatedPublished` | `content`: TestStrictJSON, TestSemanticRejections, TestAssets, TestResourceLimits, FuzzValidateJSON; `compiler`: TestCompileRejectsTextBeforePublication; `api`: TestUploadRetrieveAndReject。受理側：`content`: TestDailyExample, TestImageElementAndJPEG, TestIssuePathsAndStaticContent; `compiler`: TestEmptyTextRoundTrip | 試験した公開例には直接対応。厳密JSON・意味検証の26拒否例は検証のみで保存状態は見ない。APIが別途、重複キー、未使用画像、文字はみ出しの3拒否でETag不変と日次例の公開成功を確認 |
| `NoMixedPackage` | `integration`: TestSlowTransfersDoNotBlockPublicationの`assertImageEnvelope`; `crash`: TestCrashRecoveryBoundaries; `compiler`: TestCompileAndRestore | 直接。世代ごとに異なる画像バイトを使い、IDだけでなく混在を観測可能にする |
| `NoDanglingAsset` | `content`: TestAssets; `integration`: `assertImageEnvelope`; `browser`: 画像参照欠落 | 直接。欠落、未使用、不正、アニメーション、過大アセット |
| `ValidationBoundToStaging` | `api`: TestMultipartAndLimits; `integration`: TestInterruptedUploadRetainsCurrentAndReleasesAdmission; `network`: TestSocketInterruptedUpload | 部分的。`checked`に対応する永続フィールドなし。準備は1要求内で、中断・重複アップロードの破棄のみ観測 |
| `RejectionPreservesCurrent` | `api`: TestUploadRetrieveAndReject; `integration`: TestInterruptedUploadRetainsCurrentAndReleasesAdmission; `network`: TestSocketInterruptedUpload; `store`: TestSameSceneConsumesAndFailedWritePreservesDurableState, TestCommitFailureStopsServing | 直接。モデル外の書き込み失敗・曖昧コミットも含む |

### scheduler.als

実装は`issued`、`pending`、`consumed`集合を持たず、日次テンプレートと永続カーソル1つに圧縮します。集合についての式には直接の対応物がありません。

| アサーション | 実装チェック | 対応 |
|---|---|---|
| `Partition` | `schedule`: TestConsecutiveBatches, TestLookupMatchesEnumeration | 間接。連続生成区間の重複・欠落・範囲外発生がないことに置換 |
| `NoReplay` | `schedule`: TestCatchUpRollbackAndRestart; `store`: TestRestartRollbackAndSnapshots; `integration`: TestConditionalSchedulingPersistsBefore304 | 直接。カーソル時刻、1秒前、1日前で結果なし |
| `SingleWinner` | `schedule`: TestInvalidInputs, TestLookupMatchesEnumeration; `content`: TestSemanticRejections (`duplicate_time`) | 直接。開始秒一意の入力制約を入力検証として実装 |
| `NoEarlyTransition` | `schedule`: TestDailyBoundaries, TestLookupMatchesEnumeration; `store`: TestRestartRollbackAndSnapshots | 直接。遷移秒、前後1秒、負のUnix秒 |
| `PollDrainsObsolete` | `store`: TestSameSceneConsumesAndFailedWritePreservesDurableState; `schedule`: TestCatchUpRollbackAndRestart; `crash`: TestCrashRecoveryBoundaries (`advance`, `same_scene`) | 直接。同一シーン遷移を含め、飛ばした発生を越えてカーソルが進む |
| `NoHistoricalRegeneration` | `schedule`: TestCatchUpRollbackAndRestart, TestConsecutiveBatches; `integration`: TestConditionalSchedulingPersistsBefore304 | 間接。モデルは既発行全件より後に新規発行する。実装にissued集合・生成上限はなく、5か月ジャンプを含むカーソルより後の検索と順序付き生成区間を観測 |
| `EveryDuePollHasTarget` | `schedule`: TestCatchUpRollbackAndRestart, TestStaticScheduleStillConsumesMidnight; `store`: TestRestartRollbackAndSnapshots; `integration`: TestConditionalSchedulingPersistsBefore304 | 直接。期限1時間後の要求と静的スケジュールの午前0時消費を含む |

### renderer.als

| アサーション | 実装チェック | 対応 |
|---|---|---|
| `DisplayAlwaysValid` | `browser`: 不意の`304`、実PixiJS準備、`preserve`共用13件 | 直接。起動フレームをBuiltinとし、不正応答で置き換えない |
| `FailurePreservesDisplay` | `browser`: `preserve`13件。不正JSON・UTF-8、`503`、過大ストリーム、未対応プロファイル、ダイジェスト不一致、デコード不能PNG、参照欠落、文字はみ出し、注入したフォント・デコード・初期化・描画失敗 | 直接 |
| `ChangeRequiresSuccessfulRender` | `browser`: 旧フレーム破棄前の交換順序、DOM交換失敗、準備中の中断・停止 | 直接 |
| `UnconditionalDelivery` (`expect 1`) | なし | 意図的になし。偽の主張。`browser`の有界バックオフで、反復`503`がフレームを変えない対応挙動を示す |
| `AlwaysLatest` (`expect 1`) | `integration`: TestSlowTransfersDoNotBlockPublication; `browser`: An old response renders after target replacement, then polling converges | 模擬対象がBになった後でAを描き、次にBを描く有限反例を直接観測。実PixiJSと模擬通信。実サーバー・ブラウザー境界の網羅は部分的で、統合テストは公開を別途検証 |
| `DeliveryWithRecovery` | `browser`: A stable target survives fetch and render failures, then remains displayed on 304; 直列ポーリングとバックオフリセット | 部分的。固定対象で取得・描画失敗から復旧し、2件の`304`で同じキャンバス・ETagを保持。実装挙動を支持する有限例であり、反復成功下の最終的な永続収束を確立しない |

### lifecycle.als

| アサーション | 実装チェック | 対応 |
|---|---|---|
| `CoherentGeneration` | `crash`: TestCrashRecoveryBoundaries; `store`: TestRestartRollbackAndSnapshots, TestUnknownSchemaFails; `integration`: `assertImageEnvelope` | 直接。3操作×4境界で世代、正規化パッケージ、対象、カーソル、応答、ETag、`integrity_check`を比較 |
| `DurableNoReplay` | `store`: TestRestartRollbackAndSnapshots, TestSameSceneConsumesAndFailedWritePreservesDurableState; `integration`: TestConditionalSchedulingPersistsBefore304; `crash`: TestCrashRecoveryBoundaries | 直接。復旧時は可能な両カーソルより後ろの時計 |
| `DisplayOwnsAssets` | `browser`: `preserve`内の表示中リソース確認、後の正常フレーム、反復置換 | 直接。候補Application・ビットマップ・テクスチャを解放し、表示中のものは保持 |
| `ResponseOwnsAssets` | `integration`: TestSlowTransfersDoNotBlockPublication, `assertImageEnvelope`; `network`: TestSocketBackpressureAndDisconnectedReaders | 直接。2件の停止転送は旧行置換後も画素とETagを保持 |
| `RestartPreservesTarget` | `store`: TestRestartRollbackAndSnapshots, TestCommitFailureStopsServing; `integration`: TestConditionalSchedulingPersistsBefore304; `crash`: TestCrashRecoveryBoundaries | 直接。後退時計で再度開いても消費済み対象を保持 |
| `CatchUpLatest` | `schedule`: TestCatchUpRollbackAndRestart, TestLookupMatchesEnumeration; `store`: TestRestartRollbackAndSnapshots; `api`: TestUploadRetrieveAndReject | 直接。独立列挙でランダム1000試行の最新発生を確認 |
| `FailurePreservesScene` | `browser`: `preserve`、DOM交換失敗、HTTP失敗 | 直接。表示と保持アセットを同時確認 |

### 到達可能性シナリオ

`run`述語にも実装の対応例がありますが、契約ではなく例です。

| シナリオ | 実装チェック |
|---|---|
| `ReplaceAfterRejection`, `MissingAssetRejected`, `CrashAfterValidation` | `api`: TestUploadRetrieveAndReject; `content`: TestAssets; `crash`: `before_begin`と`after_write` |
| `RollbackAfterConsumption`, `CatchUpAfterGap`, `SkipIntermediate`, `SkipSeveral` | `schedule`: TestCatchUpRollbackAndRestart |
| `ExhaustAndRefill`, `RefillPastDue` | `schedule`: TestConsecutiveBatches |
| `StoppedClockProgress` | `store`: TestSameSceneConsumesAndFailedWritePreservesDurableState |
| `RecoverAfterFailure`, `RetryAfterLoss` | `browser`: 直列ポーリング、後の正常フレーム |
| `InvalidWhileDisplaying`, `ValidButRenderFails` | `browser`: 不正応答、注入した描画失敗 |
| `ReplaceDuringFetch` | `integration`: TestSlowTransfersDoNotBlockPublication。旧応答が新パッケージにない画像を保持。ブラウザーの対象置換はA・Bで同じ画像を使うため、この画像差分シナリオは網羅しない |
| `RestartThenRollback` | `integration`: TestConditionalSchedulingPersistsBefore304; `store`: TestRestartRollbackAndSnapshots |

### 対応の既知の不足

`Partition`と`NoHistoricalRegeneration`は区間生成とカーソル検索による間接証拠です。モデルの集合や発行境界を実装が公開しないため式を直接観測しません。`ValidationBoundToStaging`も同種の理由で部分的です。`UnconditionalDelivery`には専用実装チェックがなく、Alloy反例は意図的です。`DeliveryWithRecovery`は有限の復旧例で、時相式の証明ではありません。

モデル対象外のためここに対応がないチェックもあります。経路・ステータス（`internal/httpserver/server_test.go`）、文字収録・収まり（`compiler`: TestFontLayout）、UTCオフセット構文（`schedule`: TestInvalidInputs）、要求サイズ・メディアタイプ（`api`: TestMultipartAndLimits）、ソケットのバックプレッシャーと転送枠（`network`）です。JSON構文、画素配置、HTTP形式、ファイルシステム挙動は対象外です。

Goは`go test`、ブラウザー25件は開発環境の`/tests/`から手動実行します。そのためレンダラー側6アサーションの証拠は手動実行に依存します。

## 実行と結果

全41コマンドをAlloy 6.2.0 / SAT4Jで検証しました。不変条件・条件付き性質23件はUNSAT（反例なし）、上記2仮説はSAT（想定した反例）、到達可能性16件はすべてSATでした。

通常範囲はシグネチャごと最大4アトム、1〜8状態、長い復旧シナリオは10状態です。統合モデルは最大3アトム、1〜7状態、シナリオでは8状態で、orderingによりTickは正確に3アトムです。一部スケジューラーシナリオは3アトム・6状態です。正確な範囲は各コマンドを参照してください。

スケジューラー秒は6ビットIntでstart=0..20、now=0..30です。シナリオのstart+10は最大30なのでオーバーフローしません。統合モデルのTickは秒の順序を抽象化し、数値的間隔ではありません。秒未満の切り捨て、タイムゾーン、夏時間変換はモデル化していません。有限状態で表したループトレースの有界検証であり、任意サイズや長さの証明ではありません。

[公式リリース](https://github.com/AlloyTools/org.alloytools.alloy/releases/tag/v6.2.0)からJARを取得し、リポジトリルートで実行します。JavaとPython 3が必要です。

```sh
python3 model/check.py /path/to/org.alloytools.alloy.dist.jar
```

各コマンドのSAT/UNSATを`expect`と比較し、コマンドの欠落も検査します。実行ごとに新しい一時ディレクトリへ書き、可視化用のreceipt.jsonとXMLトレースを保持します。1モデルだけなら未使用の出力先を指定します。

```sh
java -jar /path/to/org.alloytools.alloy.dist.jar exec -c '*' -t xml -o /tmp/glypha-lifecycle-check model/lifecycle.als
```

GUIでは`.als`を開いてExecuteから選択します。`expect 0`の反例は調査が必要です。`expect 1`では反例が期待結果です。runのUNSATは意図したシナリオが到達不能という意味です。時相演算子とループトレースの意味は[Alloy 6公式概要](https://alloytools.org/alloy6.html)を参照してください。
