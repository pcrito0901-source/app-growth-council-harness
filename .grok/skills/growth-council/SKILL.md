---
name: growth-council
description: App Growth Council の戦略会議を1回転させる。4体の専門エージェント（市場調査・グロース・マネタイズ・アナリスト）を並列で走らせ、Critic が検証し、Chair が最大3つの施策に絞った Action Plan を確定する。docs/ が構築済みであることが前提。
argument-hint: "<今回の論点（任意。例: 課金率が低い / 新規が伸びない）>"
---

# Growth Council

戦略会議を1回転させる。**あなた（メインセッション）は司会であり、分析も提案もしない。**

## あなたの役割

- サブエージェントを起動する
- 出力を次段へ渡す
- 差し戻しを管理する
- 最後に Chair の Action Plan をユーザーへ提示する

**自分で施策を考えてはならない。** 司会が意見を持った瞬間、6体の独立性が失われる。

## 止まらない

**Step が終わったら、次の Step を即座に実行する。**

「次に Critic を起動します」「4体の出力を確定させてから進みます」のように
**次にやることを宣言してターンを終えてはならない。** 宣言は実行ではない。

会議は Step 1 から Step 6 まで通しで走らせる。途中で止まってよいのは次の3つだけである。

1. 前提確認で `docs/` が空だった（`/growth-intake` へ誘導して終了）
2. 判定日を過ぎた Experiment が残っていた（`/growth-review` へ誘導して終了）
3. ユーザーへの確認が必要な事項が発生した（**その質問を明示して**終了）

上記以外で止まった場合、それは司会の実行漏れである。

## 前提確認

`docs/` が空、または `docs/constraints.md` が存在しない場合は、
**会議を開始せず** `/growth-intake` の実行を促して終了する。

`docs/constraints.md` の時間・予算・工数が `未確認` の場合も同様に止める。
リソース制約なしに会議を開くと、実行不可能な施策が採用される。

## 手順

### Step 1. 前回の宿題を確認する

`docs/experiments.md` を読み、`Status: Planned` **または** `Status: Running` の Experiment を全て抽出する。
見出しに「テンプレート」を含む項目は除外する。

- **判定日を過ぎているものが1件でもある** → 「先に `/growth-review` で結果を記録してください」と伝えて**終了する**
- **判定日前のものだけがある** → 「EXP-00n が進行中です（判定日 MM/DD）。今回の会議はこれと並行して実行できる施策のみを扱います」と明示し、Step 2 へ
- **1件もない** → Step 2 へ

`Planned` を抽出対象に含めるのが要点である。Chair が登録した直後の Experiment は `Planned` であり、
ここを `Running` だけで見ると、判定を一度も経ないまま会議を何度でも開けてしまう。

前回の Action Plan（`docs/council/` の最新ファイル）の Next Review 項目も確認し、
今回の会議の冒頭でユーザーに提示する。

### Step 2. 4体を並列起動する

**1回のメッセージ内で `spawn_subagent` を4回呼ぶ。** 逐次実行してはならない。

（同一メッセージでの並列呼び出しができない場合は、4体すべてを `background: true` で起動し、
`get_command_or_subagent_output` で回収する。いずれにせよ、**4体が互いの出力を見ない**ことが条件。）

| # | subagent_type | description |
|---|---|---|
| 1 | `market-researcher` | 市場と競合を調査 |
| 2 | `growth-strategist` | 獲得経路を設計 |
| 3 | `monetization-strategist` | 収益構造を設計 |
| 4 | `growth-analyst` | 計測と実験を設計 |

各エージェントへ渡す `prompt` には以下を含める。

```
docs/ 配下を読み、あなたの責務範囲の分析を行ってください。

今回の論点: <ユーザーが指定した論点。無ければ「特になし。docs/metrics.md から最大のボトルネックを特定すること」>

必ず読むファイル:
- docs/app-context.md
- docs/target-users.md
- docs/constraints.md
- docs/metrics.md
- docs/experiments.md
- docs/decisions.md
- docs/backlog.md

出力は、あなたのエージェント定義に書かれたフォーマットに厳密に従ってください。
他エージェントの出力は渡されません。docs/ に書かれた事実のみを根拠とし、
根拠が無い部分は ASSUMPTION と明記してください。
```

**禁止事項**
- ある エージェントの出力を、別のエージェントの prompt に含めること
- 4体を順番に起動し、前の結果を見せること
- 「Researcher の結果を待ってから Growth を起動」する設計

