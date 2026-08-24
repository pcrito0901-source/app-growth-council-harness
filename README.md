# App Growth Council Harness

個人開発アプリのグロースを、6体の専門AIエージェントによる会議で決めるハーネス。
**Grok Build 向け。** Claude Code でも動く。

```
Market Researcher ──────┐
Growth Strategist ──────┤
Monetization Strategist ├→ Critic → Chair → Action Plan
Growth Analyst ─────────┘
   （並列・相互不可視）      （検証）   （決定）
```

## 1. これは何か

「集客どうしよう」を、**明日の朝にやることが1つ決まっている状態**まで持っていくための仕組み。

AIに集客を相談すると、たいてい「SNSを活用しましょう」「SEOを強化しましょう」が返ってくる。
このハーネスは、その手の抽象論が**構造的に出力できない**ように作られている。

- 4体が**互いの意見を見ずに**並列で分析する（同調を防ぐ）
- Critic が全提案を**8つのゲート**で検証し、根拠・ターゲット・手順・KPI・成功条件・
  コスト・リソース適合・過去実験のいずれかが欠けていれば不合格にする
- Chair が Critic を通った提案から**最大3つ**に絞り、日付と数値の入った Action Plan を出す
- 施策は全て Experiment として記録され、**次回の会議で必ず参照される**

Chair が必ず出力するもの：

| 項目 | 内容 |
|---|---|
| Current Situation | 現状（数値） |
| Biggest Bottleneck | 最大のボトルネック（1つ） |
| Most Important Hypothesis | 最重要仮説（1つ） |
| **Do Now** | 今日この後やること（**1つだけ**） |
| **Do This Week** | 今週やること（合計時間つき） |
| **Do Next** | 次にやること（着手条件つき） |
| **Do Not Do Yet** | 今はやらないこと（解禁条件つき） |
| Metrics to Track | 計測する指標 |
| Success Criteria | 成功条件（数値 + 日付） |
| Stop Conditions | 中止条件 |
| Next Review | 次回レビュー日 |

### 6つのエージェント

| エージェント | 責務 | 責務外 |
|---|---|---|
| **market-researcher** | 市場・競合・ユーザー・トレンドの事実収集。確認済み事実と推測を分離 | 施策の提案 |
| **growth-strategist** | 獲得・SNS・SEO・ASO・Referral・Community・Partnership・PLG・Activation・Retention | 価格と課金 |
| **monetization-strategist** | 価格・サブスク・フリーミアム・トライアル・Paywall・ARPU・LTV・売上 | 流入経路の設計 |
| **growth-analyst** | KPI・ファネル・CAC・LTV・CVR・実験設計。データ不足なら「まず何を測るか」を決める | 施策の提案 |
| **critic** | 全提案を8ゲートで検証し PASS / REVISE / REJECT と修正条件を出す | 代案の提示 |
| **chair** | 最終決定。最大3施策に絞り Action Plan を確定、`docs/` を更新 | 新しい施策の発明 |

## 2. どう導入するか

### Grok Build（推奨）

自分のアプリのリポジトリに、このリポジトリの `.grok/`、`AGENTS.md`、`docs/` をコピーする。

```bash
git clone https://github.com/pcrito0901-source/app-growth-council-harness.git
```

```bash
cp -r app-growth-council-harness/.grok app-growth-council-harness/docs app-growth-council-harness/AGENTS.md /path/to/your-app/
```

既に `AGENTS.md` がある場合は、上書きせず**中身を追記**するか、
このハーネスを**専用の別リポジトリ**として運用する（アプリのコードと混ぜなくても動く）。

読み込まれているか確認する：

```bash
grok inspect
```

`.grok/skills/` の3スキルと `AGENTS.md` が出れば導入完了。

`grok inspect` が列挙するのは rules / skills / plugins / hooks / MCP servers で、
エージェントは含まれない。6体を確認したい場合は `/agents` モーダルを開く。

### Claude Code

エージェントとスキルの置き場所だけが違う。

