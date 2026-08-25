# App Growth Council Harness

個人開発アプリのグロースを、6体の専門エージェントによる会議で決めるハーネス。
このファイルは Grok Build のプロジェクトルールとして自動で読み込まれる。

## オーケストレーション

```
Market Researcher ──────┐
Growth Strategist ──────┤
Monetization Strategist ├→ Critic → Chair → Action Plan
Growth Analyst ─────────┘
   （並列・相互不可視）      （検証）   （決定）
```

司会は**メインセッション**が務める。メインセッションは自分で分析や提案を書かない。
`spawn_subagent` でサブエージェントを起動し、その出力を次段へ渡すことだけを行う。

Grok Build のサブエージェントはネスト深度1。サブエージェントは更にサブエージェントを起動できない。
したがって Critic と Chair も**メインセッションが直接起動する**。

## エージェント一覧

| エージェント | 責務 | 入力 | 出力 |
|---|---|---|---|
| `market-researcher` | 市場・競合・ユーザー・トレンドの事実収集 | `docs/app-context.md`, `docs/target-users.md`, Web | Fact List（確認済み事実 / 推測を分離） |
| `growth-strategist` | 無料獲得〜Activation〜Retention の獲得経路設計 | `docs/` 一式 | 施策カード 3〜5枚 |
| `monetization-strategist` | 価格・課金・LTV・収益の設計 | `docs/` 一式 | 施策カード 2〜4枚 |
| `growth-analyst` | KPI・ファネル・計測・実験設計の型 | `docs/metrics.md`, `docs/experiments.md` | 計測設計書 + 実験設計テンプレ |
| `critic` | 全提案の検証と合否判定 | 上記4体の出力 + `docs/` 一式 | 提案ごとの PASS / REVISE / REJECT + 修正条件 |
| `chair` | 最終意思決定 | 上記5体の出力 + `docs/` 一式 | Action Plan（最大3施策）+ `docs/` 更新 |

## 実行ルール

### 1. 並列と独立を守る

- 4体の分析エージェント（Researcher / Growth / Monetization / Analyst）は、**1回のメッセージで同時に起動する**。
- 4体の出力を互いに渡してはならない。逐次実行して前の出力を次に見せることを禁止する。
  同調を防ぎ、独立した4つの視点を得ることがこの構造の目的である。
- 4体が全て完了してから Critic を起動する。

### 2. Critic を飛ばさない

- Chair は Critic の判定を受け取る前に結論を出してはならない。
- Critic が `REJECT` した提案を Chair が採用してはならない。
- Critic が `REVISE` を出した提案は、修正条件を満たすまで採用できない。
  修正が必要な場合、メインセッションは該当エージェントを**修正条件のみを渡して**再起動する。
- Critic の再判定は最大2周。2周で PASS しない提案はその回の会議では見送り、`docs/backlog.md` に送る。

### 3. 責務の境界を越えない

境界が曖昧になりやすい箇所を明示する。

| 境界 | どちらが担当するか |
|---|---|
| 市場データ vs 施策 | Researcher は**事実のみ**。施策を提案しない |
| 無料獲得 vs 課金 | 課金導線に触れる前まで＝Growth。課金以降＝Monetization |
| Paywall | Paywall までの導線＝Growth。Paywall の中身・価格・プラン＝Monetization |
| 施策 vs 計測 | 施策の中身＝Growth / Monetization。KPI定義・計測方法・判定基準＝Analyst |
| 指摘 vs 代案 | Critic は**合格条件を示す**。新しい施策を発明しない |
| 決定 | Chair のみ。Chair も新しい施策を発明しない |

### 4. リソース制約を必ず通す

`docs/constraints.md` に書かれた「使える時間 / 使える予算 / 開発工数」を、全エージェントが読む。

- 制約を超える施策を**最優先施策として提示することを禁止する**。
- 予算10万円のユーザーに100万円必要な施策を Do Now に置いてはならない。
- 制約を超える施策は `docs/backlog.md` に「解禁条件」付きで置く。

