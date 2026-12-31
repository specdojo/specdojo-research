---
specdojo:
  id: research:competitors-tool-profiles
  type: project
  rulebook: none
  status: draft
---

# 主な競合の概要

調べた日: 2026-09-06（Gas Town / Gas City は 2026-09-24）

## 1. 主要な3つ

初回調査で選んだ SDD の比較対象である。開発方式全体の競合を網羅する一覧ではなく、BMAD・AI-DLC を含む位置づけは 「[競合の捉え直し](bmad-and-aidlc-2026-10.md)」 で補う。

| ツール   | 提供元     | 形態                 | 配布                                  |
| -------- | ---------- | -------------------- | ------------------------------------- |
| Spec Kit | GitHub     | CLI（Python）        | `uv tool install specify-cli`         |
| Kiro     | AWS        | IDE（Code OSS 派生） | 製品として提供                        |
| OpenSpec | Fission-AI | CLI（Node）          | `npm install -g @fission-ai/openspec` |

いずれも 2026 年時点で活発である。SDD は既に確立した領域で、後発として参入する位置にある。

## 2. Spec Kit

最も広く採用されている。無償、MIT、agent 中立で 38 の統合を持つ。Claude Code、Copilot、Gemini、
Cursor などへ対応する。ワークフローは `Spec → Plan → Tasks → Implement` である。

機能ごとに独立した仕様ファイルを保ち、機能間の相互作用を分析できる。greenfield（0→1）に最適化
されている。

## 3. Kiro

Amazon Bedrock 経由の Claude で動く agentic IDE である。要件、設計、タスクを生成し、人の承認を
経てからコードを書く。仕様が正本でコードは生成物という位置づけを取る。

固有の機能として次を持つ。

- **agent hooks**: ファイル変更やパイプラインイベントで agent タスクを自動実行する。IDE 内で
  動く GitHub Actions に近い。
- **steering files**: プロジェクトの規約、採用ライブラリ、アーキテクチャ判断を Markdown で
  持続的に与える。毎回の説明を不要にする。

要件は EARS 記法で書き、タスクは要件へ紐づく。3 フェーズのゲート（要件、設計、タスクと実行）で
人が承認する。

AWS 外では MCP カタログと並列実行の利点を失う。ベンダーロックインの指摘がある。

## 4. OpenSpec

軽量な spec レイヤーである。5 コマンド、`openspec/changes/` 配下の Markdown、20 以上の AI
アシスタントへ対応する。

`propose` / `apply` / `archive` の3コマンドで、提案、実行、履歴への移動を行う。提案、実行中、
アーカイブ済みの監査証跡を保つ。変更が追加・変更・削除した内容だけを記録する差分仕様を生成する。

brownfield（1→n）に最適化されている。既存コードベースの進化を扱う設計で、greenfield には
向かないとされる。

## 5. beads

登録簿領域の直接競合である。SDD ツールではなく、coding agent 向けの課題追跡に特化する。

| 項目   | 内容                      |
| ------ | ------------------------- |
| 提供元 | Steve Yegge               |
| 実装   | Go、MIT                   |
| 公開   | 2025-10-12                |
| star   | 26,957（2026-09-07 時点） |
| 配布   | バイナリ                  |

解こうとする問題は「50 First Dates」である。agent はセッションをまたぐと前日の作業を覚えて
いない。この記憶の欠落を、依存関係を持つ課題グラフで埋める。

保存方式は Dolt（版管理付き SQL データベース）を `.beads/embeddeddolt/` に埋め込む。git remote
に対する `bd dolt push` / `pull` で同期する。`.beads/issues.jsonl` へエクスポートするが、これは
閲覧と交換のための出力であり正本ではない。初期は SQLite と JSONL の組み合わせで、JSONL を git
へ commit する方式であった。

主要コマンドは `bd create` / `bd ready` / `bd update --claim` / `bd close` / `bd dep add` /
`bd prime` / `bd remember` である。`bd setup claude` のように agent 別のフック設定を持つ。

依存の種別は blocks、parent-child、discovered-from、relates-to などを持ち、`bd ready` が未完了の
依存を持たない課題だけを返す。

Markdown に対する立場を明示的に取る。公式の説明は「plans/ ディレクトリの食べかけの markdown の
山を置き換える」と述べており、SpecDojo とは正反対の前提に立つ。

## 6. Gas Town / Gas City

