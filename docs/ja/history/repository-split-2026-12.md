---
specdojo:
  id: research:history-repository-split-2026-12
  type: project
  rulebook: none
  status: draft
---

# 1 つのリポジトリを 3 つに分けた経緯と教訓

調べた日: 2026-12-31

SpecDojo は、2026-12-08 に 1 つのリポジトリを、プロジェクトの記録・CLI・VS Code の拡張の 3 つに分けました。この文書は、分ける前の困りごとから、2026-12-30 に共通の設定だけの `main` を作るまでをまとめたものです。

## 1. 要約

- 分けた理由は、製品とその開発の記録が同じリポジトリにあり、2 つ目の project のブランチに 1 つ目の古い写しと食い違う設定が残ったことです（[PJR-DK3Q]）。
- 履歴を引き継がず、新しいリポジトリを 3 つ作りました。本番の前に下書きを繰り返し作り、別々の AI のモデルで監査しました（[PJR-S3PZ]・[PJR-2BMJ]）。
- それでも、移した後に分割が原因の不具合が 15 件見つかりました。すべて 2026-12-20 までに閉じています（[PJR-2BMJ]）。
- 分けた後も、2 つ目の project のブランチは 1 つ目の文書を持ち続けました（[PJR-AP0P]）。この形は、3 週間後に共通の設定だけの `main` を作って直し始めました（[PJR-CT5Q]）。
- その後に出た「重い」という困りごとは、リポジトリを分けずに、記録を減らして直しました（[PJR-KD66]・[PJR-KFGX]）。

## 2. 調べ方と用語

もとにしたのは、公開の登録簿の項目（`PJR-` で始まる番号）と commit です。登録簿は、課題・決定・作業を 1 件ずつ書いた記録です。日時は日本時間です。

下書きの回数や時刻などは、移した後に書かれた記録 [PJR-2BMJ] によります。下書きそのものは公開されておらず、見ていません。commit の時刻、ファイルの数、GitHub の状態のうち、自分で確かめたものは「自分で確かめた値」の節に挙げます。

| 用語                   | 意味                                                                              |
| ---------------------- | --------------------------------------------------------------------------------- |
| project                | 目的と完了の条件を持つ、仕事のまとまり。`prj-0001` が SpecDojo 本体の開発に当たる |
| プロジェクトリポジトリ | 計画・決定・作業の記録を置くリポジトリ。1 つに複数の project を置ける             |
| プロダクトリポジトリ   | 配る製品のコードと文書を置くリポジトリ                                            |
| 統合ブランチ           | 作業をまとめる先のブランチ                                                        |
| 作業ツリー             | `git worktree` などで開いた、ファイルの一式。AI の agent の作業ごとに分けて使う   |
| 実行記録               | agent に作業をさせたときの、計画・結果・ログ。`exec run` というコマンドが書き出す |

## 3. 事実: 経緯

### 3.1. 年表

| 日時               | 出来事                                                                       | もと                                 |
| ------------------ | ---------------------------------------------------------------------------- | ------------------------------------ |
| 2026-12-01         | プロジェクトの記録を別のリポジトリへ移す方針のもとで、壊れるものの調査を起票 | [PJR-PEZN]                           |
| 2026-12-05         | VS Code の拡張は、分けずに置いたままにすると決定                             | [PJR-6JE3]                           |
| 2026-12-06         | 分けることを決定。拡張も一緒に分け、時期を v0.20.0 の前から v0.15.0 へ早めた | [PJR-DK3Q]                           |
| 2026-12-06〜12-08  | 準備の実装、3 段の監査、下書きの作り直し                                     | [PJR-2BMJ]                           |
| 2026-12-08 18:55   | 旧リポジトリの最後の commit（凍結点）                                        | [16629f3c48]                         |
| 2026-12-08 19:48   | 新しい 3 つのリポジトリの最初の commit                                       | [7e14c4e]・[7e7e87c0b]・[9de2d18]    |
| 2026-12-08 夜      | v0.15.0 を新しい CLI のリポジトリから公開                                    | [PJR-2BMJ]・[PJR-S3PZ]               |
| 2026-12-09         | 2 つ目の project の文書 404 ファイルを移した                                 | [PJR-S3PZ]                           |
| 2026-12-10         | v0.15.1 を公開し、移す作業の項目を閉じた                                     | [PJR-W1DB]・[PJR-S3PZ]               |
| 2026-12-08〜12-20  | 分割が原因の不具合 15 件を起票し、すべて閉じた                               | [PJR-2BMJ]                           |
| 2026-12-30 09:53   | プロジェクトリポジトリは 1 つのまま使うと決定                                | [PJR-KD66]・[ebae76151]              |
| 2026-12-30 12:01   | 共通の設定だけの `main` を開始                                               | [PJR-CT5Q]・[828818eb8]              |
| 2026-12-30 18:13〜 | 終わった実行記録とログを、今のツリーから外した                               | [PJR-KFGX]・[664b3cbd0]・[ebaf5fe69] |

