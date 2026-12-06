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
- STEP 4 の `cloudfront_distribution_id`：E3IY14XCNJQG0Z
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-06T13:43:45.858000+00:00 2026/12/06/[$LATEST]aa40efecc5414c7b9add0c80ecf80740 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:43:47.136000+00:00 2026/12/06/[$LATEST]aa40efecc5414c7b9add0c80ecf80740 Bedrock response: {"output": {"message": {"content": [{"text": "AI（人工知能）は、コンピューターが人間の知能を模倣し、学習、推論、問題解決、自然言語処理などを行う技術です。データを分析し、パターンを認識することで、自動化された意思決定や知識の獲得が可能になります。AIは、様々な分野で応用され、人間の作業を補助し、効率化を推進しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 96, "totalTokens": 110, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:43:47.138000+00:00 2026/12/06/[$LATEST]aa40efecc5414c7b9add0c80ecf80740 REPORT RequestId: 8e0665a2-f2c9-4911-aa39-6ca1192b8afa    Duration: 3157.16 ms    Billed Duration: 3495 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 337.46 ms
```

- 気づき・疑問：Terraformでは、実際にAWSリソースを作成する前に、planによって作成・変更・削除されるリソースを確認できることが分かった。また、Lambdaの実行環境やメモリ、タイムアウト、Bedrockへのアクセス権限まで事前に確認できるため、意図しない変更を防ぐうえで重要な仕組みだと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformを用いてAWSにチャットアプリをデプロイし、ログイン認証、AIによる回答生成、未認証アクセスの拒否、Lambdaの実行ログを確認した。また、AWSリソースの構成を確認し、推論の月額費用を試算した。
- AI ツールを使った箇所と、自分で確かめた範囲：

  **1. 動作**
  - 実行日時：2026年12月6日 22時43分頃（日本時間）
  - 使用モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0）
  - 入力トークン数：14
  - 出力トークン数：96
  - 合計トークン数：110
  - Lambdaの実行時間：3157.16 ms
  - 課金対象時間：3495 ms
  - 最大メモリ使用量：90 MB（設定値128 MB）
  - ログイン後に質問を送信し、正常に回答が返ることを確認した。

  **2. 公開範囲**
  - 画面はCloudFrontを通じてインターネットからアクセスできる。
  - ログインできるのはallowed_emailsに登録された利用者に限られる。
  - 一般利用者が自由にサインアップすることはできない。
  - 認証情報なしでAPIを呼び出すとHTTP/2 401が返り、AIによる回答生成は利用できない。
  - S3バケットへの直接の一般公開は禁止されている。

  **3. 構成**
  terraform state listを実行し、36個の管理対象リソースと8個のデータソースを確認した。

  | AWSサービス | リソース | 役割 |
  |---|---|---|
  | CloudFront | aws_cloudfront_distribution.website | 画面の配信 |
  | S3 | aws_s3_bucket.website | 画面ファイルの保存 |
  | Cognito | aws_cognito_user_pool.chatbot | 利用者の認証 |
  | API Gateway | aws_api_gateway_rest_api.chatbot | APIの入口 |
  | Lambda | aws_lambda_function.chat | アプリの処理 |
  | Bedrock | aws_iam_role_policy.chat_lambda_bedrock | Bedrockへのアクセス権限 |
  | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda | ログの保存 |

  Bedrockは既存のマネージドサービスを利用するため、モデル自体はTerraformの管理対象リソースには含まれない。

  **4. 月額試算**
  - 利用者数：100人
  - 1人あたりの質問数：1日10回
  - 月間利用日数：20日
  - 月間質問数：100 × 10 × 20 = 20,000回
  - 1回あたりの入力トークン数：14
  - 1回あたりの出力トークン数：96
  - 入力単価：100万トークンあたり0.06ドル
  - 出力単価：100万トークンあたり0.24ドル

  入力費用：20,000 × 14 × 0.06 ÷ 1,000,000 = 0.0168ドル

  出力費用：20,000 × 96 × 0.24 ÷ 1,000,000 = 0.4608ドル

  推論の月額：0.0168 + 0.4608 = 0.4776ドル

  1ドル150円と仮定すると、約72円/月となる。

  無料利用枠を差し引く前の推論費用であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まない。無料利用枠の適用条件は未確認である。また、会話履歴が長くなると入力トークン数が増え、費用も増加すると考えられる。

  料金参考資料：
  - https://aws.amazon.com/bedrock/pricing/
  - https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用して、コマンドの実行手順、エラーへの対処、ログの読み方、AWSリソースの役割の整理、料金調査、月額費用の計算、提出用文章の作成を行った。自分でターミナルのコマンドを実行し、Terraformのplanとapplyの結果、ブラウザでのログインと回答生成、HTTP 401、Lambdaのログ、リソース一覧、使用モデルを確認した。料金単価はAIによる調査結果を利用した。

- 気づき・疑問：チャットアプリをクラウド上で動かすためには、AIモデルだけでなく、画面配信、認証、API、処理、ログ管理など複数のサービスが必要であることが分かった。また、Terraformによってこれらのリソースを一括管理できることや、認証によって利用者を制限する重要性を理解した。月額費用の試算を通じて、利用者数や質問回数、トークン数によって費用が変化するため、実際の利用状況を把握することが重要だと感じた。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット `simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を削除しました。
- AWSマネジメントコンソールでの確認：S3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logsを確認し、今回作成したリソースが残っていないことを確認した。