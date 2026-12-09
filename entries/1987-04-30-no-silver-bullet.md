---
title: "No Silver Bullet: Essence and Accidents of Software Engineering"
author: "Frederick P. Brooks, Jr."
category: "Software Engineering"
published: "1987-04-30"
url: "https://doi.org/10.1109/MC.1987.1663532"
reception_checked: "2026-12-09"
citations: 3935
citation_percentile: "top 1%"
wikipedia_refs: 4
---

# No Silver Bullet: Essence and Accidents of Software Engineering

## サマリ

ソフトウェア開発の生産性を一気に引き上げる「銀の弾丸」は存在するのか、を論じた古典的エッセイ。
Brooks はソフトウェアの困難を、概念構造そのものに由来する「本質的な困難」と、その表現や実装の手段に由来する「偶有的な困難」に分ける。
高級言語やタイムシェアリングなど過去の大きな改善は偶有的な困難を取り除いたもので、残る本質（複雑性・同調性・可変性・不可視性）には効かない。
そのため、技術でも管理手法でも、単独で 10 年以内に生産性・信頼性・単純さのいずれかを 1 桁改善するものは無いと結論づける。
代わりに、本質を攻める手として「作らずに買う」「プロトタイピングによる要求の反復的な洗い出し」「インクリメンタルに育てる開発」「優れた設計者を育てる」を挙げる。

## 一般の評価

_2026-12-09 時点_

- 被引用数 3935 件（OpenAlex、分野内 top 1%、FWCI 85.4）
- 被引用の推移: 2023年 71 → 2024年 59 → 2025年 58 → 2026年 157（2026 年の急増は OpenAlex 側の集計の揺れの可能性あり）
- Hacker News: 論文 PDF への直接の投稿は複数あるが、いずれも 2pt 程度（例: [2pt / 0 コメント](https://news.ycombinator.com/item?id=3464468)）で、「Ask HN」などの議論での言及が中心
- Wikipedia から出典として参照: en: 4 ページ（「No Silver Bullet」「Fred Brooks」など。記事ソース中の DOI 番号の検索で確認）

## この記事から学べること

### 1. 困難を「本質」と「偶有」に分けて考える

改善策を評価するときは、それがどちらの困難に効くのかを問うとよい。
構文や道具の扱いにくさは偶有的な困難で、取り除けば終わる。
一方、何をどういう概念構造として組むかという仕様・設計・テストの難しさは、表現手段をどれだけ良くしても残る。

> I believe the hard part of building software to be the specification, design, and testing of this conceptual construct, not the labor of representing it and testing the fidelity of the representation.

### 2. 偶有的な部分をゼロにしても改善には上限がある

作業時間が概念の部分に偏っているなら、表現の部分をいくら速くしても全体は大きく縮まない。
アムダールの法則と同じ構造の議論である。
新しいツールの効果を見積もるとき、そのツールが削るのが全体の何割なのかを先に考える癖をつけたい。

> Unless it is more than 9/10 of all effort, shrinking all the accidental activities to zero time will not give an order of magnitude improvement.

### 3. 最も難しいのは「何を作るか」を決めること

要求の確定こそが最難関であり、誤ると後から直すのが最も難しい。
顧客自身も欲しいものを分かっていないので、プロトタイプを使って要求を反復的に引き出すことが作り手の最重要の仕事になる。

> The hardest single part of building a software system is deciding precisely what to build.

### 4. ソフトウェアも設計者も「建てる」より「育てる」

最初から完成形を建てるのではなく、まず動くものを作り、機能を足しながら育てていく。
常に動くシステムがあることはチームの士気も高める。

> I find that teams can grow much more complex entities in four months than they can build.

同じ「育てる」の発想は人にも向けられる。
良い実践は教えられるので、悪い設計を良い設計に引き上げることは方法論でできる。
しかし良い設計と偉大な設計の差は方法論では埋まらない。
そのため Brooks は、偉大な設計者を育てる（grow great designers）ことこそ最も重要な取り組みだとする。

> Great designs come from great designers.
