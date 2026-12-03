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
- STEP 4 の `cloudfront_distribution_id`：E3BQEMRBYHMBOW
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 52, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: ba73cfdc-d305-4c9e-a474-55272ab1e44e    Duration: 2632.77 ms Billed Duration: 3004 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 370.44 ms
```

- 気づき・疑問：
- 気づき・疑問：

1回目の実行でInit Durationが記録されていたため、2回目はコールドスタートが起きず安くなるはずだと予想し、確かめることにした。初回実行の約17分33秒後に再実行し、さらにその約2分23秒後に2回連続で実行した。

しかし予想は外れた。17分33秒後の実行にもInit Duration（277.49ms）が記録されていた。一方、その後に連続して実行した2回には記録されなかった。このとき、連続実行した2回のログストリーム名は直前の実行と同じ（17fd02f2…）であり、同じ実行環境（インスタンス）が使い回されていたことが直接確認できた。初回と17分33秒後の実行は、互いに異なるログストリーム名だった。

ここから、インスタンスの寿命は少なくとも2分23秒より長く、17分33秒より短い範囲にあると推測できる。

さらに興味深かったのは、Init Durationが消えただけでなく、Durationそのものが2624.99msから848.60msへ短縮された点である。差は約1,776msで、表示されていた Init Duration（277.49ms）の6倍以上にあたる。コールドスタートの負担は初期化処理だけでなく、ハンドラ内の1回目の処理（外部サービスへの接続など）にも及んでいると考えられる。つまり、ログに Init Durationとして表示される値は、コールドスタートのコスト全体を表しているわけではない。この数字をコールドスタートの代償とみなすと、大きく過小評価することになる。

課金に使われる Billed Duration で比べると、コールドスタート時が2903ms、再利用時が849msで、約3.4倍の差があった。

以上から、Lambda の利用料金や応答性能を考える際には、単純なリクエスト回数だけでなく、アクセスがどのような時間間隔で発生するかも重要であることがわかった。同じ回数のリクエストでも、利用が集中していればインスタンスが再利用され、応答時間と実行コストの双方で有利になる。宿題の月額試算では、仮定する利用パターンによって Lambda の費用が変わることになる。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装
- やったこと：演習のSTEP 1〜5を通して初回デプロイを完了した
- 基礎の記録（動作・公開範囲・構成・月額試算）：

動作：CloudWatch Logs を確認したところ、2026-12-03 12:38 UTC の実行では Amazon Bedrock の us.amazon.nova-lite-v1:0 モデルが使用されていた。また、"Hello" という入力に対して inputTokens=1、outputTokens=52 が記録され、実行時間は Duration=2632.77ms、Init Duration=370.44ms、課金対象時間は Billed Duration=3004ms であった。
ログイン前の API 呼び出し（401）は Lambda のログに現れず、API Gateway の段階で止まっていることも確認した。

公開範囲：本システムの画面URLはインターネット上に公開されており、URLを知っていれば未認証の利用者でもアクセスできる。実際にログインしていない状態でアクセスした場合でも、ログイン画面そのものは表示された。
このことから、フロントエンドのHTMLやJavaScriptは公開状態で配信されており、保護されているのは画面そのものではなく、チャットボットを利用するためのAPIであることがわかった。
また、サインアップ画面には新規アカウント作成（Create Account）の機能が表示されず、あらかじめ allowed_emails に登録されたメールアドレスを持つ利用者だけがログインできる構成となっていた。
そのため、本システムは完全な一般公開ではなく、画面自体はインターネットから閲覧可能、チャット機能の利用は認可された利用者に限定、未認証または未登録の利用者は利用できない、という限定公開の構成になっていることを確認した。

構成：以下に代表的なリソースをあげる。
　　画面の配信：aws_cloudfront_distribution.website, aws_cloudfront_origin_access_control.website
　　画面ファイルの保存：aws_s3_bucket.website, aws_s3_object.index_html
　　認証：aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot, aws_cognito_user.allowed[0]
　　APIの入口：aws_api_gateway_rest_api.chatbot, aws_api_gateway_stage.prod
　　処理 ：aws_lambda_function.chat, aws_iam_role.chat_lambda
　　回答の生成：aws_lambda_function.chat, aws_iam_role_policy.chat_lambda_bedrock
　　ログ：aws_cloudwatch_log_group.chat_lambda

月額試算：利用者100人が1日10回質問し、月20日利用すると仮定した。
100人 × 10回 × 20日 = 20,000回/月 であった。
使用した Amazon Nova Lite の料金は、
入力: $0.06 / 100万トークン, 出力: $0.24 / 100万トークン である（Amazon Bedrock 料金ページで確認、2026年12月4日）。
1回あたりの推論コストは
1 × (0.06 / 1,000,000) + 52 × (0.24 / 1,000,000) = 0.00001254 ドルとなる。
20,000回利用した場合の推論コストは
20,000 × 0.00001254 = 約0.25ドル/月 となる
ただし、今回の私の入力は "Hello" のみであり、実際のチャットでは会話履歴も入力トークンに含まれるため、利用料金はこれより大きくなると考えられる。また、利用回数だけでなく会話の長さによっても費用は大きく変化すると考えられる。なお、今回の計算は無料利用枠を引く前の金額である。また推論以外にも　利用量に応じた料金がかかる。


- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの実行、plan の確認、apply、ログイン、質問、実験、ログの確認は自分。コマンドの意味の説明、plan の読み方、実験の解釈はAIツールを使用。

- 気づき・疑問：

月額試算を行ったところ、利用者100人が1日10回、20日利用するという仮定でも、推論コストは月額約0.25ドルという結果になった。生成AIは高価なイメージを持っていたため、この金額は予想以上に小さく感じた。
この結果から、実運用では推論そのものよりも、Lambda や API Gateway など周辺サービスのコストが支配的になる可能性があると考えた。実際、今回の実験では Lambda の Billed Duration がコールドスタート時には約3秒、ウォームスタート時には約0.8秒となり、同じ質問回数であっても利用の時間分布によって実行時間が大きく変化することが確認できた。そのため、月額費用はアクセス回数だけでなく、利用がどの程度集中するかによっても影響を受けるのではないかと思った。
また、今回の試算では入力1トークン、出力52トークンであり、コストの大部分は出力トークンによって決まっていた。しかし実際のチャットでは会話履歴が入力として累積されるため、会話が長く続くと入力トークン数が増え、入出力の比率やコスト構造も変化すると考えられる。特に長い会話では、推論回数よりもコンテキスト長の管理のほうが重要になるのではないかと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvarsの model_id = "us.amazon.nova-lite-v1:0" → model_id = "us.amazon.nova-micro-v1:0" へ。理由は設定1か所でモデルを差し替えられるかを確かめるため
- plan の差分（最後の行と、変わるリソース）：最後の行は "0 to add, 1 to change, 0 to destroy"。aws_lambda_function.chat の環境変数 MODEL_ID のみ変更（モデルIDが nova-lite から nova-micro に変更）、コードは不変。terraform state listの結果も不変であった。
- 変更の前後の結果（同じ質問での違い）：モデルは切り替わっていた。"Hello"に対する出力は、52→83トークンと増えたように見えたが、会話履歴が入力に累積していたためであった（inputTokens が 1 → 323）。会話をリセットして条件を揃えたところ、44トークンと減少に転じた。ただし各1回なので明らかな差とは言い切れない。応答時間は同じnova-microのウォーム同士でも717〜1259msとばらつきがあり、比較はできなかった。副産物として、会話履歴の積まれ方（前の回答＋今の入力＋管理情報4トークン）が2例で確認できた。
- 戻し方と、戻した結果：terraform.tfvars の model_id を "us.amazon.nova-lite-v1:0" に書き直して plan と applyを行った。その結果、Plan: 0 to add, 1 to change, 0 to destroy.が表示され、applyでmodel_id = "us.amazon.nova-lite-v1:0"を確認した。さらに再度"Hello"と入力後に、ログで Using model: us.amazon.nova-lite-v1:0 になっていることを確認した。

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