2026-09-24 の追加調査で、beads がより大きなエコシステムの一部であることが分かった。当初は beads 単体を登録簿の競合として扱っていたが、**実行基盤の競合を見落としていた**。

| リポジトリ            | star   | 作成    | 実装 | 内容                           |
| --------------------- | ------ | ------- | ---- | ------------------------------ |
| `steveyegge/beads`    | 27,391 | 2025-10 | Go   | 課題追跡。agent の記憶の外部化 |
| `gastownhall/gastown` | 18,167 | 2025-12 | Go   | multi-agent workspace manager  |
| `gastownhall/gascity` | 1,293  | 2026-02 | Go   | orchestration-builder SDK      |

star 数は 2026-09-24 時点。いずれも直近まで活発に更新されている。Steve Yegge が Gas Town を始め、Gas City は community（Julian Knutsen、Chris Sells）が Gas Town を部品へ分解して作った SDK で、エコシステムの新しい方向とされる。

Gas City は「CLI coding agent を束ね、durable な beads の work、再利用可能な workflow、テスト、レビュー、ゲートで回す software factory platform」と自称する。

### 6.1. SpecDojo の exec 層との対応

| Gas City                                                                 | SpecDojo                                          | 一致度 |
| ------------------------------------------------------------------------ | ------------------------------------------------- | ------ |
| runtime providers（tmux / subprocess / exec / ACP / Kubernetes / herdr） | `command_template` による provider 抽象           | 高     |
| beads（work store）                                                      | register                                          | 高     |
| orders（定期ディスパッチ）                                               | routine（`routine run --due`）                    | 高     |
| formulas（再利用可能な workflow）                                        | exec plan テンプレート（`xep-*`）                 | 中     |
| gates / tests / reviews                                                  | 親検証と review フェーズ                          | 高     |
| health patrol（desired state と actual state の突き合わせ）              | 該当なし                                          | -      |
| `city.toml`（宣言的設定）                                                | `exec-defaults.yaml` + `pm-members.yaml`          | 高     |
| 対応 CLI: Claude / Codex / Gemini                                        | claude / codex / opencode / antigravity / copilot | 同等   |

**tmux が Gas City の既定 runtime provider である。** agent を tmux セッションで回す方式は、この領域では既に標準的な実装手段であり、後発が同じことをしても差別化にならない。

### 6.2. 対話型オーケストレーターとの関係

Gas City は人と会話する司令塔ではなく、**多数の自律 agent を回すための SDK** である。数百の並行 agent と enterprise 規模を掲げる。SpecDojo の対話型オーケストレーター（提案 → 承認 → 実行、commit 先の 3 層分離、保護設定）とは目的が異なり、直接の競合は薄い。

競合するのは SpecDojo の exec 層である。executor / reporter pipeline、worktree 隔離、親検証、routine、rate limit 検出は、Gas City の解く問題とほぼ重なる。

### 6.3. 設計思想の違い

| 観点       | Gas Town / Gas City     | SpecDojo                           |
| ---------- | ----------------------- | ---------------------------------- |
| 正本       | データベース（beads）   | Markdown                           |
| 目的       | agent を多数動かす基盤  | 成果物体系を人と agent で維持する  |
| 成果物の型 | 持たない                | kata 106 種                        |
| 想定規模   | 数百 agent、enterprise  | 単独〜小規模                       |
| 品質       | tests / reviews / gates | grade による継続評価 + review 観点 |

### 6.4. 判定

「agent を多数回す」競争には参加しない。規模と成熟度で勝てず、tmux による実行や work routing はこのエコシステムが既に押さえている。

SpecDojo の exec 層は、成果物体系を維持するための手段として位置づける。差別化として前面に出すのは成果物 kata の網羅範囲と品質の継続評価であり、実行基盤はそれを支える構成要素とする。beads に対する register の判定（Markdown が正本、kata と実行に接続）と同じ論理である。

## 7. 出典

調べたときの URL は記録していない。次は、2026-12-31 に開けることを確かめた公式の場所である。本文の機能と値を、この日に確かめ直してはいない。

- Spec Kit: <https://github.com/github/spec-kit>
- Kiro: <https://kiro.dev/docs/>
- OpenSpec: <https://github.com/Fission-AI/OpenSpec>
- beads: <https://github.com/gastownhall/beads>（調べたときは `steveyegge/beads` で、その後に移っている）
- Gas Town: <https://github.com/gastownhall/gastown>
- Gas City: <https://github.com/gastownhall/gascity>
