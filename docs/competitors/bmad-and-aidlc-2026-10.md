---
specdojo:
  id: research:competitors-bmad-and-aidlc-2026-10
  type: project
  rulebook: none
  status: draft
---

# BMAD・AI-DLC との比較

調べた日: 2026-10-24

## 1. BMAD・AI-DLC との直接競合の比較（2026-10-24）

利用者から「直接の競合は BMAD・AI-DLC ではないか」という指摘を受け、公式文書を確認した。
本節は公開情報からの観測と評価であり、両者を導入して比較実行した結果ではない。
確認時の BMAD 公式サイトの表示版は v6.12.0、AI-DLC Workflows の README の表示版は 2.11.1 である。
参照先は更新されるため、以下を将来の版にも適用できる固定的な評価とはしない。

### 1.1. 競合の捉え直し

比較の起点を「同じ機能を持つか」だけでなく「同じ目的のために利用者がどちらを採用するか」に置く。

| 対象                       | 主に重なる領域                                   | 比較上の位置づけ                                  |
| -------------------------- | ------------------------------------------------ | ------------------------------------------------- |
| BMAD Method                | 要件・設計・成果物・専門 agent・承認・実装・検証 | 開発方式全体の直接競合                            |
| AI-DLC                     | AI と人の役割分担、工程、判断と実行の管理        | 方法論と、その実装である Workflows を含む直接競合 |
| Gas Town / Gas City        | agent の実行・並列化・作業管理・統合             | 主に exec 層の競合                                |
| Spec Kit / OpenSpec / Kiro | 仕様から計画・実装へつなぐ流れ                   | 仕様駆動の領域での競合                            |

Gas Town との思想の対比は [PJR-Q3W9](https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-q3w9-gastown-design-philosophy.md) に残す。
それだけから SpecDojo 全体の差別化を導かず、BMAD・AI-DLC を比較の中心に加える。

### 1.2. BMAD Method

BMAD は、専門 agent と workflow を既存の AI coding tool に組み込み、企画・要件・設計から実装・検証までを扱う。
公式の説明は、人が専門的判断を担い、AI が進行を支援することを重視する。
計画と判断をファイルに残すため、「文書を介して人と agent が仕事を引き継ぐ」という点で SpecDojo と重なる。

**直接競合となる理由**: 利用者が要件と設計を明示し、専門的な役割を使い分けて開発を進めたいとき、両者は代替候補になる。
「SpecDojo は上流、競合は実装」という対比だけでは BMAD との差を説明できない。
また BMAD の公式ドキュメントは、計画支援だけの利用や小さな変更からの開始も案内している。
段階的に導入できることも SpecDojo だけの利点には数えない。

### 1.3. AI-DLC と AI-DLC Workflows

AWS の AI-DLC は、Inception・Construction・Operations を通じた人と AI の協働を示す方法論である。
方法論の解説と、実行可能な実装である `awslabs/aidlc-workflows` は区別して比較する。
従来の 3 フェーズの説明だけで、現在の Workflows の構成を言い尽くしたものとはしない。

確認した Workflows の README は、複数の coding tool 上で共通の engine を動かし、依頼に応じて workflow を選び、
不足する判断を人に尋ね、承認ゲートで停止する構成を示している。永続的な状態と監査履歴も掲げる。
したがって、AI-DLC を「考え方だけ」、SpecDojo を「実行できる仕組み」として分けるのは不適切である。
また AWS が提供するという理由だけで、方法論全体を AWS 専用・特定 IDE 専用とは扱わない。

**直接競合となる理由**: AI 開発の工程、判断、成果物、実行と検証を接続する目的が重なる。
SpecDojo の対話型オーケストレーターと exec・記帳の領域も比較が必要である。

### 1.4. 共通点と差別化の候補

| 比較軸                 | BMAD・AI-DLC との比較からの評価                       | SpecDojo で追加検証する点                        |
| ---------------------- | ----------------------------------------------------- | ------------------------------------------------ |
| 人の判断と承認         | 両者も重視しており、承認を挟むだけでは差別化しない    | 判断主体と根拠を後から追えるか                   |
| 文書と成果物           | 両者も開発の文脈を成果物として残す                    | 成果物同士の関係と変更影響をどこまで扱えるか     |
| 専門 agent と workflow | 役割分担と工程の構造化は共通する                      | 引き継ぎの欠落や再開時の手戻りを減らせるか       |
| 実行・検証・履歴       | 両者を実装・レビューまで含めて比較する必要がある      | register と exec の接続、再開・統合の実用上の差  |
| 型と品質の維持         | kata の種別分離と grade は比較すべき構造上の特徴      | 両者の拡張・品質評価と同一条件で比べたときの効果 |
| 計画の導出             | catalog・timeline・CPM による schedule は差の候補     | 両者の計画・追跡方式に対し、維持負担に見合うか   |
| 導入負担               | BMAD にも小さく開始する導線があり、軽さを独占できない | 最初の成果までの時間、設定量、継続利用の負担     |

「両者にない」と断定できる機能差は、今回の公開文書の確認だけでは確定しない。
kata・登録簿・catalog／schedule・grade の接続は SpecDojo の特徴として説明できるが、
競合より高い品質や低いコストを実現するという優位性は未検証である。

### 1.5. 既存の評価への影響と確かめ方

「[v0.3.0 の機能と SDD のツールの比較（2026-10-08）](spec-driven-tools-2026-10.md)」 と 「[設計文書・判断の記録・文書の維持の領域の比較（2026-10-08）](spec-driven-tools-2026-10.md)」 の「上流」「一つにつないだものは見つからなかった」という評価は、BMAD・AI-DLC を含む結論へ一般化しない。
同様に、Git 管理の文書、人による承認、専門 agent、判断の記録、段階的導入をそれぞれ単独の独自性とはしない。
[prj-comparison-of-alternatives](https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/020-project-definition/prj-comparison-of-alternatives.md) にある BMAD の責務重複による非採択は併用の判断であり、
利用者にとって代替候補となるかという競合の判断とは別である。

次に比較実行するなら、同じ小規模の変更と既存プロジェクトへの変更を題材にし、
入力・完了条件・利用モデル・検証条件をそろえる。導入から最初の成果までの時間、
人が補った判断、要件から検証までの追跡可能性、変更後の文書の整合性、再開の容易さ、維持工数を測る。
本 note の追記によって採用方式や位置づけを正式に変更したものとはせず、結果を位置づけと導入戦略の判断材料にする。

参照した一次情報（2026-10-24 確認）:

- BMAD Method 公式の方式説明: <https://www.bmadcode.com/method>
- BMAD Method 公式ドキュメント: <https://docs.bmad-method.org/>
- AWS の AI-DLC 方法論の解説: <https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/>
- AI-DLC Workflows 公式リポジトリ: <https://github.com/awslabs/aidlc-workflows>
