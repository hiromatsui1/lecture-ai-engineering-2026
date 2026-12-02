# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：No changes. Your infrastructure matches the configuration.
Terraform has compared your real infrastructure against your configuration and found no differences, so no changes are needed.
Releasing state lock. This may take a few moments...
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：aws_lambda_function.chat: Refreshing state... [id=simplechat-chat]
- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-2cc932dd3b9154d0a69048b558"
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "EMGCJDFHNAWZN"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
　HTTP/2 401 
content-type: application/json
content-length: 26
date: Wed, 02 Dec 2026 03:23:27 GMT
x-amz-apigw-id: HvNPcEznIAMEWHQ=
x-amzn-requestid: 519f6e4d-815f-486e-a720-812e0f1bd871
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 34925ec7a150cd5357223f893ecf7554.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN2-P3
x-amz-cf-id: Z8yDLZp_PurLcfGUo4rUz8b01Aem2TS7J02u_46D2u81-Avdyk1utQ==
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-02T04:25:22.061000+00:00 2026/12/02/[$LATEST]d02c30a198154159b446e85567467c26 Using model: us.amazon.nova-lite-v1:0
2026-12-02T04:25:25.997000+00:00 2026/12/02/[$LATEST]d02c30a198154159b446e85567467c26 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）とQLoRA（Quick Low-Rank Adaptation）は、大規模言語モデルの微調整（fine-tuning）を効率的に行うための技術です。これらは、パラメータの更新を低ランク近似で行うことによって、モデルのパラメータ数を大幅に削減し、メモリ使用量を抑えながら性能を向上させることを目的としています。主な違いは以下の通りです：\n\n### LoRA\n\n1. **基本的なアプローチ**:\n   - LoRAは、重みの更新を低ランク行列の積で近似することで、モデルのパラメータ数を削減します。\n   - 具体的には、各層の重み行列 \\( W \\) を \\( W = W_0 + \\Delta W \\) と表し、\\( \\Delta W \\) を低ランク行列の積で近似します。例えば、\\( \\Delta W = A \\times B \\) のように \\( A \\) と \\( B \\) を低ランク行列として用いることで、\\( W \\) を効率的に更新します。\n\n2. **適応方法**:\n   - LoRAは、元のモデルの重み \\( W_0 \\) に対して、小さな更新行列 \\( \\Delta W \\) を加えることで適応させます。これにより、元の重みのサイズを変更せずに、新しいタスクに適応させることができます。\n\n3. **利点**:\n   - 元のモデルのサイズを維持しながら、パラメータ数を大幅に削減できる。\n   - メモリ使用量が少なくて済むため、より大規模なモデルの微調整が可能になる。\n\n### QLoRA\n\n1. **基本的なアプローチ**:\n   - QLoRAは、LoRAの基本アプローチにさらに改良を加えています。\n   - QLoRAでは、LoRAの低ランク行列を量子化（quantization）して、さらなるパラメータ削減と計算効率の向上を図ります。\n\n2. **適応方法**:\n   - QLoRAは、LoRAの低ランク行列 \\( A \\) と \\( B \\) を量子化し、より少ないビット"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 11, "outputTokens": 512, "totalTokens": 523, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T04:25:26.002000+00:00 2026/12/02/[$LATEST]d02c30a198154159b446e85567467c26 REPORT RequestId: bb7cc6d7-8681-46c1-b753-95c09ac84c84    Duration: 5753.14 ms    Billed Duration: 6113 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 359.01 ms