### 3.2. 分ける前の困りごと

- 旧リポジトリの `main` は、npm へ公開するためのブランチを兼ねていました。このため 2 つ目の project は別の統合ブランチに分かれ、`main` からの取り込みだけを受けていました（[PJR-DK3Q]）。
- 2 つ目の project のブランチには、`prj-0001` の古い写しが約 18,000 ファイル残っていました。共有の設定もブランチごとに違い、`main` を取り込むたびに衝突しうる状態でした（[PJR-DK3Q]）。
- 決定の前日からの 2 日間に、この同居から 3 つの項目が起きたと記録されています（[PJR-DK3Q]）。その 1 つは、別の project の項目を参照したときに、実在を確かめられない問題です（[PJR-B0R8]）。
- 直近の commit 2,000 件のうち約 1,960 件が、登録簿への記帳と実行記録でした（2026-12-01 の値）。記録では、これを「履歴の汚れ」と呼んでいます（[PJR-PEZN]）。

### 3.3. 比べた案

リポジトリの分け方は、次の 4 つを比べています（[PJR-DK3Q]）。案の記号は元の記録のままで、B はありません。

| 案        | 内容                                                             | 記録にある欠点                         |
| --------- | ---------------------------------------------------------------- | -------------------------------------- |
| A         | 今のまま、取り込みの注意を運用の文書に書く                       | 古い写しと設定の食い違いが残る         |
| C         | 2 つ目の project だけを別のリポジトリへ移す                      | `prj-0001` と製品の同居が残る          |
| D         | 同居のまま CLI を直し、ブランチの名前から project を決める       | CLI の改修が要り、古い写しは残る       |
| E（採用） | 旧リポジトリを残し、製品用と記録用のリポジトリを新しく作って移す | 移す範囲が広い。過去の履歴は旧側で引く |

案 E の中でも、次の 2 つは採りませんでした（[PJR-DK3Q]）。

- 旧リポジトリを改名し、古い名前で作り直す形。GitHub は、古い名前で新しいリポジトリを作ると改名の転送を止めます。公開済みの npm のパッケージが指す URL と既存の clone が、別のリポジトリを指してしまいます。
- `git filter-repo` で履歴を切り出す形。記録はファイルとして移るので、履歴が無くても内容は残ります。製品のリポジトリを、実行記録の混じらない状態で始められることも理由です。

### 3.4. 決めたこと

[PJR-DK3Q] の決定は次のとおりです。

| 置き場                                        | 中身                                                        |
| --------------------------------------------- | ----------------------------------------------------------- |
| [specdojo-cli]（プロダクトリポジトリ）        | CLI、文書の検査と文書サイトのパッケージ、配る型、CLI の文書 |
| [specdojo-specdojo]（プロジェクトリポジトリ） | 複数の project の文書と記録                                 |
| [specdojo-vscode]（プロダクトリポジトリ）     | VS Code の拡張                                              |
| [specdojo]（旧リポジトリ）                    | 移した後に archive にし、過去の履歴を引く                   |

- 検査と文書サイトのパッケージは、CLI と一緒に置きました。CLI の検査が依存し、文書の規約を共有し、同時に公開しているためです。
- npm のパッケージの名前は変えませんでした。