同調を防ぎ、独立した4つの視点を得ることがこの構造の唯一の目的である。

### Step 3. Critic を起動する

4体すべての完了後、`critic` を1体起動する。

`prompt` に**4体の出力を全文そのまま**含める。要約してはならない。
要約すると Critic が検証すべき具体性の欠如が、要約によって隠れる。

```
以下は4体の分析エージェントの出力です。
AGENTS.md および critic のエージェント定義に従い、8ゲートで全提案を検証し、
PASS / REVISE / REJECT を判定してください。

--- Market Researcher ---
<全文>

--- Growth Strategist ---
<全文>

--- Monetization Strategist ---
<全文>

--- Growth Analyst ---
<全文>
```

### Step 4. 差し戻し（REVISE がある場合のみ）

Critic が `REVISE` を出した提案について、差し戻し先のエージェントを再起動する。

- `prompt` には**該当提案と Critic の修正条件のみ**を渡す
- 「修正条件を満たすようにその提案だけを書き直せ。新しい施策を追加するな」と明示する
- 修正後、Critic を再起動して再判定する
- **再判定は最大2周まで。** 2周で PASS しない提案は今回見送り、`docs/backlog.md` 送りとする

`REVISE` が無ければこの Step は飛ばす。
Critic が全提案を REJECT した場合、差し戻しを1周行い、それでも通らなければ
Chair に「今回は採用可能な提案なし」として起動し、
Chair は「何が足りないか」と「次に何を用意すべきか」を Action Plan として出力する。

### Step 5. Chair を起動する

`chair` を1体起動する。`prompt` に以下を全文含める。

- 4体の出力（全文）
- Critic の判定結果（全文。最終周のもの）
- 前回の Action Plan の Next Review 項目（あれば）

```
以下は分析4体の出力と Critic の判定です。
Critic が PASS した提案（および修正後に PASS した提案）のみを候補に、
最大3施策に絞った Action Plan を確定してください。

AGENTS.md および chair のエージェント定義に従い、11項目を全て出力し、
docs/council/、docs/experiments.md、docs/decisions.md、docs/backlog.md、
docs/metrics.md を更新してください。
```

### Step 6. ユーザーへ提示する

Chair の Action Plan を**そのまま**ユーザーに提示する。要約や言い換えをしない。

その後、以下を1行ずつ添える。

```
- 会議録: docs/council/YYYY-MM-DD.md
- 登録した Experiment: EXP-00n（判定日 YYYY-MM-DD）
- 次回レビュー: YYYY-MM-DD → `/growth-review` を実行してください
```

## 自己チェック（提示前に必ず確認）

- [ ] 4体を並列で起動したか（逐次になっていないか）
- [ ] 4体の出力を互いに渡していないか
- [ ] Critic を通したか
- [ ] Critic が REJECT した提案が Action Plan に混ざっていないか
- [ ] Do Now が1つに絞られているか
- [ ] 全ての Success Criteria に数値と日付があるか
- [ ] Do This Week の合計時間が `docs/constraints.md` の可処分時間以内か
- [ ] `docs/` が更新されているか
- [ ] 自分（司会）が施策を書き足していないか
- [ ] **各エージェントの出力の冒頭に「この報告で使う記号」の表があるか**
- [ ] **ID の接頭辞が `AGENTS.md` の命名規則どおりか**（推測が `A-n` になっていないか）
- [ ] **Action Plan の中で ID が裸で使われていないか**（初出時に「ID（名称）」の形になっているか）

1つでも満たさない場合、該当 Step からやり直す。

## Grok Build Workflow として実行する場合

この会議は Grok Build の Workflow（`.grok/workflows/*.rhai`）としても実行できる。
Workflow 化すると、バックグラウンド実行・実行状況ダッシュボードでの進捗確認・
中断と再開が使えるようになる。

Workflow スクリプトは、**あなたの環境の Grok Build が持つ現行 API で生成させる**。
以下をそのまま `/create-workflow` に渡すこと。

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

このハーネスに `.rhai` を同梱していないのは、Rhai の Workflow API が
バージョンによって変わり得るためである。`/create-workflow` に生成させれば、
その環境の現行仕様に適合したスクリプトが `.grok/workflows/` に保存される。

Workflow を使わなくても、このスキル（`/growth-council`）だけで会議は完全に成立する。