- 気づき・疑問：
　アプリの公開 URL の初回アクセス時に、招待メールのtemporary passwordを入力したが、invalidと表示されてアクセスできなかった。そこで、ChatGPTに助けてもらい、何とかアクセスができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：初回デプロイ、URL・認証・回答を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
 *公開URLにログインして、"AWSでチャットボットを公開する方法を、分かりやすく教えてください。"と質問した。
 　回答は、以下の通りであった。:
   2026-12-02T06:23:42.052000+00:00 2026/12/02/[$LATEST]1886480031234f0f82a62a40c654010f Bedrock response: {"output": {"message": {"content": [{"text": "AWS（Amazon Web Services）でチャットボットを公開するには、いくつかのステップがあります。以下に、チャットボットの公開方法をわかりやすく説明します。\n\n### 1. チャットボットの開発\n\nまず、チャットボットを開発する必要があります。AWS にはさまざまなサービスがあるので、以下のような選択肢があります：\n\n- **Amazon Lex**: 開発に必要な機械学習技術を提供し、ボットを構築する際に役立ちます。\n- **AWS Lambda**: サーバーレスコンピューティングサービスで、チャットボットのロジックを実行します。\n- **Amazon API Gateway**: API をエンドポイントとして公開し、チャットボットと他のサービスを接続します。\n\n### 2. Amazon Lex でのチャットボット作成\n\nAmazon Lex を使用してチャットボットを作成する方法を説明します。\n\n#### ステップ 1: Amazon Lex コンソールにアクセス\n\nAWS マネジメントコンソールにアクセスし、Amazon Lex サービスを開きます。\n\n#### ステップ 2: ボットを作成\n\n1. **ボット作成**: 新しいボットを作成します。ボットの名前と言語を選択します。\n2. **ボットバージョン作成**: ボットを保存します。\n3. **インテント作成**: ユーザーからの質問やコマンドを処理するインテントを作成します。例えば、「HelloIntent」や「OrderPizzaIntent」などを作成します。\n4. **サンプルユートセリ**: 各インテントに対して、ユーザーがどのように発話するかの例を追加します。\n5. **スロット作成**: インテントの詳細情報を収集するために必要な変数（スロット）を定義します。\n6. **ボット応答**: ユーザーの質問に対するボットの応答を定義します。\n\n#### ステップ 3: ボットをテスト\n\nAmazon Lex コンソールを使用して、ボットをテストします。テキストまたは音声でチャットボットに質問し、適切な応答が得られるか確認します。\n\n### 3. AWS Lambda でロジックを追加\n\nチャットボットの応答をより複雑にしたい場合、AWS Lambda を使用してロジックを追加できます。\n\n#### ステップ 1: Lambda 関数を作成\n\nAWS コンソール"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 18, "outputTokens": 512, "totalTokens": 530, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
   2026-12-02T06:23:42.075000+00:00 2026/12/02/[$LATEST]1886480031234f0f82a62a40c654010f REPORT RequestId: 773a67d4-5e28-4caa-aa4e-8713cbe6bef4    Duration: 5224.66 ms    Billed Duration: 5547 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 322.30 ms
 公開範囲：事前に登録された利用者がログイン可能。
 構成：
 　CloudFront, S3
   Cognito
   API Gateway, Lambda, Bedrock
 月額試算: コストと使用量の概要 情報
          合計コスト: $0.00
          1 か月あたりの平均コスト: $0.00
          サービス カウント: 5　
          月額試算は、月2万回、1回あたり入力2・出力35トークンとして、Bedrock の推論が約 0.17 USD／月です。API Gateway と Lambda を含む小計は 約 0.37 USD／月です。
- AI ツールを使った箇所と、自分で確かめた範囲：
  料金見積ツールは、 bcm-pricing-calculator:ListBillScenarios へのアクセスが拒否されたため、自分で使用条件を定めて月額見積りを行った。
- 気づき・疑問：
　 AWSはシステム構成が複雑であるが、認証基盤Cognitoが独立したコンポーネントとして機能するので、大量のアクセスに対してセキュリティ防御が強いことに気づいた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.pyのrequest_payload に、"system": [{"text": "日本語で、専門用語を避け、3文以内で答えてください。"}]を追加した。
- plan の差分（最後の行と、変わるリソース）：
  aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-02T08:24:55.000+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "E50w3DjWtxK4oChhhbd5jJxgsM4Tri/H8TCaDKYf35s="
        tags                           = {}
    }
  Plan: 0 to add, 1 to change, 0 to destroy.
- 変更の前後の結果（同じ質問での違い）：質問：LoRA とQLoRAの違いは？
　* 変更前の回答：LoRA（Low-Rank Adaptation）と QLoRA（Quality Low-Rank Adaptation）は、大規模言語モデルの微調整（fine-tuning）に使用される技術です。これらは特にパラメータの効率的な更新とメモリ使用量の削減に焦点を当てています。主な違いは以下に要約されています：
    1. **アプローチの違い**:
       **LoRA**: 低ランク行列近似（low-rank matrix decomposition）を使用して、モデルの重みを効率的に更新します。これは、モデルの重み行列を低ランクの行列の積として近似することで、パラメータ数の増加を抑えます。
       **QLoRA**: LoRAの考え方をさらに発展させ、低ランク行列の近似だけでなく、特定のレイヤーの重み更新に制約を加えることで、モデルの品質を向上させます。
    2. **実装の違い**:
       **LoRA**: 重みの更新を低ランク行列の形式で行うことで、パラメータ数を大幅に削減します。これにより、大規模モデルの微調整がより効率的かつメモリ使用量の少ない環境で実行できます。
       **QLoRA**: LoRAの枠組みに加え、特定のレイヤーや特定の条件下で重みの更新を行うことで、モデルの性能と品質をさらに向上させます。具体的には、特定の層のみを低ランク近似に含めることで、パフォーマンスと効率のバランスを取ることができます。
       **パフォーマンスと効率性**:
       **LoRA**: 低ランク行列近似により、モデルの微調整が効率的になり、多くの場合、パラメータ数の増加を抑えつつ性能を維持できます。
       **QLoRA**: LoRAよりも高度な制約を設けることで、さらに高い性能と効率性を実現します。特定の層や条件下での重みの更新を制御することで、モデルの品質を向上させます。
       **主な利点**:
       **LoRA**: メモリ使用量の削減、パラメータ数の増加抑制、効率的な微調整。
       **QLoRA**: さらに高いモデル性能
 *変更後回答：LoRAは学習済みの言語モデルを調整する技術で、QLoRAはより効率的に調整するように改良したものです。LoRAは変更が簡単ですが、QLoRAはさらに少ない計算量で済みます。QLoRAはLoRAの改良版です。

- 戻し方と、戻した結果：
  * 戻し方：simplechat/lambda/index.pyの変更箇所を基に戻した後に、以下のコマンドを実行した。
  BASH
  export AWS_PROFILE=lecture-practical-ai-engineering
　cd /workspaces/lecture-ai-engineering-2026/simplechat/terraform
　terraform plan -out=day7.tfplan
　次に
  BASH
  terraform apply day7.tfplan
  * 戻した結果：同じ質問をすると、変更前と同じ回答をした。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  state に管理中のリソースはありません。
  削除するには、バケット名を入力してください: simplechat-tfstate-643720661590-us-east-1
  Versions: 20 件を削除しました。
  DeleteMarkers: 12 件を削除しました。
  バケット simplechat-tfstate-643720661590-us-east-1 を削除しました。
