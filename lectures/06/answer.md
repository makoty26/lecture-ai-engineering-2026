# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

-STEP 1 のツール名: glossary_search_glossary   
-STEP 2 の [tool call]: glossary_search_glossary({'query': '3レベル'})   
-STEP 3 の [tool call]: fetch_fetch({'url': '[https://modelcontextprotocol.io/](https://modelcontextprotocol.io/)'})   
-STEP 4 の [tool call]: aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング とは'})（および aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})）
-感想:
- MCP サーバーの追加でエージェント本体の変更なしにツールが増える仕組みを確認できた。
- `mcp_servers.json` の JSON 構文ミスでサーバーが認識されないケースや、ローカル環境での `GEMINI_API_KEY` 読み込み手順に注意が必要だった。
- `fetch` や外部 URL 接続の MCP サーバーを使う際は、提供元や通信先・権限の管理を事前に確認したい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追記し、`--list-tools` でのツール一覧確認、「第2回では何を学びますか?」に対する `--trace` 実行、`uv run pytest -q` によるテスト実行を行った。
- 結果：エージェント側（`app/mcp_agent.py`・`app/mcp_servers.json`）を変更せずにツール一覧へ `glossary_get_lecture_summary` が追加され、質問時に `glossary_get_lecture_summary({'lecture': 2})` が呼び出されて第2回の講義要点が返答された。`pytest` も全21件がパスした。
- 気づき・疑問：エージェントは起動時にMCPサーバーへ公開ツール一覧（`tools/list`）を動的に問い合わせる仕組みのため、サーバー側の公開定義を1行追加するだけでクライアント側の改修なしに新ツールを利用できる点が確認できた。[cite: 3, 28, 128, 129, 132]
