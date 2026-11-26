# Unity プロジェクト共通の運用ルール

作品ごとに違うこと(Issues のリポジトリ名など)は、各作品の CLAUDE.md に書く。

## ドキュメントの書き方
- 設計書(docs/*.md)の本文には、今の結論だけを書く。経緯・試したこと・却下した案は、対になる `*_FINDINGS.md` に分けて、本文からはリンクだけ張る
- 実装状況はタイトル直下の `Status:` 行か実装フェーズ表のどちらか1か所にだけ書く
- バグ一覧の項目が直ったら、経緯を消して数行の事実に縮める
- docs/INDEX.md に1行1ファイルの索引を置く。着手前に必ず読むものには ★ を付ける
- 再挑戦で同じ間違いをしそうな実測値と却下案だけは、`却下: <案> — <理由>` か `無効: <数値> — <理由>` の1行で FINDINGS に残す

## 作業メモ(work/)
- 着手前とセッション開始時に `ls work/` を見る。ルールは work/README.md に書く

## タスク管理
- 未着手と保留は GitHub Issues で管理する。リポジトリは各作品の CLAUDE.md に書く
- Issue の新規作成は提案して承認をもらってから行う
- Issue に関わるコミットには、一部を直したなら `Refs #N`、全部を直したなら `Closes #N` を書く
- Issue の本文には変わらないこと(目的、受け入れ条件、正典 docs へのリンク)だけを書く。現状・方針・経緯は日付と SHA を付けたコメントにする。古いコメントは直さず、新しいコメントを足す
- コミット後にビルドとテストで確認がとれたら、SHA 付きでコメントを残す。全部直っていればクローズする

## コードの規約

### 命名(C# 標準・Unity 慣例)
- クラス・構造体・enum・interface・メソッド・プロパティ・イベント: PascalCase(例: `TrackSegment`, `CalculateCurvature`)
- interface は先頭に `I` を付ける(例: `IDamageable`)
- private フィールド: `_camelCase`(先頭にアンダースコア)。インスペクタに出すものは `[SerializeField] private` にして、public フィールドにしない
- ローカル変数と引数: camelCase
- 定数(const / static readonly): PascalCase(`k` の接頭辞は付けない)
- 名前空間: PascalCase。フォルダ構成に合わせる(例: `Game.Track`)
- ファイル名: 型名と一致させる(MonoBehaviour は Unity の制約でも必須)
- 1ファイルに主要な型は1つ。小さく関連の深い型は同じファイルにまとめてよい

### 構造
- 1メソッドが約150行、1ファイルが約400行を超えたら、機能を足す前に責務の分割を考える
- データ(ScriptableObject や純粋なクラス)、ロジック、表示(MonoBehaviour や UI)、入出力を1つのクラスに混ぜない。ロジックは MonoBehaviour に依存しない純粋な C# クラスに切り出して、テストしやすくする
- 型変換、検索、キャッシュ、オブジェクトプールなどを書く前に、同じような実装がすでにないか探す。近いが合わないものは、コピーせずに既存側を広げるか、共通部分を切り出す
- 同じ判定を複数の場所で計算しない。種類ごとの違いは分岐でなく表(ScriptableObject や Dictionary)で持つ
- 実装を終えたら、報告の前に「重複」と「散らし」を自分で見直す

### Unity 固有
- 調整パラメータ(速度、距離、色など)は、定数を直書きせずに ScriptableObject か `[SerializeField]` で持つ。不変の値だけを `const` にする
- 入力には新 InputSystem(`UnityEngine.InputSystem`)を使う。`UnityEngine.Input` は使わない(例: `Mouse.current.leftButton.wasPressedThisFrame`、`Keyboard.current.spaceKey.wasPressedThisFrame`)
- `Find`、`FindObjectOfType`、`GameObject.FindWithTag` などの Find 系メソッドは原則使わない。参照はインスペクタの `[SerializeField]` か依存性注入で渡す
- `Update` / `FixedUpdate` / `LateUpdate` の中で、`GetComponent`、`Camera.main` を毎フレーム呼ばない。`Awake` か `Start` でキャッシュする
- 毎フレーム呼ばれる処理で、ヒープ割り当て(`new`、LINQ、文字列連結、ラムダのキャプチャ、boxing)を出さない。`List<T>` などは再利用する
- タグの比較には `CompareTag` を使う。アニメータやシェーダのプロパティ名は、`Animator.StringToHash` や `Shader.PropertyToID` で ID にして持つ
- Unity オブジェクトの null 比較には `== null` か暗黙の bool を使い、`?.` と `??` は使わない(破棄済みのオブジェクトを検出できないため)
- コルーチンと async の使い分けは、既存のコードに合わせる。async を新しく入れるときは、キャンセル(`destroyCancellationToken` など)を必ず考える
- アセンブリ定義(asmdef)で、ランタイム、エディタ、テストを分ける。エディタ専用のコードは `Editor/` フォルダか `#if UNITY_EDITOR` で隔てる
- `.meta` ファイルは必ずコミットする。アセットの移動とリネームは、Unity エディタか `isuzu-unity-cli` で行い、`.meta` が離れないようにする
- シーンとプレハブの YAML を手で直接編集しない。編集は Unity を通して行う

### 例外処理とログ
- 例外を何もせずに捨てる `catch` を書かない。ログに出すか、呼び出し側へ返す
- `Debug.Log` は、確認が終わったら消す。残すものは `LogWarning` と `LogError` で区別して出す

### コメントとテスト
- コメントに、Issue 番号、日付、docs のパスを書かない。「なぜ」と前提を書く
- 公開 API には `///` の XML ドキュメントコメントを付ける
- テストは Unity Test Framework(NUnit)で書く。ロジックは EditMode テスト、MonoBehaviour や物理が絡むものは PlayMode テストにする
- テストは壊れると広く響く構造的な不具合のためだけに残す。軽いバグは既存のテストファイルにケースを足す。新しいテストファイルを作る前に、同じ範囲のテストがないか確かめる

## ビルドとテスト
- Unity エディタでこのプロジェクトを開いた状態で、`isuzu-unity-cli` を使う
  - コンパイル: `isuzu-unity-cli verify`(エラーは前後のソース行つきで出る)
  - コンパイルと対象テスト: `isuzu-unity-cli verify --test --filter '<正規表現>'`
  - テストだけ: `isuzu-unity-cli verify --no-compile --test --filter '<正規表現>'`
  - コンソールのエラー: `isuzu-unity-cli call console_read_logs --type 'error,warning' --limit 30`
- 成否は終了コードで判断する。ログはエラー行だけに絞って読む
- テストは対象を絞って回す。全件は Issue を閉じるときに1回だけ回す
- ドキュメントだけの変更ではビルドもテストも回さない

## サブエージェント
- 探索は `Explore`、設計とレビューの相談は `advisor`、実装は `implementer`、機械的な作業は `worker` に任せる。詳細は docs/DELEGATION.md に書く
- 設計判断と仕様の解釈はメインが決める。トレードオフがあるときは、先に `advisor` に相談する
- 数行から1ファイルまでの修正は委譲せずに自分で直す
