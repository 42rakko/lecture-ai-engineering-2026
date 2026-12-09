# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  + website_bucket_name        = (known after apply)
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-6437aa4427b395b9bf34c9810c"
- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E1TVACF9Y7HRZY"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T11:52:53.426000+00:00 2026/12/05/[$LATEST]58c2d7524c51491eb87d5dbe580391fe Using model: us.amazon.nova-lite-v1:0
2026-12-05T11:52:56.097000+00:00 2026/12/05/[$LATEST]58c2d7524c51491eb87d5dbe580391fe Bedrock response: {"output": {"message": {"content": [{"text": "「どんな問題」という問いは非常に広範囲に及ぶため、具体的な回答を提供するのは難しいです。しかし、一般的な問題のカテゴリーをいくつか挙げて説明してみましょう。\n\n### 1. **個人的な問題**\n- **健康問題**: 身体的な健康や精神的な健康に関する問題。例えば、慢性疾患、うつ病、不安障害など。\n- **人間関係の問題**: 家族、友人、恋人とのコミュニケーションの問題や対立など。\n- **経済的な問題**: 収入不足、借金、経済的不安など。\n- **キャリアの問題**: 仕事のストレス、キャリアの停滞、転職の悩みなど。\n\n### 2. **社会的な問題**\n- **貧困と格差**: 経済的不平等、貧困層への支援不足など。\n- **教育の問題**: 教育資源の不足、学歴格差など。\n- **環境問題**: 気候変動、環境汚染、自然破壊など。\n- **社会的不平等**: ジェンダー不平等、人種差別、LGBTQ+の権利など。\n\n### 3. **政治的な問題**\n- **政治的腐敗**: 汚職、不正選挙など。\n- **政策の問題**: 社会保障、医療保険、教育政策など。\n- **戦争と平和**: 紛争、テロリズム、軍事介入など。\n\n### 4. **技術的な問題**\n- **サイバーセキュリティ**: データプライバシー、ハッキング、サイバー攻撃など。\n- **技術倫理**: AIの倫理問題、バイオテクノロジーの倫理問題など。\n- **デジタルデバイド**: テクノロジーへのアクセスの不平等など。\n\n### 5. **国際的な問題**\n- **難民問題**: 戦争や迫害による避難民の受け入れなど。\n- **気候変動**: 国際的な協力が必要な地球規模の問題。\n- **貿易紛争**: 国際的な貿易政策や関税問題など。\n\nこれらのカテゴリーは相互に関連していることが多く、複雑な問題を理解するには多角的なアプローチが必要になります。具体的な問題や分野"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 3, "outputTokens": 512, "totalTokens": 515, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T11:52:56.108000+00:00 2026/12/05/[$LATEST]58c2d7524c51491eb87d5dbe580391fe REPORT RequestId: 2867e20e-9876-4bba-b7d0-6a26466cdfc1	Duration: 4506.06 ms	Billed Duration: 4830 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 323.38 ms
```

- 気づき・疑問：
ファイルでデプロイするのは直感的には難しそうであるが、git管理することで操作ログが残るのと同じであり、
自動化することで、手動による手違いや手順の抜けなどもなくなるため、非常に有効な手段だと思った
最初のファイルを作るところは面倒だが、今はLLMである程度作成できるので、その後細かい部分などを補いながら活用するのがいいと思った

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  | 記録すること | 書く内容 |
  |---|---|
  | 動作 | ログで確かめたこと（使った時刻は表示されない、Using model: us.amazon.nova-lite-v1:0、"inputTokens": 11, "outputTokens": 308, "totalTokens": 319、Duration: 4471.89 ms	Billed Duration: 4810 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 337.60 ms） |
  | 公開範囲 | 画面の URL・APIには誰でもアクセスできる・サインアップを、指定したメールアドレスのユーザーのみ。ログインしないとchat画面は開けいないし、APIを利用できない |
  | 構成 | CDN->cloudfront, ストレージ->S3, 認証基盤->cognito, APIの入口->api_gateway, アプリの処理->lambda, LLM API->bedrock |
  | 月額試算 | 下の手順で計算した、推論の月額と、その前提 |
    1. 1 か月の質問数を仮定します（例：利用者 100 人 × 1 日 10 回 × 30 日 = 30,000 回）
    2. 1 回あたりの入力・出力のトークン数(入力10,出力300とする)
    3. Bedrock Nova Lite	入力 100 万トークンあたり約 $0.06、出力 100 万トークンあたり約 $0.24	     
    4. 30000 x (0.06 / 1000000 * 10 + 0.24 / 1000000 * 300) = $2.178
- AI ツールを使った箇所と、自分で確かめた範囲：
  料金表全般をAIツールで確かめたあと、全体的に自分で確かめた
- 気づき・疑問：
  簡単な質問をためしたので、トークン数が過小な気がする。10倍程度になったとしても月$20程度
  ただし上限がないので、使用量に何かしらの制限をつけないといざとなると破産しますね。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvarsのmodelの部分を "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-2-lite-v1:0に変更、簡単にモデルが変更できるかの実証のため
- plan の差分（最後の行と、変わるリソース）：  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-2-lite-v1:0"
- 変更の前後の結果（同じ質問での違い）：v2にしたときの回答がわかりやすくなっている印象があり、絵文字を使って親しみ深い感じがあった。
- 戻し方と、戻した結果：ファイルの該当部分を戻してplanファイルを再作成して、applyした。そもそも、変更したときのplanファイルを別ファイルにしておけば、戻すときにplanファイルを再作成する必要なし。
  Plan: 0 to add, 1 to change, 0 to destroy.

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：GEMINI_API_URL = "https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent","gemini-3.5-flash-lite"
- API の仕様（認証・リクエストとレスポンスの形）： API キー認証, json
- API キーの渡し方：HTTP ヘッダーに API キーを付けて渡す
- 観測した失敗と、その原因・修正の根拠：元に戻したとき、index.py と lambda.tf は git restore で戻ったが、terraform.tfvars は Git の管理外なので model_id が gemini-3.5-flash-lite のまま残った。Bedrock に Gemini のモデル名を渡すことになり、500 になった（ログ：ValidationException: The provided model identifier is invalid）。
- 動作の結果（Lambda のログなど）："usageMetadata": {"promptTokenCount": 11, "candidatesTokenCount": 508, "totalTokenCount": 519, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 11}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "3hwVa-bqM9f7ytMP6tvzqAo"
    Duration: 4956.93 ms	Billed Duration: 5225 ms	Memory Size: 128 MB	Max Memory Used: 91 MB	Init Duration: 267.94 ms
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  Plan: 3 to add, 3 to change, 3 to destroy.
  Using model: us.amazon.nova-lite-v1:0

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
    1. 壊れていない：Green のログに Error の行が 0 件
    2. 遅くなっていない：Green の Duration が Blue 以下
    3. 回答がまともである：意味の通らない文や空の回答がない
    4. メモリが足りる：Max Memory Used が 128MB 未満
- 2-1 Green の変更：モデルを"us.amazon.nova-micro-v1:0" に変えた 
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.
  - カナリア：Plan: 0 to add, 2 to change, 0 to destroy.
  - 切り替え：Plan: 0 to add, 1 to change, 0 to destroy.
  - 切り戻し：Plan: 0 to add, 1 to change, 0 to destroy.
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 回数：30 回 × 3 回 = 90 回で、v1 = 83 回、v2 = 7 回（約 7.8%。各回の v2 は 2・2・3 回）
  - モデル：v1 は us.amazon.nova-lite-v1:0、v2 は us.amazon.nova-micro-v1:0
  - エラー：v1 は 0 / 83、v2 は 0 / 7
  - 応答時間（コールドスタートを除く中央値）：v1 は 534ms（n=81、385〜1703ms）、v2 は 473ms（n=5、306〜644ms）
  - コールドスタート：v1 は 2406・2682ms、v2 は 2398・2477ms でほぼ同じ
  - 回答：どちらもあいさつと質問の促し。v2 のほうが短い（outputTokens の平均 v1 71、v2 37）
- 2-1 切り替えたか、切り戻したか、その理由：切り替えた。先に決めた 4 つの基準（エラー 0 件、Duration が Blue 以下、回答がまとも、Green 3 件以上）をすべて満たしたため。ただし、Green の件数は 5 件と少なく、速さの差（約 60ms）は誤差の範囲かもしれない
- 2-1 切り戻しにかかった時間：real	0m11.115s user	0m7.619s sys	0m0.707s
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
    terraformを通さずに切りもどしたときreal	0m1.662s user	0m0.944s sys	0m0.100s でファイルの書き直しも不要なので速いのは分かったが、現状とファイルの内容を合わせるためにterraformを通したほうが良さそう
- 2-2 使った AI と、指示（貼り付け）：opus5.5 medium
    ```text
    simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
    作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。

    Green の変更：<例：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）>
    判断の基準：<例：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）>

    次のルールを必ず守ってください。
    - 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
      1. Green を出す terraform apply の前（plan の結果を報告する）
      2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
      3. 切り替え（または切り戻し）の terraform apply の前
    - terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
    - terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
    - 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
    - アカウント ID・メールアドレス・トークンを報告に書かない
    - 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
    ```
- 2-2 ① デプロイの報告と、自分の判断：承認 ①：Green を出す apply の前（plan の報告）、承認
- 2-2 ② カナリアの状況の報告と、自分の判断：承認 ②：カナリアの確認の結果、承認
- 2-2 ③ 切り替えの報告と、自分の判断：承認 ③：切り戻しの apply の前（plan の報告）、承認
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
    作業を止めて承認を得ること自体は行っていたが、タイミングがずれていた。
      デプロイの報告　→　Green を出す apply の前
      切り替えの報告　→　切り戻しの apply の前


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：2026-12-10）
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-213467434636-us-east-1 を削除しました。
