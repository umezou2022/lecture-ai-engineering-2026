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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3873HB1CLFTE9
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T23:53:27.632000+00:00 2026/12/04/[$LATEST]518bb5c7542049f5b1815e5acf46d43d Using model: us.amazon.nova-lite-v1:0
2026-12-04T23:53:28.507000+00:00 2026/12/04/[$LATEST]518bb5c7542049f5b1815e5acf46d43d Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがあれば、いつでもどうぞ。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 33, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T23:53:28.511000+00:00 2026/12/04/[$LATEST]518bb5c7542049f5b1815e5acf46d43d REPORT RequestId: 79215426-1a43-4440-9db2-a084d8ccb65a    Duration: 2574.45 ms    Billed Duration: 2910 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 335.17 ms
```

- 気づき・疑問：
Terraformを使うとIaCの仕組みで定義済みの形に実行してくれることを学べましたが、AWSの仕組みを理解してから実行しないと自分では作れないと理解しました。
外部への公開は、仕組みを理解しどこに穴があるか理解しないと難しく、どのように確認すれば万全かが気になりました。（今回はcurlで外部アクセスできないことを確認）

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

動作
時刻：2026-12-05 08:53:27
使ったモデル：us.amazon.nova-lite-v1:0
トークン数：入力： 2トークン、 出力： 33トークン、（合計： 35トークン）
実行時間：2574.45 ms（課金対象時間： 2910 ms、初回初期化： 335.17 ms、最大メモリ使用量 90 MB / 128 MB

公開範囲
画面URL：URLを知っていれば誰でもログイン画面までは表示できる（CloudFront）
サインアップ：招待制となっているため事前に登録したメールアドレスユーザのみが登録できる（Cognite）
API：認証済みのユーザのみが利用可能（API Gateway）
チャット：サインアップ済ユーザのみ

構成
| アプリの役割 | AWS サービス・機能 | 対応する主な Terraform リソース（`terraform state list` の出力） |
| :--- | :--- | :--- |
| 公開配信（CDN・HTTPS） | **Amazon CloudFront**<br>S3 の画面ファイルをインターネットへ HTTPS で配信 | ・`aws_cloudfront_distribution.website`<br>・`aws_cloudfront_origin_access_control.website`（S3 への安全な接続制御） |
| 画面ソース格納 | **Amazon S3**<br>HTML・JS・CSS・設定ファイルの保管と外部からの直接アクセス遮断 | ・`aws_s3_bucket.website`<br>・`aws_s3_object.index_html` / `aws_s3_object.config_js` / `aws_s3_object.frontend[...]`<br>・`aws_s3_bucket_public_access_block.website` / `aws_s3_bucket_policy.website` / `aws_s3_bucket_cors_configuration.website` |
| 認証機能（招待制） | **Amazon Cognito**<br>許可されたユーザー（`allowed_emails`）の管理とログイン認証 | ・`aws_cognito_user_pool.chatbot`<br>・`aws_cognito_user_pool_client.chatbot`<br>・`aws_cognito_user.allowed[0]` |
| API 受付・認可 | **Amazon API Gateway**<br>Cognito の認証を確認し、正規のリクエストを Lambda へ中継 | ・`aws_api_gateway_rest_api.chatbot`<br>・`aws_api_gateway_authorizer.cognito`（トークン検証）<br>・`aws_api_gateway_resource.chat` / `aws_api_gateway_method.chat_post` / `aws_api_gateway_integration.chat_post`<br>・`aws_api_gateway_deployment.chatbot` / `aws_api_gateway_stage.prod`<br>・`aws_api_gateway_method.options[...]` / `aws_api_gateway_gateway_response.cors[...]`（CORS 設定） |
| サーバーレス実行環境 | **AWS Lambda**<br>質問文を受け取り Bedrock を呼び出す処理とログ出力・権限管理 | ・`aws_lambda_function.chat`<br>・`aws_lambda_permission.api_gateway`（API Gateway からの起動許可）<br>・`aws_iam_role.chat_lambda` / `aws_iam_role_policy.chat_lambda_bedrock` / `aws_iam_role_policy_attachment.chat_lambda_basic`<br>・`aws_cloudwatch_log_group.chat_lambda`（実行ログ保存） |
| LLM エンジン | **Amazon Bedrock**<br>質問に対する回答生成（既存マネージドサービスのため新規作成リソースはなし） | ※ 新規作成リソースなし（`aws_iam_role_policy.chat_lambda_bedrock` と Lambda の環境変数経由で `us.amazon.nova-lite-v1:0` を呼び出し） |

月額試算
使用モデル：us.amazon.nova-lite-v1:0 / us-east-1
入力単価：$0.06 / 100万トークン = $0.00000006
出力単価：$0.24 / 100万トークン = $0.00000024
月間質問数：20,000回（仮定）
1回あたりのコスト：2 * 0.00000006 + 33 * 0.00000024 = 0.00000804
月間コスト：20000 * 0.00000804 = 0.1608
∴約$0.16/月（$1 = ￥150とすると、約￥24）

- AI ツールを使った箇所と、自分で確かめた範囲：
構成で不明な部分はAIツールを使って確認

- 気づき・疑問：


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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