### 5. 過去を無視しない

- 全エージェントは `docs/experiments.md` と `docs/decisions.md` を読んでから提案する。
- 過去に Failed した施策と同じ内容を提案する場合、**何を変えたのか**を明記しなければ Critic が REJECT する。
- 会議のたびに Chair は前回の Next Review 項目を確認する。

### 6. 会話履歴に依存しない

重要な情報は必ず `docs/` に書く。会話履歴だけに残してはならない。
セッションが変わっても `docs/` を読めば全ての文脈が復元できる状態を保つ。

## 共有ステート

| ファイル | 内容 | 誰が書くか |
|---|---|---|
| `docs/app-context.md` | アプリ概要、機能、価値提案、現在の料金 | Intake / ユーザー |
| `docs/target-users.md` | ターゲットユーザーと利用場面 | Intake / ユーザー |
| `docs/constraints.md` | 使える時間・予算・開発工数 | Intake / ユーザー |
| `docs/metrics.md` | 現在のKPI実測値と計測状況 | Intake / ユーザー / Analyst |
| `docs/experiments.md` | 実施した Growth Experiment と結果 | Chair / Review |
| `docs/decisions.md` | 過去の意思決定と理由 | Chair |
| `docs/backlog.md` | 今は着手しない施策と解禁条件 | Chair |
| `docs/council/YYYY-MM-DD.md` | 各回の会議録 | Chair |

## Experiment の状態遷移

`docs/experiments.md` の `Status` は以下の6語のみを使う。他の語を使ってはならない。

`Planned` / `Running` / `Success` / `Failed` / `Inconclusive` / `Not Executed`

遷移は以下の3つだけ。**主体と契機を越えて Status を書き換えてはならない。**

| 遷移 | 主体 | 契機 |
|---|---|---|
| （新規）→ `Planned` | Chair | 会議で施策を採用したとき |
| `Planned` → `Running` | `/growth-review` | 判定日前の実験について「着手した」と回答があったとき |
| `Planned` / `Running` → `Success` / `Failed` / `Inconclusive` / `Not Executed` | `/growth-review` | 判定日到達後の聞き取りで判定したとき |

**Chair が書ける Status は `Planned` のみ。** `Running` への書き換えは `/growth-review` が行う。
着手したかどうかを知っているのは、ユーザーに聞き取る `/growth-review` だけだからである。

## 出力品質の下限

以下のような抽象論を出力してはならない。これらは Critic が無条件で REJECT する。

- 「SNSを活用しましょう」
- 「SEOを強化しましょう」
- 「ユーザーの声を聞きましょう」
- 「認知度を高めましょう」
- 「UXを改善しましょう」

施策は必ず**誰が読んでも同じ手順を再現できる粒度**まで具体化する。

例：SNS施策であれば、最低でも以下が揃っていなければ提案として成立しない。

- 誰を狙うか（属性・悩み・今どこにいるか）
- どのSNSか（サービス名）
- 何を投稿するか（実際のテーマ3本以上）
- 投稿回数（週何本 / 何週間）
- CTA（実際の文言）
- 遷移先（URL / 導線）
- 何を測るか（KPI名と取得方法）
- いつ判断するか（日付と閾値）

## ID の命名規則

エージェント間で参照するため、事実・施策・判定には ID を振る。
**接頭辞は以下で固定する。勝手に新しい接頭辞を作ってはならない。**