```bash
mkdir -p /path/to/your-app/.claude
```

```bash
cp -r app-growth-council-harness/.grok/agents app-growth-council-harness/.grok/skills /path/to/your-app/.claude/
```

```bash
cp app-growth-council-harness/AGENTS.md /path/to/your-app/CLAUDE.md
```

```bash
cp -r app-growth-council-harness/docs /path/to/your-app/
```

`docs/` のコピーを省略しないこと。`/growth-council` は `docs/constraints.md` が無いと
会議を開始しない。また `docs/experiments.md` の Status 語彙表が失われると、
Chair が状態遷移表にない語を書いても検出できなくなる。

エージェント定義の frontmatter は `name` / `description` / `model: inherit` のみを使っており、
Grok Build と Claude Code の両方で動く。

## 3. 最初に何をするか

**いきなり施策を聞かない。** まず情報を集める。

```
/growth-intake
```

5ブロックの質問に答えると `docs/` が構築される。

1. アプリのこと（機能・価値提案・料金）
2. ユーザーのこと（属性・悩み・実際の声）
3. **使えるリソース（時間・予算・開発工数）** ← ここが最重要
4. 今の数字（分からなければ「分からない」でよい）
5. これまでの経緯（試したこと・やめたこと）

数字が1つも無くても構わない。Growth Analyst が「まず何を測るべきか」を設計する。

ただし**リソース（3番）だけは必ず答える**。ここが空だと会議は始まらない。
予算10万円の人に100万円の施策を出さないための唯一の歯止めがこれである。

## 4. 普段どう使うか

```
/growth-council
```

これだけ。1回転で以下が走る。

```
1. 前回の宿題確認    実行中の Experiment があれば先に判定する
2. 並列分析          4体を同時起動（互いの出力を渡さない）
3. 検証              Critic が8ゲートで判定
4. 差し戻し          REVISE があれば該当エージェントを再起動（最大2周）
5. 決定              Chair が最大3施策に絞る
6. 記録              docs/ を更新し Action Plan を出力
```

論点が決まっているなら渡してもよい。

```
/growth-council 課金率が0.4%で頭打ちになっている
```

出力された Action Plan の **Do Now を今日やる**。それだけで良い。

## 5. 週次でどう運用するか

```
月曜   /growth-review    先週の Experiment の結果を記録・判定する
       /growth-council   次の1週間の Action Plan を確定する
火〜日  Do Now / Do This Week を実行する
```

`/growth-review` で必ず聞かれるのが**実績時間**。
見積もり5時間の施策が実際11時間かかったなら、`docs/constraints.md` の見積もり係数を上げる。
これを繰り返すと、Chair の出す計画が実行可能な粒度に収束していく。

`/growth-council` は、判定日を過ぎた Experiment が残っていると**会議を止めて**
`/growth-review` に誘導する。過去の結果を無視して次を決められない構造になっている。

## ファイル構成

```
your-app/
├── AGENTS.md                       # オーケストレーションルール（Grok Build が自動読込）
├── .grok/
│   ├── agents/
│   │   ├── market-researcher.md
│   │   ├── growth-strategist.md
│   │   ├── monetization-strategist.md
│   │   ├── growth-analyst.md
│   │   ├── critic.md
│   │   └── chair.md
│   └── skills/
│       ├── growth-intake/SKILL.md   # 初回インタビュー
│       ├── growth-council/SKILL.md  # 戦略会議
│       └── growth-review/SKILL.md   # 週次レビュー
└── docs/
    ├── app-context.md               # アプリ概要・機能・価値提案・料金
    ├── target-users.md              # ターゲットユーザーと利用場面
    ├── constraints.md               # 使える時間・予算・開発工数
    ├── metrics.md                   # 現在のKPI
    ├── experiments.md               # 実施した Experiment と結果
    ├── decisions.md                 # 過去の意思決定
    ├── backlog.md                   # 今後検討する施策と解禁条件
    └── council/
        └── YYYY-MM-DD.md            # 各回の会議録（Chair が生成）
```

