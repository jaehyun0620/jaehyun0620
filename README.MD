# 金 宰賢（キム・ジェヒョン / KIM JAEHYUN）

バックエンドエンジニアを目指しています。
漢城大学校 IT融合工学部（知能システム・IoT専攻）を2026年8月に首席・早期卒業しました。
問題が起きたときは、その場しのぎではなく、原因を理解できるまで向き合うことを大切にしています。

## 主なプロジェクト

### [ベジカリ](https://github.com/yoichi-globalin/Verucari)｜規格外野菜のECサイト（開発中・5名）

`Java 21` `Spring Boot` `Spring Data JPA` `React` `TypeScript`

- ERDをもとにしたエンティティ設計、共通エラー処理などバックエンドの土台づくりを担当
- メインページAPIを実装。商品ごとの追加クエリ（N+1問題）を避けるため、規格外の理由と画像をまとめて取得
- 収穫日からの経過日数に応じて割引率と現在価格を計算する処理を実装

### [indoor-nav-ai](https://github.com/jaehyun0620/indoor-nav-ai)｜視覚障害者向け室内ナビゲーション（2名）

`Python` `FastAPI` `WebSocket` `YOLOv8` `Gemini API` `Next.js`

- 物体検出の結果をVLMに渡し、AIの誤案内を抑える仕組みを設計
- 25シナリオの比較実験で、障害物の警告漏れを100%から0%に改善
- [日本語の詳しい説明](docs/indoor-nav-ai.md)

### [smartfarm_ai](https://github.com/jaehyun0620/smartfarm_ai)｜家庭用IoT植物自動管理システム（3名・チームリーダー）

`Python` `FastAPI` `scikit-learn` `React` `Arduino` `Jetson Nano`

- センサーの値をもとに、ファンや照明など7つの機器をAIで自動制御
- モデルの再学習、バージョン管理、ロールバックまでAPIとして実装
- [日本語の詳しい説明](docs/smartfarm.md)

### [オグトッパッ](https://github.com/jaehyun0620/Final-05-oguogu)｜地域農産物のECサイト（4名・PL）

`Next.js` `TypeScript` `Zustand` `MongoDB` ／ [デモ](https://final-05-oguogu.vercel.app)

- CRUD機能、状態管理、API連携を担当し、チームのコードレビューを実施
- APIへの過剰なリクエストを、呼び出しの流れを整理して解決

## スキル

| 分野 | 技術 |
|---|---|
| バックエンド | Java, Spring Boot, Spring Data JPA（学習・開発中）, Python, FastAPI |
| フロントエンド | TypeScript, JavaScript, React, Next.js, Zustand, Tailwind CSS |
| AI・IoT | YOLOv8, scikit-learn, Arduino, Jetson Nano, C |
| ツール | Git / GitHub, Figma, Notion |

## 語学

- 韓国語：母語
- 日本語：JLPT N2 受験済み（2026年12月・結果待ち）、BJT 386点