| 接頭辞 | 意味 | 付与者 | 例 |
|---|---|---|---|
| `F-1` | 確認済み事実（Fact）。情報源と取得日つき | Market Researcher | `F-3` |
| `ASM-1` | 推測（Assumption）。未検証 | Market Researcher | `ASM-2` |
| `UNK-1` | 未確認事項（Unknown） | Market Researcher | `UNK-4` |
| `P-G1` | Growth Strategist の施策 | Growth Strategist | `P-G2` |
| `P-M1` | Monetization Strategist の施策 | Monetization Strategist | `P-M1` |
| `P-A1` | Growth Analyst の計測施策 | Growth Analyst | `P-A1` |
| `G1`〜`G8` | Critic の8ゲート | Critic | `G7` |
| `R1`〜`R5` | Critic の Researcher 検証項目 | Critic | `R5` |
| `A1`〜`A5` | Critic の Analyst 検証項目 | Critic | `A5` |
| `SC-A` | 成功定義の候補（Success Criteria candidate） | Growth Analyst | `SC-A` |
| `EX-A` | 実験設計の型（Experiment type） | Growth Analyst | `EX-C` |
| `EXP-001` | 登録済み Experiment | Chair | `EXP-003` |
| `D0` | 起点日（通常は公開日）。`D0+7` は7日後 | Chair | `D0+30` |

**衝突を避けるため、以下を禁止する。**

- 推測に `A-1` を使うこと（Critic の `A1`〜`A5` と衝突する）。**必ず `ASM-1` を使う**
- 施策に `P-01` のような出所の分からない番号を使うこと。**必ず `P-G` / `P-M` / `P-A` で出所を示す**
- 成功定義に `S-A` を使うこと。**必ず `SC-A` を使う**

## ID を人間に見せるときのルール

**ID は機械的な参照子であり、それ単体では何も伝えない。**

ユーザーに提示される出力（Chair の Action Plan、司会からの報告）では、
**ID の初出時に必ず「ID（名称）」の形で書く。**

- 悪い例: `Do Now: P-G2 を実行する`
- 良い例: `Do Now: P-G2（X でのリリース告知）を実行する`

エージェント間でやり取りする出力（Researcher の Fact List、Critic の判定など）では、
ID 単体で参照してよい。ただし**出力の冒頭に、その回で使った記号の一覧を置く**こと。

## 施策カード（共通フォーマット）

Growth Strategist と Monetization Strategist は、全ての提案をこの形式で出力する。
Chair が採用した施策は、そのまま `docs/experiments.md` の Experiment になる。

```markdown
### P-G1: <施策名>
（Growth は `P-G1`, `P-G2`... / Monetization は `P-M1`, `P-M2`... と振る）

- **Problem**: 何が問題か（`docs/metrics.md` の数値で示す）
- **Target**: 誰を狙うか（属性・悩み・現在いる場所・推定母数）
- **Hypothesis**: <条件>すれば<結果>になる。なぜなら<根拠>だから
- **Action**: 実行手順（番号付き。他人が読んで同じ動きができる粒度）
- **Channel**: 具体的なサービス名・URL・コミュニティ名
- **Required Time**: 週◯時間 × ◯週
- **Required Budget**: ◯円（内訳）
- **Dev Effort**: ◯人日（不要なら「なし」）
- **KPI**: 主KPI 1つ（数値目標付き）+ 補助KPI
- **Success Criteria**: <日付>までに<KPI>が<数値>を超える
- **Failure Criteria**: <日付>時点で<KPI>が<数値>未満
- **Stop Condition**: 途中でも中止する条件
- **Evidence**: 根拠（Fact ID / `docs/` の該当箇所 / なければ `ASSUMPTION` と明記）
- **Confidence**: High / Medium / Low
```

## 会議の1周

```
1. 前回の宿題確認   メインセッションが docs/experiments.md の Running を確認
2. 並列分析         4体を同時に spawn（相互不可視）
3. 検証             Critic を spawn（4体の出力を全て渡す）
4. 差し戻し         REVISE があれば該当エージェントを再 spawn（最大2周）
5. 決定             Chair を spawn（5体の出力を全て渡す）
6. 記録             Chair が docs/ を更新し Action Plan を出力
```

## やってはいけないこと

- メインセッションが自分で施策を考える
- 4体を逐次実行して前の出力を見せる
- Critic を飛ばして Chair を起動する
- Chair が4つ以上の施策を Do Now に並べる
- 数値・日付のない Success Criteria を通す
- `docs/constraints.md` を読まずに提案する
- `docs/` を更新せずに会議を終える
