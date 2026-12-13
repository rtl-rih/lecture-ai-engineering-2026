# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E26CFD500MBT5J
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
content-type: application/json
content-length: 26
date: Sun, 13 Dec 2026 13:52:58 GMT
x-amz-apigw-id: IU5xRHJgIAMECHg=
x-amzn-requestid: 9dd4fd74-d0cb-4e8c-b385-59947bfa142d
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 efe5f0e96ead07ee595e7c7461a2c71a.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN3-P4
x-amz-cf-id: NipMavJdoK7zhr2FKiQ5SfQ22zVRZCKM315kaIRkVPRDsluTdeHijg==

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-13T14:12:12.453000+00:00 2026/12/13/[$LATEST]441ccee02a1d4b83b4ed49117612cf83 Using model: us.amazon.nova-lite-v1:0
2026-12-13T14:12:13.755000+00:00 2026/12/13/[$LATEST]441ccee02a1d4b83b4ed49117612cf83 Bedrock response: {"output": {"message": {"content": [{"text": "それは良かったです！何か楽しいことをしたり、最近のニュースや興味深い話題について話しましょうか？何か具体的な質問や話したいトピックがあれば教えてください。また、何か特別な計画や目標があれば、それについても話すことができますよ。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 45, "outputTokens": 66, "totalTokens": 111, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T14:12:13.774000+00:00 2026/12/13/[$LATEST]441ccee02a1d4b83b4ed49117612cf83 REPORT RequestId: 6bbc5aa3-3aa8-43fe-89e2-cefc9fea381d  Duration: 3231.15 ms    Billed Duration: 3590 ms        Memory Size: 128 MB     Max Memory Used: 90 MB        Init Duration: 358.52 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
## 1. 動作

### 1-1. 質問と回答

#### 実行したこと

公開URLからアプリにアクセスし、短い質問を送信した。

#### 送信した質問

```text
こんにちは
```

#### アプリに表示された回答

```text
こんにちは！今日はどのようなお手伝いができますか？何か質問や話したいことがありましたら、遠慮なくお知らせください。元気でしたか？
```

#### 動作確認の結果

```text
適切に回答を返した。
```

### 1-2. ログの確認

#### 実行したこと

リクエストIDを手がかりにログを確認した。

#### 確認したログの場所

```text
CloudWatch Logs
```

#### ログの該当部分

```text
2026-12-13T13:52:44.885Z
Processing message: こんにちは
2026-12-13T13:52:44.885Z
Using model: us.amazon.nova-lite-v1:0
2026-12-13T13:52:44.904Z
Calling Bedrock invoke_model API with payload: {"messages": [{"role": "user", "content": [{"text": "こんにちは"}]}], "inferenceConfig": {"maxTokens": 512, "stopSequences": [], "temperature": 0.7, "topP": 0.9}}
2026-12-13T13:52:45.777Z
Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いができますか？何か質問や話したいことがありましたら、遠慮なくお知らせください。元気でしたか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 35, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T13:52:45.779Z
```

#### ログから分かったこと

```text
どういった応答がなされているか、時系列で確認できる。
tokenも詳細にわかる。
```

---

## 2. 公開範囲

#### `plan` の該当部分

```text
# aws_api_gateway_authorizer.cognito will be created
  # aws_api_gateway_deployment.chatbot will be created
  # aws_api_gateway_gateway_response.cors["DEFAULT_4XX"] will be created
  # aws_api_gateway_gateway_response.cors["DEFAULT_5XX"] will be created
  # aws_api_gateway_integration.chat_post will be created
  # aws_api_gateway_integration.options["chat"] will be created
  # aws_api_gateway_integration.options["root"] will be created
  # aws_api_gateway_integration_response.options["chat"] will be created
  # aws_api_gateway_integration_response.options["root"] will be created
  # aws_api_gateway_method.chat_post will be created
  # aws_api_gateway_method.options["chat"] will be created
  # aws_api_gateway_method.options["root"] will be created
  # aws_api_gateway_method_response.options["chat"] will be created
  # aws_api_gateway_method_response.options["root"] will be created
  # aws_api_gateway_resource.chat will be created
  # aws_api_gateway_rest_api.chatbot will be created
  # aws_api_gateway_stage.prod will be created
  # aws_cloudfront_distribution.website will be created
  # aws_cloudfront_origin_access_control.website will be created
  # aws_cognito_user.allowed[0] will be created
  # aws_cognito_user_pool.chatbot will be created
  # aws_cognito_user_pool_client.chatbot will be created
  # aws_lambda_permission.api_gateway will be created
```

### 2-4. AWS側で確認した認証・公開範囲

#### Cognitoの確認結果

```text
Cognitoに認証用のユーザープールが作成されていた
私だけが存在していた
```

#### API Gatewayの確認結果

```text
methodタイプが/-options-であることが確認できた
リクエストなしでは実行されないことがわかる
```

---

## 3. 構成

#### `plan` で確認した主なリソース

```text
data.aws_iam_policy_document.website_bucket
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
```

---

## 4. 月額試算

{"inputTokens": 45, "outputTokens": 66, "totalTokens": 111, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

### 4-1. 試算の前提

| 項目 | 設定値 |
|---|---:|
| リージョン | us-east-1 |
| 1か月の質問回数 | 25000 回 |
| 1回あたりの入力トークン数 | 50 |
| 1回あたりの出力トークン数 | 65 |
| 通貨 | USD |
| 試算日 | 2026/12/14 |

### 4-2. 利用量の計算

```text
月間入力トークン数：
25000 × 50
= 1250000

月間出力トークン数：
25000 × 65
= 1625000
```

### 4-3. 公式単価

| 対象 | 公式単価 | 参照した公式料金表 |
|---|---:|---|
| Amazon Nova Lite 入力 | $0.06／100万トークン | 米国・Standardオンデマンド |
| Amazon Nova Lite 出力 | $0.24／100万トークン | 米国・Standardオンデマンド |

### 4-4. AIモデルの計算

```text
月入力費用：
1250000 ÷ 1,000,000 × 0.06
= $0.075

月出力費用：
1625000 ÷ 1,000,000 × 0.24
= $0.39
```

- AI ツールを使った箇所と、自分で確かめた範囲：全て使用、出力結果は確かめた
- 気づき・疑問：費用がそこまでかからない

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：　最終課題提出日）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-id-us-east-1 を削除しました。
