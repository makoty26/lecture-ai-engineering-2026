# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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
- STEP 4 の `cloudfront_distribution_id`：E3SWHQ4V33MK72
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/1.1 401 Unauthorized
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T05:14:30.667000+00:00 2026/12/06/[$LATEST]2f6348a26f6c4577b423d4cfffeaa57b Using model: us.amazon.nova-lite-v1:0
2026-12-06T05:14:32.574000+00:00 2026/12/06/[$LATEST]2f6348a26f6c4577b423d4cfffeaa57b Bedrock response: {"output": {"message": {"content": [{"text": "「今日は何の日」かは、具体的な日付がわかっていないと特定できません。しかし、一般的に「今日は何の日」という表現は、特定の記念日やイベント、歴史的出来日などを知るための問いかけとして使われます。\n\n例えば、日本では以下のような記念日などが設定されています：\n\n- **1月1日**: 大みそか\n- **1月2日**: 鏡開き\n- **1月15日**: 成人の日（第二月曜日）\n- **2月14日**: バレンタインデー\n- **3月3日**: ひな祭り\n- **4月1日**: エイプリルフール\n- **5月5日**: 子供の日\n- **7月7日**: 七夕\n- **9月15日**: 敬老の日（第三月曜日）\n- **10月10日**: 体育の日（第２月曜日）\n- **11月23日**: 勤労感謝の日\n- **12月23日**: 防災・防火デー\n\nもし具体的な日付を教えていただければ、その日に関連する記念日やイベントについて詳しく説明できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 269, "totalTokens": 274, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T05:14:32.586000+00:00 2026/12/06/[$LATEST]2f6348a26f6c4577b423d4cfffeaa57b REPORT RequestId: 69f769cb-a356-4f48-b192-70991118981a    Duration: 3811.19 ms    Billed Duration: 4193 ms       Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 381.73 ms

```

- 気づき・疑問：
- `terraform plan` で作成される36リソースやIAM権限（Bedrockの呼び出し権限のみ）を適用前に確認でき、`allowed_account_ids` で別アカウントへの誤適用を防げる仕組みが実用的だった。
- 未認証のAPI呼び出しはAPI Gateway（Cognito認証）の段階で401として遮断され、Lambdaが実行されないことをログと合わせて確認できた。
- Lambdaのログから、初回呼び出し時のコールドスタート（Init Duration: 約382ms）や、1回の質問あたりのトークン数（入力5・出力269）・実行時間（約3.8秒）を具体的に把握できた。
- Windows（PowerShell）環境で進めたことで、AWS CLI/TerraformのPATH反映や、オプション引数のクォート指定、`.sh` スクリプトのGit Bash経由実行など、OS・シェル固有の差分への対処も確認できた。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 5 までを完了し、実行ログ・公開範囲・Terraform リソース構成を確認したうえで、実測トークン数をもとに推論の月額費用を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作（ログで確認した内容）**
    - 時刻：2026-12-06T05:14:30〜05:14:32 UTC（JST 14:14）
    - 使ったモデル：`us.amazon.nova-lite-v1:0`
    - トークン数：入力 5 tokens、出力 269 tokens、合計 274 tokens
    - 実行時間：Duration 3811.19 ms（Billed Duration 4193 ms、初回コールドスタート Init Duration 381.73 ms）、メモリ使用量 90 MB / 128 MB
  - **公開範囲**
    - 画面の URL（CloudFront）：URLを知っていればログイン画面自体は誰でも開ける。
    - サインアップ：Cognito の設定（`allow_admin_create_user_only = true`）により画面からの新規登録は不可。`allowed_emails` に登録したメールアドレスのみログイン可能。
    - API（API Gateway）：Cognito 認証（Authorizer）が必須。ログインせずに呼び出すと `401 Unauthorized` となり、Lambda や Bedrock は実行されない。
  - **構成（役割と Terraform リソースの対応）**
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_authorizer.cognito` など
    - アプリの処理：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`
    - 回答の生成：`aws_iam_role_policy.chat_lambda_bedrock`（Bedrock の呼び出し権限）と Lambda 環境変数 `MODEL_ID`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算（推論費用・無料利用枠を引く前）**
    - 前提（質問数）：利用者 100人 × 1日 10回 × 20日 = 20,000回/月
    - 前提（1回あたりのトークン数）：STEP 5 のログ実測値（入力 5 tokens、出力 269 tokens）
    - 月間トークン数：入力 100,000 tokens（0.1M）、出力 5,380,000 tokens（5.38M）
    - 単価（Amazon Nova Lite / 米国内 Standard 従量料金）：入力 $0.06 / 1M tokens、出力 $0.24 / 1M tokens
    - 計算式：$0.1 \times \$0.06 + 5.38 \times \$0.24 = \$0.006 + \$1.2912 = \$1.2972$（約 **$1.30 / 月**）
    - 補足：会話を続けると履歴が入力に含まれるため、実運用では入力トークン数と費用はさらに増える。これとは別に Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料も発生する。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：Windows（PowerShell）環境でのコマンド読み替え確認、`answer.md` の記載内容の整理と月額試算の検算。
  - 自分で確かめた範囲：`aws sts get-caller-identity`・`terraform plan` / `apply` / `state list` の実行と出力確認、ブラウザでのログインとチャット応答、未認証 `curl` の 401 応答、CloudWatch Logs の実測値確認。
- 気づき・疑問：
  - 実測ログのトークン数と単価から積み上げると、Nova Lite の推論単価自体は非常に安価だが、会話履歴の蓄積や他のAWSサービス費用も含めて見積もる必要があることが分かった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。