重要な情報は全て `docs/` にある。会話履歴が消えても、`docs/` を読めば文脈が復元される。

## Experiment Loop

施策は全て Experiment として扱う。各 Experiment は以下を持つ。

```
Problem / Target / Hypothesis / Action / Channel /
Required Time / Required Budget / KPI /
Success Criteria / Failure Criteria / Stop Condition /
Result / Learning / Next Action
```

```
Chair が採用 → docs/experiments.md に Planned で登録
    ↓
実行（Do Now / Do This Week）
    ↓
/growth-review で実測値を記録 → Success / Failed / Inconclusive / Not Executed を判定
    ↓
Learning を1文で言語化 → docs/experiments.md
    ↓
次回の /growth-council で全エージェントが読む
    ↓
同じ施策を再提案するなら「何を変えたか」の明記が必須（無ければ Critic が REJECT）
```

「まあまあ良かった」で Success にはならない。基準を後から動かすこともしない。
`Not Executed`（着手できなかった）も正式な結果として記録する。
着手できなかった理由は、見積もりか施策選定のどちらかが間違っている証拠であり、
最も価値のある学びになる。

## Critic の8ゲート

提案は以下を1つでも満たさなければ通らない。

| # | ゲート | 不合格の例 |
|---|---|---|
| G1 | 根拠があるか | 出典なしの主張、存在しない Fact ID の引用 |
| G2 | ターゲットが具体的か | 「個人開発者」「20代女性」 |
| G3 | 実施方法が具体的か | 「Xで継続的に発信する」 |
| G4 | KPIがあるか | KPIが3つ並んでいる / 計測されていない |
| G5 | 成功条件があるか | 「反応を見て判断」 |
| G6 | 必要コストが明確か | 時間・予算・工数のいずれかが欠落 |
| G7 | リソースに合うか | `constraints.md` 超過（**他提案との合算も見る**） |
| G8 | 過去の実験を無視していないか | Failed した施策の無言の再提案 |

Critic は「もっと具体的に」とは言わない。
「投稿テーマを3本タイトルレベルで書くこと」という**検証可能な修正条件**を出す。

## Grok Build Workflow として動かす

`/growth-council` だけで会議は完全に成立するが、
バックグラウンド実行や実行状況ダッシュボードでの進捗確認が欲しい場合は Workflow 化できる。

```
/create-workflow App Growth Council の戦略会議。
Phase 1「分析」で market-researcher, growth-strategist, monetization-strategist,
growth-analyst の4エージェントを並列に走らせる（互いの出力を渡さない）。
Phase 2「検証」で critic に4体の出力を全文渡し、提案ごとに
PASS / REVISE / REJECT を判定させる。
Phase 3「決定」で chair に4体の出力と critic の判定を渡し、
最大3施策の Action Plan を確定させて docs/ を更新させる。
各エージェントの指示は .grok/agents/*.md に定義済み。
引数として論点を1つ受け取れるようにする。
```

`.grok/workflows/*.rhai` を**同梱していない**のは意図的である。
Rhai の Workflow API は公開ドキュメントに記載がなく、バージョンによって変わり得る。
`/create-workflow` に生成させれば、その環境の現行仕様に適合したスクリプトが保存される。
（詳細は `.grok/skills/growth-council/SKILL.md` の末尾を参照）

## 前提条件

- [Grok Build](https://docs.x.ai/build) または [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- サブエージェントが有効であること（Grok Build ではデフォルトで有効）
- Web検索が使えると Market Researcher の精度が上がる（無くても動作する）

## 設計上の制約

- Grok Build のサブエージェントは**ネスト深度1**。サブエージェントは更にサブエージェントを
  起動できないため、Critic と Chair もメインセッションが直接起動する構成にしている。
- 分析4体は**1メッセージ内で同時起動**する。逐次実行すると同調が起き、
  4つの独立した視点という設計の前提が崩れる。

## ライセンス

MIT
