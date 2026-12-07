# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + filename         = "./.build/chat_lambda.zip"
      + function_name    = "simplechat-chat"
      + handler          = "index.lambda_handler"
      + memory_size      = 128
      + runtime          = "python3.14"
      + timeout          = 30

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3W3V83GIV10AC`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T00:00:12.957000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-07T00:00:13.701000+00:00 Bedrock response: {"usage":{"inputTokens":1,"outputTokens":50,"totalTokens":51,"cacheReadInputTokenCount":0,"cacheWriteInputTokenCount":0}}
2026-12-07T00:00:13.718000+00:00 REPORT Duration: 2764.72 ms Billed Duration: 3254 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 488.55 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイと動作確認を行い、実測ログ・公開範囲・Terraform state のリソース一覧を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：ログで `us.amazon.nova-lite-v1:0` の使用を確認。ログに記録された3回の呼び出しでは、入力トークンは 1、61、314（平均約125.33）、出力トークンは 50、243、318（平均約203.67）。実行時間は 2764.72 ms、2397.88 ms、2480.39 ms（平均約2547.66 ms）。ログの時刻は 2026-12-07 00:00 UTC 頃。
  - **公開範囲**：CloudFront の画面 URL はインターネットから開けるため URL を共有しない。チャット API もインターネットから到達できるが、`POST /chat` は Cognito の認証が必要で、未ログインの呼び出しは `HTTP/2 401`。Cognito の利用者自身によるサインアップは無効で、Terraform の `allowed_emails` に登録された利用者だけがログインできる。S3 の画面バケットは直接公開せず、CloudFront からの読み取りだけを許可する。
  - **構成**（`terraform state list` で確認）：
    - 画面配信：`aws_cloudfront_distribution.website`（CloudFront）
    - 画面ファイル保存：`aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（S3）。バケット公開アクセスをブロックし、CloudFront OAC 経由で配信。
    - 認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`（Cognito）
    - API 入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod`（API Gateway）。Cognito authorizer で POST を保護。
    - アプリ処理：`aws_lambda_function.chat`（Lambda / Python 3.14）。実行ロールは `aws_iam_role.chat_lambda`、Bedrock 呼び出しと共有ロール引き受けのポリシーは `aws_iam_role_policy.chat_lambda_bedrock`。
    - 回答生成：Lambda から Amazon Bedrock の `us.amazon.nova-lite-v1:0` を呼び出す。
    - ログ：`aws_cloudwatch_log_group.chat_lambda`（CloudWatch Logs）。
    - Terraform state の S3 バケットはアプリ用リソースとは別に作成。
  - **推論の月額試算**：利用者100人 × 1日10回 × 20日 = 月20,000回と仮定。実測3回の平均（入力約125.33、出力約203.67トークン/回）を使う。Amazon Bedrock の料金ページにある Amazon Nova Lite の米国東部（バージニア北部）オンデマンド単価（入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン）で計算：
    - 入力：20,000 × (376 / 3) × $0.06 / 1,000,000 ≈ **$0.1504**
    - 出力：20,000 × (611 / 3) × $0.24 / 1,000,000 ≈ **$0.9776**
    - 推論合計：約 **$1.13 / 月**（無料利用枠を差し引く前）。会話履歴が長くなると入力トークン数が増える。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの料金は含まない。
    - 料金の参照先：[Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/)（2026-12-07 確認）
- AI ツールを使った箇所と、自分で確かめた範囲：AI に記録の整理と月額計算を補助させた。Terraform state の一覧とログ3件、Terraform plan/apply の結果、未認証 API の 401、CloudFront の HTTP 200 をコマンドで確認。ブラウザでのログインと質問送信は自分で行い、画面に回答が出ることを確認した。
- 気づき・疑問：業務で普段利用しているため特になし。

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