拡張についての判断は、2 日で変わりました。12-05 の決定は「規模が小さく、CLI の索引の形を変えるときに同じ commit で直せる」として分けないものでした。分けるなら、索引の形を先に約束として書くことも決めていました（[PJR-6JE3]）。12-06 の決定も最初は後の段階で分けるとしていましたが、その日のうちに索引の形が schema になり（[PJR-19VW]）、一緒に分けることに変わりました（[PJR-DK3Q]）。

時期を早めた理由は、移した後に不具合が出る前提で、広く公開する v0.20.0 までに直す余裕を取るためでした（決定者への後日の確認、[PJR-2BMJ]）。

決定と違う形になった点もあります。決定では、複数の project を 1 つの `develop` に並べるとしていました（[PJR-DK3Q]）。実際には、決定者の判断で、project ごとに統合ブランチを分けました（[PJR-S3PZ]）。

### 3.5. 移した順番

1. 分けた形でも動くように、CLI を直しました。別のリポジトリの成果物の実行と採点（[PJR-WAXV]）、作業中の型の参照（[PJR-2H8W]）、定期の作業（[PJR-4GAB]）、設定と push の範囲（[PJR-WW5X]）、文書サイトと配布物（[PJR-W008]）の 5 件です。
2. ファイルを変えない監査で、28,490 ファイルの行き先を表にし、46 件の指摘を出しました（[PJR-R2R4]）。
3. 指摘に対応した後、2 つのモデルに別々に監査し直させました。片方は「移す前に止める不具合は無い」とし（[PJR-6MVW]）、もう片方は重い指摘を 2 件出しました（[PJR-BNMA]）。
4. 分けた形の下書きを、手元で毎回、元の commit から作り直しました。本番に使ったものを含めて 13 回です（[PJR-2BMJ]）。
5. 完成形の下書きを、2 つのモデルで監査しました。どちらも「このままでは公開へ進めない」とし、合わせて 18 件を指摘しました（[PJR-4KJE]）。直した下書きを、もう一度監査しています。
6. 戻し方を書き、下書きで 1 回試しました。移した後の commit は旧側へ写せましたが、カタログのパスの逆の書き換えは、22 ファイルのうち 20 ファイルしか元と一致しませんでした（[PJR-S3PZ]）。
7. 定期の実行を止めて旧側を凍結し、本番の 3 つを作りました（[16629f3c48]・[PJR-2BMJ]）。
8. CLI の公開を先にし、プロジェクトリポジトリはその版に依存させました（[PJR-S3PZ]）。監査で、手元のファイルに依存していて clone した人が導入できないと分かったためです（[PJR-4KJE]）。
9. 新しい側で、記帳・実行・採点を 1 回ずつ通しました。2 つ目の project は翌日に移しました（[PJR-S3PZ]）。

下書きで見つかる問題は、試す操作を増やすたびに変わりました（[PJR-2BMJ]）。

| 段階        | 試したこと                             | 見つかった問題の例                                                                                           |
| ----------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 1〜3 回目   | 全件のテストと文書サイトの組み立て     | 製品のテストが、拡張のソースとプロジェクトの文書を読んでいた（[PJR-AV74]）                                   |
| 4〜6 回目   | 配布物の作成、実行、カタログの書き換え | カタログの検査と組み立てが、別のリポジトリを指すパスを解けない（[PJR-VNK4]・[PJR-V0M7]）                     |
| 7 回目      | 完成形の監査                           | 手順の穴。戻し方が無い、URL が古い、リリースの道具が古いブランチを決め打ちしている（[PJR-4KJE]・[PJR-207X]） |
| 8〜11 回目  | 戻し方、採点、再監査                   | 検証の表示の照合（[PJR-20P2]）と、隣のリポジトリの文書の解決（[PJR-3VG0]）                                   |
| 12・13 回目 | 凍結した後の本番の作成                 | 旧 URL が残っていたため、12 回目を止めて作り直した                                                           |

### 3.6. 移した後に見つかった問題と直し方

[PJR-2BMJ] は、分割が原因とはっきりしている不具合を 15 件としています。次の 3 つの型も同じ記録の分け方です。閉じた時期は、起票の当日が 9 件、翌日が 5 件、3 日後が 1 件でした。

型 1: パスをどこから数えるか

