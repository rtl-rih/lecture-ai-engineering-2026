# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials, glossary_search_glossary
- STEP 2 の [tool call]：   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：awsはinput, outputが明確に定義されている

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py を開き、TODO 行下に、server.tool()(tools.get_lecture_summary)を追加
- 結果：[tool call]にglossary_get_lecture_summaryが呼び出されるようになった。
uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**について学びます。

### 主な内容
- **事前学習とファインチューニングの違い**：ファインチューニングが向く場面・向かない場面を理解します。
- **SFT（教師あり微調整）**：入力と望ましい出力のペアでモデルを追加学習させる仕組みやデータの扱い方を学びます。
- **PEFTとLoRA**：全パラメータを更新するのではなく、小さな低ランク行列だけを効率的に学習させる「LoRA」の考え方を理解します。
- **QLoRAとの関係**：ベースモデルを量子化してLoRAを適用する方法などについても触れます。
- **演習**：Google Colab上で小さなモデルを実際にファインチューニングし、学習前後での変化を体験します。

（関連する回：第2回）

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 208 tokens / モデル応答 2 回
- 気づき・疑問：ツールをローカルで定義してサーバーに登録できる手段があるのは、唐突な変更などに対応しやすい。しかしサーバー側で定義できるならそちらでやる方が効率が良い気がする。
