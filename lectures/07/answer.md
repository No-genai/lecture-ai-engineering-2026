# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
- STEP 4 の `cloudfront_distribution_id`：E9G4QIYOAPMN6
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-06T14:43:53.230000+00:00 2026/12/06/[$LATEST]cbda97b6131e4856932ae53be28566da Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:43:55.788000+00:00 2026/12/06/[$LATEST]cbda97b6131e4856932ae53be28566da Bedrock response: {"output": {"message": {"content": [{"text": "私は多くの分野に関する幅広い知識を持っていますが、以下にいくつか例を挙げます：\n\n### 科学と技術\n- **物理学**: ニュートンの運動法則、相対性理論、量子力学など。\n- **化学**: 元素周期表、化学反応、有機化学など。\n- **生物学**: 細胞構造、遺伝学、進化論など。\n- **コンピューターサイエンス**: プログラミング言語（Python、Java、C++など）、アルゴリズム、データ構造など。\n\n### 社会と文化\n- **歴史**: 世界の歴史上の主要な出来事、文明の興亡など。\n- **地理**: 世界の国々、主要な都市、自然地理など。\n- **芸術と文学**: 世界の著名な作家、画家、音楽家など。\n\n### 日常知識\n- **料理**: 様々な国の料理レシピ、食材の知識など。\n- **健康と医療**: 一般的な病気とその予防法、基本的な健康管理など。\n- **旅行**: 世界の主要な観光地、旅行のヒントなど。\n\n### その他\n- **哲学**: 主要な哲学的思想と哲学者。\n- **心理学**: 基本的な心理学理論と用語。\n\nこの情報は常に更新されているため、最新の知識や新しい発見についても対応できます。具体的に知りたい分野があれば、詳しくお聞かせください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 354, "totalTokens": 360, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:43:55.791000+00:00 2026/12/06/[$LATEST]cbda97b6131e4856932ae53be28566da REPORT RequestId: 26388f5e-a7ed-4c21-a8f8-8ea7d4ec7991   Duration: 4388.58 ms    Billed Duration: 4761 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 371.57 ms
2026-12-06T14:44:13.029000+00:00 2026/12/06/[$LATEST]cbda97b6131e4856932ae53be28566da Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:44:14.859000+00:00 2026/12/06/[$LATEST]cbda97b6131e4856932ae53be28566da Bedrock response: {"output": {"message": {"content": [{"text": "私の回答は、幅広い情報源に基づいています。以下に主な情報源を挙げます：\n\n1. **オープンソースデータ**: 公開されているデータベース、学術論文、書籍などから情報を収集しています。\n  \n2. **機械学習モデル**: 自然言語処理技術を用いて、大量のテキストデータから学習し、適切な回答を生成します。\n\n3. **データセット**: 多様なトピックに関するデータセットが利用されており、これにより幅広い知識を提供できます。\n\n4. **開発者コミュニティ**: 開発者や研究者からの貢献により、常に新しい情報や更新が行われています。\n\n5. **事前トレーニング**: 広範囲のテキストデータを使って事前トレーニングされており、これにより一般的な知識や事実に基づいた回答が可能になっています。\n\nこれらの情報源の組み合わせにより、多様なトピックに関する質問に対して、最新かつ適切な回答を提供することができます。ただし、常に情報が更新されているため、最新の知識や新しい発見については常に注意が必要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 374, "outputTokens": 238, "totalTokens": 612, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:44:14.870000+00:00 2026/12/06/[$LATEST]cbda97b6131e4856932ae53be28566da REPORT RequestId: 39519f5c-9557-49b4-84da-19388f92e24a   Duration: 1841.08 ms    Billed Duration: 1842 ms       Memory Size: 128 MB     Max Memory Used: 90 MB

```

- 気づき・疑問：
-plan で作成（add）だけ・変更と削除が 0 件であることを確かめてから apply した。Lambda に許可される操作は bedrock:InvokeModel・bedrock:InvokeModelWithResponseStream と、共有ロールの sts:AssumeRole だけだった。
-ログインせずに API を呼ぶと、Lambda まで届かず API Gateway が 401 を返した。ログにもその呼び出しは出ていない。
-2回目の質問は入力が 374 トークンに増えていた。会話の履歴も毎回入力として送られるため、会話が長くなるほど費用が増えると分かった。
-1回目は Init Duration（コールドスタート）が加わって 4.4 秒、2 回目は 1.8 秒だった。
-つまずいた点：terraform.tfvars ではなく terraform.tfvars.example を編集してしまい、設定が読まれなかった。また export AWS_PROFILE=... はターミナルを開き直すと消えるため、Unable to locate credentials が出た。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 5 までを終え（初回デプロイ、画面からのログインと質問、ログイン前の API の 401 確認、Lambda のログ確認）、動作・公開範囲・構成・月額試算を記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
<動作（Lambda のログより）>
1回目：2026-12-06 14:43 UTC、モデル us.amazon.nova-lite-v1:0、入力 6・出力 354 トークン、実行時間 4,388 ms（うちコールドスタート 372 ms）、メモリ 90 MB / 128 MB
2回目：2026-12-06 14:44 UTC、モデル us.amazon.nova-lite-v1:0、入力 374・出力 238 トークン、実行時間 1,841 ms、メモリ 90 MB / 128 MB
どちらも stopReason は end_turn（途中で切れずに回答が終わった）。共有の Bedrock への切り替え（Switching to the shared Bedrock role）はなく、自分のアカウントの Bedrock で動いた
<公開範囲>
画面の URL：URL を知っていれば誰でも画面は開けるが、ログインしないとチャットは使えない。ログインできるのは allowed_emails に書いた 1 アドレスだけ
サインアップ：画面からはできない（Cognito の allow_admin_create_user_only = true。Create Account のタブもない）
API：Cognito のトークンがない呼び出しは、API Gateway が 401 で返す（Lambda まで届かない）
画面ファイルを置いた S3 バケット：一般公開をすべて禁止し（public access block）、CloudFront（OAC）からの読み取りだけを許可
<構成（役割 → 作られたリソース）>
画面の配信（CDN）：aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website
画面ファイルの保存：aws_s3_bucket.website、aws_s3_bucket_public_access_block.website、aws_s3_bucket_policy.website、aws_s3_object.index_html・config_js・frontend[...]
利用者の認証：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]
API の入口：aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post（認証は COGNITO_USER_POOLS）、aws_api_gateway_authorizer.cognito、aws_api_gateway_stage.prod
アプリの処理：aws_lambda_function.chat（Python 3.14、メモリ 128 MB、タイムアウト 30 秒）、aws_iam_role.chat_lambda
回答の生成：Lambda の環境変数 MODEL_ID（Nova Lite）と、呼び出しの権限 aws_iam_role_policy.chat_lambda_bedrock
ログ：aws_cloudwatch_log_group.chat_lambda（保存期間 7 日）
<月額試算（推論＝Bedrock の利用料だけ）>
前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
1 回あたりのトークン数：ログの 2 回の平均で、入力 190・出力 296（(6+374)÷2、(354+238)÷2）
単価（Nova Lite、us-east-1、オンデマンド、100 万トークンあたり）：入力 $0.06・出力 $0.24
1 回あたり：190 × 0.06 ÷ 1,000,000 ＋ 296 × 0.24 ÷ 1,000,000 ＝ 約 $0.0000824
月額：20,000 回 × $0.0000824 ＝ 約 $1.65
会話を続けると、それまでの履歴も入力に含まれるので、入力トークン数（と費用）は増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない（無料利用枠を引く前の金額も別途確認が必要）

- AI ツールを使った箇所と、自分で確かめた範囲：
AI（Claude）を使った箇所：エラーの意味の確認（Unable to locate credentials、allowed_emails の検証エラーなど）、手順の確認、answer.md の下書きと月額の計算
自分で確かめた範囲：すべてのコマンドの実行と出力の確認、plan の件数（add 36・change 0・destroy 0）と Lambda の権限、画面からのログインと回答、curl の 401、Lambda のログの数値
- 気づき・疑問：
1 回目はコールドスタートで 4.4 秒かかったが、2 回目は 1.8 秒だった。利用者が少ない時間帯は、毎回コールドスタートになるのかが気になった
Nova Lite は月 2 万回でも推論は 2 ドル弱と安かった。講義のクイズのとおり、上位モデルにすると約 88 倍になるので、モデル選びが費用に大きく効くと分かった
2 回目は入力が 374 トークンに増えていた。会話の履歴を全部送る作りなので、長い会話では履歴を短くする工夫が必要だと思った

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
