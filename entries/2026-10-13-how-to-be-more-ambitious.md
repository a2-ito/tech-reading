---
title: "How to be more ambitious: A tutorial for humans with models"
author: "Felix Rieseberg"
category: "AI Adoption"
published: "2026-10-13"
url: "https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/"
reception_checked: "2026-12-15"
hn_points: 30
hn_comments: 6
---

# How to be more ambitious: A tutorial for humans with models

## サマリ

Anthropic で Claude.ai や Claude Code Desktop の開発を率いてきた著者が、「AI はもっと野心的に使うべきだ」という掛け声を具体的な手順に落とし込んだ記事。
出発点は、モデルの能力が一様には伸びておらず、使いこなして飛躍する人と、簡単な質問や文面の手直しに留まる人に分かれているという観察である。
著者は野心を Speed・Altitude・Depth・Range の 4 種に分け、自明な Speed を除く 3 つについて、四半期業績レビュー（QBR）資料の作成や顧客離脱（churn）の分析を例に、それぞれの具体的な手法を示す。
Altitude は個々のタスクより先にある成果を任せること、Depth は一流の専門家の道具と生データまで降りること、Range は複数分野の視点と手法を持ち込むことを指す。
後半では、人間の成果を左右する自己効力感（self-efficacy）の研究や逸話を引き、能力が数週間ごとに跳ねる今こそ「可能だと信じる」技術が要ると結ぶ。

## 一般の評価

_2026-12-15 時点_

- 学術的な被引用数は該当なし（論文ではないため）
- Hacker News: [30pt / 6 コメント](https://news.ycombinator.com/item?id=50100345)（投稿 5 件のうち最大のもの）
- Wikipedia からの参照は確認できず

## この記事から学べること

### 1. Altitude: タスクではなく「その先の成果」を任せる

モデルに渡すタスクは、望む成果に至るための自分の推測にすぎない。
「次に何が起きてほしいか」を問い、個々のクラッシュ修正ではなく「アプリをクラッシュのない状態に保つ」ことを任せるのが Altitude である。
ただし、それを成立させるには人間側のワークフローを変える必要がある。
著者の場合、クラッシュレポートの取得、アプリのバージョンと git コミットの対応付け、Windows・macOS・Linux の実機環境を先に用意し、モデルが自力で再現と検証をできるようにした。

> What's the goal beyond the goal? At the beginning of last year, I still asked Claude to fix individual crashes for me. Eventually I asked Claude to simply keep our apps crash-free.

> Doing this well often involves changing your workflow

### 2. Depth: 語彙ではなく手法を専門家に揃え、検証は外部に置く

「プロとして振る舞って」と頼むと、モデルは語彙だけ切り替えて手法は変えないことが多い。
Markdown の表で済ませようとしたらデータベースや統計モデルを使わせるなど、一流の専門家と同じ道具と生データを使わせるのが要点である。
あわせて著者は、非常識なほど高い目標を当然のものとして与えること、そして自己評価をさせず外部の判定手段で検証することを挙げる。
後者について著者は、いずれモデルの知能向上で解消されると見込みつつ、2026 年 10 月時点では外部検証が必須だとしている。

> When prompted to act like a professional, models often switch vocabulary without actually switching methods.

> I assume that this will eventually be solved with increasing model intelligence, but in October 2026, I implore you to insist on outside validation.

### 3. Range: 名詞を動詞に置き換え、ロールプレイではなく行為を借りる

QBR を「資料」という名詞ではなく、「忙しい人に因果の物語を信じさせ、不確実性の下で 30 分で決めさせる」という動詞で捉え直すと、役立つ分野が見えてくる。
そこからアナリスト、編集者、空売り投資家、法廷会計士といった「チーム」を組む。
ただし口調を真似させても成果は良くならない。
借りるべきは、その職業の人が実際に行う調査や手順である。

> Don't ask the model to write like a short seller, ask it to do what a short seller does to research their position.

### 4. 野心を縛るのは、人間が可能だと信じる範囲（自己効力感）

著者は、人間は可能だと信じる範囲に縛られ、しかも得意と信じられる分野も狭いと指摘する。
具体的で難しい目標を与えると成果が上がるという目標設定研究や、1 マイル 4 分の壁を破った Bannister が唯一の達成者だったのはわずか 46 日間だった例を引き、「可能だと信じる」こと自体が技術として扱えると論じる。
モデルの能力が短い周期で跳ねる状況では、この技術の重要性が増すというのが結論である。

> Self-efficacy isn't a new problem, but it is a more powerful one now. In a world where our abilities make leaps every couple of weeks, we need techniques that allow us to do things we didn't really consider or believe possible.