| 項目       | 問題                                                                   | 直し方                                     |
| ---------- | ---------------------------------------------------------------------- | ------------------------------------------ |
| [PJR-VYYF] | 記録に書く schema のパスが固定の段数で、新しいリポジトリでは切れていた | 記録の置き場から求める                     |
| [PJR-SNAT] | 作業ツリーを分けた採点で、記録のパスを分けた側から数えていた           | 元の作業ツリーから数える                   |
| [PJR-QQRN] | 上の直しを、文書を開くパスにも使ったため、採点が文書を読めなくなった   | 記録に残すパスと、その場で開くパスを分ける |
| [PJR-5T1G] | 再開したとき、リポジトリ名の付いたパスと付かないパスが一致しなかった   | リポジトリ名をそろえてから比べる           |
| [PJR-GDS0] | 文書サイトが採点の記録を自分のリポジトリだけで探し、要約が消えた       | 別のリポジトリの記録も読む                 |
| [PJR-2SHA] | 型から作った YAML が、schema を同居していたころの相対パスで指していた  | 公開の URL で指す                          |

型 2: どのリポジトリ・project を対象と見るか

| 項目       | 問題                                                                              | 直し方                                           |
| ---------- | --------------------------------------------------------------------------------- | ------------------------------------------------ |
| [PJR-A9S4] | 指示書に写した規約の中のパスを作業の対象と数え、CLI を変えない実行が止まった      | 規約を取り込む前の指示書で判定する               |
| [PJR-F8KT] | CLI を変えない実行でも、CLI のリポジトリに中身の無い merge が入った               | 自分の commit が無いブランチは fast-forward する |
| [PJR-AP0P] | 2 つ目の project のブランチで、設定に無い `prj-0001` の登録簿まで検査して止まった | 設定にある project だけを検査する                |
| [PJR-ERGC] | 別のリポジトリに同じ番号の project があると、区別できなかった                     | 起票元のリポジトリを記録に残す                   |

型 3: 設定と導入のしかたの前提

| 項目       | 問題                                                                            | 直し方                             |
| ---------- | ------------------------------------------------------------------------------- | ---------------------------------- |
| [PJR-9M2Z] | project を持たない CLI のリポジトリで、project を前提にした hook が必ず失敗した | hook の対象を project の文書に絞る |
| [PJR-G24N] | Git で管理しない生成物が CI の clone に無く、文書のリンク 32 件が切れた         | 公開の workflow の中で生成する     |
| [PJR-30W3] | `npm link` の symlink から起動すると、何もせずに正常終了した                    | 実体のパスで比べる                 |
| [PJR-D209] | 作業ツリーでは依存が公開版に戻り、1 回の実行で CLI の版が混ざった               | link した依存を写して引き継ぐ      |
| [PJR-C9ST] | 規約の写しに書くパスが、導入のしかたに左右された                                | 実行中の CLI のパッケージから読む  |

15 件は、分割の影響の全部ではありません。移した後に回した監査の指摘と、移した直後の小さな漏れは、別の 23 件としてまとめて扱われました（[PJR-4FZY]）。この中にも分割が元の不具合があります。たとえば、最初の公開の文書サイトでは、プロジェクトの文書へのリンク 172 件が切れていました。CI が隣のリポジトリを取得しないことは監査で指摘されていましたが（[PJR-4KJE]）、公開するまで直り切っていませんでした。

### 3.7. 分けた後も残った、同じ形の問題

2 つ目の project の統合ブランチは、新しいリポジトリでも `prj-0001` のブランチから枝分かれさせました。その結果、`prj-0001` の文書を 27,355 ファイル持っていました（[PJR-AP0P]）。分ける前の困りごとの 1 つだった「ほかの project の写しを抱える」形が、残ったことになります。

12-09 には、これが原因で索引の生成が止まりました。写しを外す案もありましたが、CLI の検査を設定にある project に限る直しを採りました（[PJR-AP0P]）。

12-30 の時点では、3 つ目の project のブランチも、33,735 ファイルのうち 33,470 が `prj-0001` の文書でした。その project 自身の文書は 146 ファイルです（[PJR-CT5Q]）。

### 3.8. プロジェクトリポジトリは 1 つのまま使う決定

