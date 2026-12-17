# Learning Lab

技術分野を横断して、小さなステップで学び、実用的な成果物を開発するための個人学習リポジトリ。

## コース

| コース | 目標 | 状態 | 入口 |
| --- | --- | --- | --- |
| Rendering Engine | AIを活用して実用的な3Dレンダラーを開発し、設計を自信をもって説明する | 学習中 | [ロードマップ](courses/rendering-engine/roadmap.md) / [進捗](courses/rendering-engine/progress.md) |

## 学習の進め方

1. 最初に到達目標とロードマップを設定する。
2. 1回につき1つの小テーマを、図や具体例で解説する。
3. 小テスト（原則3問）に自分の言葉で答える。毎回最後に任意の自由質問欄を設ける。
4. AIが採点し、誤解を補足する。必要なら再テスト。
5. 習得結果・次のステップ・教材を記録する。
6. 節目で小規模実装、設計レビュー、成果物の評価を行う。

[学習ルール（AI向け）](AGENTS.md) / [新規コースのテンプレート](templates/course.md) / [レッスンテンプレート](templates/lesson.md) / [学習記録テンプレート](templates/session.md)

## 管理の仕組み

- `courses/<slug>/roadmap.md`：学習順序と到達目標。
- `courses/<slug>/progress.md`：学習状況の正本。実施したことだけを記録する。
- `courses/<slug>/resources.md`：教材のリンク・用途・優先度・確認日。
- `courses/<slug>/lessons/`：順次作成する解説・演習・小テスト。
- `courses/<slug>/logs/`：採点結果、理解の根拠、復習事項。
- `courses/<slug>/project/`：成果物の要件・設計図・ADR・検証記録と実装先。
- GitHub Issues：コースの作業や明確な課題・調査事項。詳細進捗は progress.md とログで管理する。

## 再開方法

AIに「Learning Labのレンダリングエンジン学習の続きをやろう」と伝える。対象コースの progress.md、直近のログ、該当レッスンを確認してから次の学習を開始する。
