# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：今回の演習については特になし。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加しました。エージェント側のコードと設定は変更せずに確認しました。
- 結果：`--list-tools` に `glossary_get_lecture_summary` が追加されました（設定済みの全サーバーで8ツール）。「第2回では何を学びますか？」では `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、ツールの返した第2回の要点を使って回答しました。モデル応答は2回で、`uv run pytest -q` は21件すべて成功しました。
- 気づき・疑問：公開ツールはMCPサーバーから起動時に取得されるため、サーバー側に登録するだけでエージェント本体を変えずに利用できることを確認しました。