12-30 に、commit の多さで肥大化する心配と、調査などを別の project にする案が出ました。これを受けて、プロジェクトリポジトリをさらに分けるかを決めています（[PJR-KD66]）。

先に測った値は次のとおりです（[PJR-KD66]）。

| 測ったもの               | 値                                           |
| ------------------------ | -------------------------------------------- |
| commit                   | 9,485 件。commit 自体は圧縮後で 2.5 MB       |
| 圧縮後の履歴の全体       | 約 85 MB                                     |
| `prj-0001` の実行記録    | 23,331 ファイル。圧縮後 49 MB、展開後 336 MB |
| 登録されている作業ツリー | 35 個。`prj-0001` を開くと 1 つで約 380 MB   |
| ファイルの増え方         | 1 日約 450 件（直近 14 日の平均）            |

重さの元は commit の数ではなく、`prj-0001` の実行記録を作業ツリーごとに展開することでした。

| 案        | 内容                                             | 記録にある評価                                                          |
| --------- | ------------------------------------------------ | ----------------------------------------------------------------------- |
| A         | プロダクトごとにプロジェクトリポジトリを分ける   | 設定や版上げの手間がリポジトリの数だけ増える。`prj-0001` の増え方は同じ |
| B         | 重い `prj-0001` と、軽い project の 2 つに分ける | 移す作業が要り、原因が残る                                              |
| C（採用） | 1 つのまま使い、実行記録を減らす                 | 原因を直せて、移す作業が無い。減らす仕組みが要る                        |
| D         | 何もしない                                       | 増え続ける                                                              |

採用した案では、ログを Git に入れず、項目が閉じて 7 日たった実行記録を今のツリーから外します。過去の履歴は書き換えません（[PJR-KD66]）。同じ日に適用した結果が次の表です（[PJR-KFGX]）。

| 測ったもの                     | 前     | 記録を外した後 | ログも外した後 |
| ------------------------------ | ------ | -------------- | -------------- |
| ファイルの数                   | 33,729 | 16,079         | 14,310         |
| 展開後の大きさ                 | 390 MB | 157 MB         | 77 MB          |
| 作業ツリーを作る時間（中央値） | 4.1 秒 | 2.2 秒         | 2.5 秒         |

分ける目安も決めました（[PJR-KD66]）。重さは、プロジェクトリポジトリを分ける理由にしません。

| 分けるもの             | 分ける目安                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| project                | 目的と完了の条件が別で、優先順位も別に決め、項目が続けて出る                                     |
| 成果物のリポジトリ     | 公開範囲・リリースの単位・使う人のどれかが違う                                                   |
| プロジェクトリポジトリ | 公開範囲や触ってよい人が違う、権限や道具の版を別にする、別々に終えるか人に渡す、のどれかに当たる |

### 3.9. 共通の設定だけの `main`

同じ日に、共通の設定だけの `main` を作り、project のブランチをそこから分ける形に変えました（[PJR-CT5Q]）。

- きっかけは、決定者の「共通の環境を `main` に置き、そこからブランチを切るほうがよいのではないか」という指摘でした。それまで [specdojo-specdojo] に `main` はありませんでした。
- `main` は 107 ファイルで始めました。agent の定義、開発環境、検査の設定などが入り、project の文書と登録簿は入っていません（[828818eb8]）。
- `main` は、`prj-0001` の履歴とは別に始めました。`prj-0001` から枝分かれさせて文書を消すと、`main` を取り込んだときに `prj-0001` の文書まで消えるためです。
- 先に写しの上で、取り込み・削除・新しい project の作成を通しで試しました。`prj-0001` への取り込みでは 7 ファイルが衝突し、消えた文書はありませんでした。
- `prj-0001` は `main` を取り込みました（[b3a4ce240]）。3 つ目の project は、取り込んだ後（[0227c9174]）に `prj-0001` の文書を外し、33,735 ファイルから 261 ファイルになりました（[873040ea7]）。
- project のブランチを `main` へ取り込まないことを決まりにしました。文書がほかの project へ広がるためです。共通の設定は `main` で直し、各 project が取り込みます。

この作業の項目は、まだ閉じていません。2 つ目の project と、project どうしを統括する `prj-0000` には、この形を当てていません（[PJR-CT5Q]、2026-12-31 の時点）。

