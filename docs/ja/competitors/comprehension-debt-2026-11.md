---
specdojo:
  id: research:competitors-comprehension-debt-2026-11
  type: project
  rulebook: none
  status: draft
---

# 理解の負債という課題の一般性と、競合の扱い

調べた日: 2026-11-23・2026-12-24

## 1. 理解の負債という課題の一般性（2026-11-23）

利用者から「理解の負債をなくすことは、シビックテックの文脈を除けば一般的な課題ではないか。競合は取り組んでいないか」という問いを受け、公開情報を確かめた。位置づけの決定は [PJR-Y5RD](https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-y5rd-civic-tech-comprehension-debt.md) にある。

### 1.1. 課題の一般性

理解の負債（comprehension debt）は、2026 年に AI が書くコードの文脈で広く論じられている一般的な課題である。言葉は 2025 年に Jason Gorman が使い始め、2026 年に Addy Osmani や O'Reilly が「システムが持つコードの量と、誰かが理解している量の差」として広めた。2026 年 4 月の論文は、学生のプロジェクトでのたまり方の型を調べ、AI を使った群は作業時間が変わらないのに理解度のテストの点が低かったという試験を引用している。

### 1.2. 既存の取り組みとの比較

| 取り組み                   | 例                                     | 解いている範囲                         | 足りない点                                                                                                                   |
| -------------------------- | -------------------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| コードから文書を自動で作る | Google Code Wiki、DeepWiki など        | 既存のコードの「何をしているか」の説明 | AI が書いた文書はもっともらしいが実際の設計とずれうると指摘されている。「なぜ」は戻らない                                    |
| 仕様駆動開発で予防する     | Spec Kit、Kiro、Augment Code など      | これから作るものの仕様を正本として残す | 予防が中心で、たまった負債からの復元は主な対象でない。十分に細かい仕様はプログラムそのものになる、という限界も指摘されている |
| 文書を整える               | OSS の維持者や Linux Foundation の提言 | 人と AI の両方が読める文書             | 方法論が中心で、決まった型や確認の仕組みは持たない                                                                           |

### 1.3. 評価

- 課題そのものを SpecDojo の独自性として主張しない。課題が一般的であることは、むしろ市場が大きいことを示す。
- 独自性の候補は、(1) kata による復元と確認状態・人の確定・記録を組にすること（自動で文書を作る道具の「もっともらしいが確かめていない説明」と対になる）、(2) 予防（新しく作る）と復元（既存から起こす）を同じ型で扱うこと、(3) 最初の相手をシビックテックにすること、の組み合わせである。
- シビックテックは、資金と人が少なく、当事者が非エンジニアで、入れ替わりが多いため、この課題がとくに深刻である。成功した後に止まるシビックテックのプロジェクトや、ボランティア頼みで人が減る状況が報告されている。一般の開発組織向けの道具は、ここを狙っていない。
- 説明は「理解の負債は AI 時代の一般的な課題である。SpecDojo は kata による復元と確認状態・人の確定・記録の流れでそれを解き、もっとも深刻なシビックテックから始める」とする。シビックテックを最初の市場（足場）とし、既存のシステムの改修、OSS の引き継ぎ、受託開発の引き渡しなど、同じ課題を持つ一般の開発へ広げる。
- 本節は公開情報からの観測で、競合の道具を導入して比べた結果ではない。

参照した情報（2026-11-23 確認。実践者のブログや事業者の記事を含み、数値は元の研究で確かめていない）:

- Comprehension debt（Addy Osmani）: <https://addyosmani.com/blog/comprehension-debt/>
- Comprehension debt: the hidden cost of AI generated code（O'Reilly）: <https://www.oreilly.com/radar/comprehension-debt-the-hidden-cost-of-ai-generated-code/>
- GenAI を使った学生のプロジェクトの理解の負債（arXiv 2604.13277）: <https://arxiv.org/html/2604.13277>
- Comprehension debt: the silent risk of AI-accelerated delivery（Versent）: <https://versent.com.au/blog/comprehension-debt-the-silent-risk-of-ai-accelerated-delivery/>
- AI technical debt compounds（Augment Code）: <https://www.augmentcode.com/guides/ai-technical-debt-compounds-spec-driven-development>
- Comprehension debt（DEV Community）: <https://dev.to/vibecodiq/comprehension-debt-when-your-ai-generated-codebase-outgrows-your-understanding-2fcl>
- Rewiring Democracy: AI & the Struggle for Open Knowledge in Brazil（Schneier）: <https://www.schneier.com/essays/archives/2026/05/rewiring-democracy-ai-the-struggle-for-open-knowledge-in-brazil.html>
- AI-generated abandonware is hollowing out open source（LeadDev）: <https://leaddev.com/software-quality/ai-generated-abandonware-is-hollowing-out-open-source>

## 2. 競合は理解の負債を中心の課題にしているか（2026-12-24）

indie の問いを受けて確かめた。「理解の負債という課題の一般性（2026-11-23）」 の続きである。

| 対象                             | 冒頭で掲げる課題・価値                                                 | 理解の負債の扱い                                                                                                     |
| -------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Spec Kit                         | 仕様から作る・不具合を直す・案を評価する、決まった手順                 | 本体の文書には無い。第三者の拡張 2 件（`loop`・`spec-validate`）が、理解の負債への歯止めと、理解を確かめる問題を扱う |
| OpenSpec                         | 軽く、くり返し進められる仕様の枠組み。既存のコードに向く               | 言葉は見つからない                                                                                                   |
| BMAD Method                      | 考えることを手放さずに、動くソフトウェアまで進める。判断を明示して残す | 言葉は見つからない。狙いは最も近いが、中心はこれから作るものの判断を残すことにある                                   |
| AI-DLC Workflows                 | AI の開発を、構造があり検証できる流れにする                            | 言葉は見つからない                                                                                                   |
| Kiro                             | 品質の高いソフトウェアを出す                                           | 公式の最初のページには無い                                                                                           |
| Superpowers、Gas Town / Gas City | 開発の進め方の skill、多数の agent の運用                              | 言葉は見つからない                                                                                                   |

各リポジトリの既定のブランチを `comprehension debt` と `cognitive debt` で検索し、README の冒頭と、Kiro の公式の最初のページを読んだ。別の言い方での言及や、製品の外の記事までは網羅していない。

- 確かめた範囲で、理解の負債を中心の課題に掲げる競合は無かった。多くは「AI に正しく作らせる」ことを中心に置き、「人が後から理解し、引き継げる」ことは結果として得られる利点に留まる。
- 課題としては一般に広く論じられているため、課題を見つけたことを独自とは言わない（「評価」 と同じ）。言えるのは「この課題を中心に置いて作られた道具である」ことまでである。
- 「SpecDojo を使うと理解の負債が減る」ことは、まだ測っていない。後から加わった人が、なぜそう決めたかに正しく答えられるかで測るのが、「[次の候補](latest-versions-2026-12.md)」 の比較の候補になる。
- 「[次の候補](latest-versions-2026-12.md)」 の「README の冒頭を絞る」候補は取り下げる。日英の README はすでに理解の負債を冒頭に置いており、直しは要らないと indie が判断した（2026-12-24）。
