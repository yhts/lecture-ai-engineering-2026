# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：jsonファイルをちょっと変えるだけで接続先を帰ることができてすごいなと思いました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：
    ①mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加、
    ②uv run python -m app.mcp_agent --list-tools、uv run python -m app.mcp_agent --trace \
"第2回では何を学びますか？ "で確認。
　→すでにある Python の関数（tools.get_lecture_summary）を、MCP サーバー経由でエージェントから呼べるようにする

- 結果：  glossary_get_lecture_summary({'lecture': 2})
- 気づき・疑問：MCPサーバーからいろんなもの経由でツールを持って来れることはわかったが、どのぐらいの量なら、遅延なく持って来れるんだろう、という点が気になりました。