## 4. 見方: ほかの人が使える教訓

ここからは、上の事実から私たちが読み取ったことです。1 つの事例で、別の分け方をした場合と比べてはいません。開発者が少なく、AI の agent が多くの記録を残すという条件も付きます。

### 4.1. 分ける前

| 教訓                                                                                                               | もとの事実                                                                   | 当てはまらない場合                                                                                      |
| ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 困りごとの原因を測ってから、分けるかを決める。公開の単位や触る人の違いは分ける理由になるが、重さは先に中身を減らす | 12-06 は公開と記録の同居が、12-30 は実行記録の展開が原因で、答えが逆になった | 履歴そのものが重く、今のツリーを減らしても clone が軽くならないとき。大きなバイナリを履歴に持つ場合など |
| リポジトリの境目だけでなく、ブランチの境目も一緒に決める。共通の土台を、特定の project の履歴から始めない          | 分けた後も、project のブランチが `prj-0001` の文書を抱えた                   | 1 つのリポジトリに project が 1 つだけのとき。全部の project を 1 つのブランチに並べるとき              |
| 同じ commit で直している約束（ファイルの形式など）を、分ける前に schema にする                                     | 拡張は、索引の形が schema になってから分けた                                 | 分ける部品の間に、共有する形式が無いとき                                                                |
| 広く公開する版の直前を避け、不具合を直す余裕のある版で分ける                                                       | 不具合 15 件は、目標の v0.20.0 より前の版で閉じた                            | 外部の利用者がすでに多いとき。どの版でも影響が出るため、告知と移行の期間のほうが大事になる              |

### 4.2. 移すとき

| 教訓                                                                                                                  | もとの事実                                                                                     | 当てはまらない場合                                                                              |
| --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 下書きをスクリプトで作り、手で直さずに作り直す                                                                        | 13 回作り直し、最後の下書きをそのまま本番に使った                                              | 1 回の作成に何時間もかかるとき。移す範囲が数ファイルで、手で確かめ切れるとき                    |
| テストのほかに、普段の操作を下書きで流す。製品を変えない作業、失敗からの再開、2 つ目の project、CI の上の公開も含める | 全件のテストが通った後も、操作を足すたびに止まった。移した後の不具合も、試していない場面で出た | 記録や自動化を持たない、ライブラリだけのリポジトリ。ビルドとテストと公開を試せば、多くは足りる  |
| 下書きの依存の入れ方を、移した後に使う形にそろえる                                                                    | 下書きは配布用のファイル、本番は `npm link` で、symlink に関わる不具合が後で出た               | 開発でも、公開した版だけを使うとき                                                              |
| 監査は、違う目で 2 つ流す。初めて使う人・戻し方・混入してはいけないものも見る                                         | 重い指摘 2 件は片方だけが出した。完成形の 18 件のうち 7 件も片方だけだった                     | 小さな移行で、指摘を突き合わせる手間が見合わないとき。AI の監査は、人の確認の代わりにはならない |
| 戻し方は、書くだけでなく試す。戻れなくなる時点も先に決める                                                            | 逆の書き換えが完全には戻らないと、試して初めて分かった                                         | 旧リポジトリを書き換えて移すとき。この方法は、旧側をそのまま残すことが前提になる                |
| 履歴を引き継ぐかは、履歴に何が入っているかで決める                                                                    | 記録がファイルとして残り、旧側で履歴を引けるので、履歴なしで始めた                             | `git blame` や作者の記録を、新しい側で日常に使うとき。寄稿者が多いとき。旧側を残せないとき      |

### 4.3. 移した後

| 教訓                                                                                       | もとの事実                                                                       | 当てはまらない場合                                             |
| ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 記録に残すパスと、その場で開くパスを分ける。リポジトリの名前も付ける                       | 2 つを同じ処理で扱った直しが、採点を壊した                                       | リポジトリをまたぐ参照が無いとき                               |
| コマンドが止まらない不具合を探す時間を取る。表示・リンク・編集画面での補完を、目で確かめる | 要約が消えた件と、schema が読めない件は、移してから 8 日後と 12 日後に見つかった | 表示や参照の全部を、自動の検査で確かめているとき               |
| 対象でないものを飛ばす直しをしたら、なぜ対象でないものがそこにあるのかも決着させる         | 12-09 は検査を直して動かし、写しそのものは 12-30 まで残った                      | 急いで止まりを直すとき。その場合は、残した原因を別の項目に書く |

### 4.4. 分けないほうがよい場合

次のどれかに当たるときは、この事例は分ける根拠になりません。

- 困っているのが容量や速さだけで、消してよい生成物やログがツリーに残っている。
- 部品どうしを、ほとんどいつも同じ commit で直している。
- 公開範囲・公開の時期・触ってよい人が、どの部品でも同じである。
- 分けた後の設定・CI・版上げを、リポジトリの数だけ保守する余力が無い。

## 5. 確かめられなかったこと

### 5.1. 記録に理由が無いこと

- 比べた案に B が無い理由（[PJR-DK3Q]）。
- 決定では 1 つの `develop` に並べるとした複数の project を、実際には統合ブランチで分けた理由。「利用者の決定」とだけ書かれています（[PJR-S3PZ]）。
- 新しいリポジトリを作ったときに、共通の `main` を置かなかった理由。
- 移す前の確かめで、15 件の不具合を見つけられなかった理由の多く。[PJR-2BMJ] は、個票に理由があるのは 1 件だけとし、ほかを推測としています。上の教訓のうち、試していない場面と依存の入れ方についての 2 つは、この推測にも頼っています。

### 5.2. 確かめる手段が無かったこと

- 下書きの 13 回の中身、所要時間、監査の報告の原文。Git で管理されていません。
- 分けたことの効果。分ける前と後で、開発の速さや不具合の数を比べた記録は、読んだ範囲にありません。
- 移行にかかった人の時間と、AI の利用の量。
- 不具合の数の全体。15 件は項目の題を見直して数えたもので、題から分からないものは漏れているかもしれないと [PJR-2BMJ] に書かれています。
- 不具合の直し方は項目の記録で読みました。CLI の修正のコードは確かめていません。

### 5.3. 記録と今の状態の違い

- 決定では旧リポジトリを archive にするとしていました（[PJR-DK3Q]）。文書サイトの旧 URL の扱いが決まるまで保留され（[PJR-3HA8]）、2026-12-31 の時点でも archive になっていません。
- 旧リポジトリの README に移り先を書くことも、移す作業に入っていました（[PJR-S3PZ]）。2026-12-31 に公開の `main` の `README.md` を見た範囲では、移り先は書かれていません。作業の項目は済みになっており、違いの理由は分かりません。
- [PJR-4KJE] は、直した下書きの再監査を 12-08 の「夜」と書きます。[PJR-2BMJ] は、監査の記録の時刻から「昼」が正しいとしています。この文書では時刻を書いていません。

### 5.4. 自分で確かめた値

2026-12-31 に、次を commit と GitHub の公開の情報で確かめました。

- 凍結点と、新しい 3 つのリポジトリの最初の commit の時刻。最初の commit に、移した元の SHA が書かれていること。
- [specdojo-specdojo] の最初の commit が 27,318 ファイルであること。
- `main` の最初の commit が 107 ファイルで、`docs/` を含まないこと。
- 3 つ目の project のブランチが、`prj-0001` の文書を外した commit で 261 ファイルになったこと。
- 終わった実行記録を外した commit が、17,650 ファイルを消していること。
- この文書でリポジトリとして名前を挙げた 4 つが、すべて公開であること。

容量・所要時間・作業ツリーの数は、測り直していません。

<!-- 登録簿の項目 -->

[PJR-19VW]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-19vw-doc-index-schema.md
[PJR-207X]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-207x-release-tool-integration-branch.md
[PJR-20P2]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-20p2-validation-in-repo-suffix.md
[PJR-2BMJ]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-2bmj-repository-split-record.md
[PJR-2H8W]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-2h8w-working-kata-from-product.md
[PJR-2SHA]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-2sha-yaml-modeline-schema-url.md
[PJR-30W3]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-30w3-migration-entry-symlink-noop.md
[PJR-3HA8]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-3ha8-docs-mirror-for-unreachable-domain.md
[PJR-3VG0]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-3vg0-grade-run-repo-docs.md
[PJR-4FZY]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-4fzy-post-split-audit-cleanup.md
[PJR-4GAB]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-4gab-split-job-routine-repos.md
[PJR-4KJE]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-4kje-draft-audit-results.md
[PJR-5T1G]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-5t1g-resume-coverage-repo-prefix.md
[PJR-6JE3]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-6je3-vscode-extension-separate-repo.md
[PJR-6MVW]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-6mvw-pre-split-reaudit-fable.md
[PJR-9M2Z]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-9m2z-cli-catalog-build-hook.md
[PJR-A9S4]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-a9s4-plan-convention-refs-not-product-targets.md
[PJR-AP0P]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-ap0p-prj-0002-index-build-missing-register.md
[PJR-AV74]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-av74-split-test-and-check-targets.md
[PJR-B0R8]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-b0r8-derived-from-external-project.md
[PJR-BNMA]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-bnma-pre-split-reaudit-sol.md
[PJR-C9ST]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-c9st-conventions-bundled-package-refs.md
[PJR-CT5Q]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-ct5q-common-main-branch.md
[PJR-D209]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-d209-worktree-inherit-npm-link.md
[PJR-DK3Q]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-dk3q-split-product-repository.md
[PJR-ERGC]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-ergc-same-project-id-across-repos.md
[PJR-F8KT]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-f8kt-empty-product-merge-commits.md
[PJR-G24N]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-g24n-docs-site-generated-wikilinks.md
[PJR-GDS0]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-gds0-docs-site-grade-summary.md
[PJR-KD66]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-kd66-project-repository-layout.md
[PJR-KFGX]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-kfgx-lighten-run-records.md
[PJR-PEZN]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-pezn-project-repo-split-survey.md
[PJR-QQRN]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-qqrn-grade-worktree-plan-path.md
[PJR-R2R4]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-r2r4-pre-split-audit.md
[PJR-S3PZ]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-s3pz-move-to-split-repos.md
[PJR-SNAT]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-snat-grade-worktree-repo-path.md
[PJR-V0M7]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-v0m7-catalog-build-repo-paths.md
[PJR-VNK4]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-vnk4-catalog-validate-repo-paths.md
[PJR-VYYF]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-vyyf-register-event-schema-modeline.md
[PJR-W008]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-w008-split-docs-site-package.md
[PJR-W1DB]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-w1db-release-v0-15-1.md
[PJR-WAXV]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-waxv-external-deliverable-exec.md
[PJR-WW5X]: https://github.com/specdojo/specdojo-specdojo/blob/project/prj-0001/develop/docs/ja/projects/prj-0001/controls/project-register/pjr-ww5x-split-config-sync-ci.md

<!-- commit -->

[16629f3c48]: https://github.com/specdojo/specdojo/commit/16629f3c481978d73c353d2d8dba2a911619bda3
[7e14c4e]: https://github.com/specdojo/specdojo-cli/commit/7e14c4e
[7e7e87c0b]: https://github.com/specdojo/specdojo-specdojo/commit/7e7e87c0b
[9de2d18]: https://github.com/specdojo/specdojo-vscode/commit/9de2d18
[828818eb8]: https://github.com/specdojo/specdojo-specdojo/commit/828818eb8
[b3a4ce240]: https://github.com/specdojo/specdojo-specdojo/commit/b3a4ce240
[0227c9174]: https://github.com/specdojo/specdojo-specdojo/commit/0227c9174
[873040ea7]: https://github.com/specdojo/specdojo-specdojo/commit/873040ea7
[664b3cbd0]: https://github.com/specdojo/specdojo-specdojo/commit/664b3cbd0
[ebae76151]: https://github.com/specdojo/specdojo-specdojo/commit/ebae76151
[ebaf5fe69]: https://github.com/specdojo/specdojo-specdojo/commit/ebaf5fe69

<!-- リポジトリ -->

[specdojo]: https://github.com/specdojo/specdojo
[specdojo-cli]: https://github.com/specdojo/specdojo-cli
[specdojo-specdojo]: https://github.com/specdojo/specdojo-specdojo
[specdojo-vscode]: https://github.com/specdojo/specdojo-vscode
