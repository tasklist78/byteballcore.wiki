Byteballでユーザー定義のアセットを開始するには、2つの手順を完了する必要があります
*あなたの資産を定義します。資産定義は、Byteball DAGに送信する特殊なタイプのメッセージです（支払いとは異なります）
*それを使う最初のトランザクションを送信して資産を発行する

＃新しい資産の定義

資産定義取引のサンプルはhttps://github.com/byteball/headless-byteball/blob/master/play/create_asset.jsでご覧ください。

新しいアセットを定義するには、ヘッドレスウォレットが必要です。あなたの依存関係：
`` ``
"依存関係"：{
"headless-byteball"： "git + https：//github.com/byteball/headless-byteball.git"、
"byteballcore"： "0.2.33"、
.....
}
`` ``
あなたのモジュールで：
`` ``
var headlessWallet = require（ 'headless-byteball'）;
`` ``
次に、この関数を呼び出して新しいアセット定義を作成します。
`` ``
var composer = require（ 'byteballcore / composer.js'）;
composer.composeAssetDefinitionJoint（my_address、asset、headlessWallet.signer、コールバック）;
`` ``
ここで、my_addressは、資産定義メッセージを投稿するために使用するアドレスです。アドレスは、少なくとも取引手数料（約1000バイト）を支払うために資金提供されなければならない。

`asset`はあなたの資産のプロパティを記述するjavascriptオブジェクトです。次に例を示します。
`` ``
var asset = {
キャップ：1000000、
is_private：false、
is_transferrable：true、
auto_destroy：false、
fixed_denominations：false、
issued_by_definer_only：true、
cosigned_by_definer：false、
spender_attested：false
}
`` ``
`` cap``は、発行可能なコインの総数（マネーサプライ）です。省略された場合、数値は無制限です。

`is_private`：アセットがプライベート（blackbytesなど）か、公開されているか（バイトに似ているか）を示します。

`is_transferrable`：アセットが任意のパーティー間で自由に転送できるかどうか、またはすべての転送に送信者または受信者のどちらかの定義者アドレスが含まれるかどうかを示します。後者は有用であり得る。再販することができないロイヤリティポイントについては、

`auto_destroy`：資産が定義者アドレスに送られるときに資産が破壊されるかどうかを示します。

`fixed_denominations`：資産が黒バイトに類似した限定金種のコイン（紙幣）として存在するかどうかを示します。それが `true`の場合、定義には、すべての金種の配列とその金種のコインの数であるプロパティ` denominations`も含まれていなければなりません：
`` ``
var asset = {
....
fixed_denominations：true、
金種：
{名詞：1、count_coins：1e10}、
{名詞：2、count_coins：2e10}、
{名詞：5、count_coins：1e10}、
{名詞：10、count_coins：1e10}、
{名詞：20、count_coins：2e10}、
{名詞：50、count_coins：1e10}、
{名詞：100、count_coins：1e10}、
{名詞：200、count_coins：2e10}、
{デノミネーション：500、カウント_コイン：1e10}、
{名詞：1000、count_coins：1e10}、
{名詞：2000、count_coins：2e10}、
{名詞：5000、count_coins：1e10}、
{デノミネーション：10000、カウント_コイン：1e10}、
{デノミネーション：20000、カウント_コイン：2e10}、
{デノミネーション：50000、カウント_コイン：1e10}、
{デノミネーション：100000、カウント_コイン：1e10}
]
};
`` ``

`issued_by_definer_only`：資産が定義者アドレスによってのみ発行可能かどうかを示します。 `false`の場合、誰でも資産を発行できます。この場合、` cap`は無制限でなければなりません。

`cosigned_by_definer`：アセットを持つ各操作が定義者アドレスによってコサインされなければならないかどうかを示します。発行者（銀行）が取引を承認する前に、様々なコンプライアンスチェック（裁判所の命令により資金が逮捕されないなど）を実行したい規制された資産に役立ちます。

`spender_attested`：資産の消費者が承認されたアテスターの1人によって証明されなければならないかどうかを示します。また、規制された資産にも役立ちます。 KYCのユーザーのみにアセットへのアクセスを制限することができます。 `true`の場合、定義には承認されたアテスターアドレスのリストも含める必要があります。
`` ``
var asset = {
....
spender_attested：true、
アテスター：["住所1"、 "住所2"]
};
`` ``
定義には、アセットを発行して転送する際の制限を指定する2つのオプションのプロパティー `issue_condition`と` transfer_condition`を含めることもできます。ブール値に評価され、アドレス定義と同じ言語でコーディングされます。
`` ``
var asset = {
....
issue_condition：["and"、[
["have one"、{what： "output"、asset： "this asset"}]
["has"、{what： "output"、asset： "base"、住所： "MO7ZZIU5VXHRZGGHVSZWLWL64IEND5K2"}]
[「1つの等しい」、{
equal_fields：["amount"]、
search_criteria：[{what： "output"、asset： "base"}、{what： "output"、asset： "this asset"}]
}]
]]、
transfer_condition：["と"、[
["have one"、{what： "output"、asset： "this asset"}]
[「1つの等しい」、{
equal_fields：["住所"、 "金額"]、
search_criteria：[{what： "output"、asset： "base"}、{what： "output"、asset： "this asset"}]
}]
]]
};
```
上記の条件では、発行者がMO7ZZIU5VXHRZGGHVSZWLWL64IEND5K2アドレスに同量のバイト数を送信する場合に、新たに定義された資産を発行することができ、同時に同じアドレスに同じ量のバイトが転送された場合に転送することができます。

＃アセットID

アセットが定義されると、それが定義されたユニットのハッシュがアセットの一意のIDになります。資産は、将来の支払いと定義（スマートコントラクト）でこのIDによって参照されます。利便性のために独立したレジストリが存在することがありますが、プロトコルにはアセットのユーザー割り当て可能な名前はありません。

＃新しい資産の発行

新しい資産は、定義が確定した後に発行することができます。発行するには、発行が許可されているアドレス（通常は `issued_by_definer_only：true`、この場合は定義者アドレス）から資産を費やすだけで、それが自動的に発行されます。

`wallet.sendMultiPayment（）`、 `headlessWallet.issueChangeAddressAndSendPayment（）`などの関数は、転送のみを行うことができ、新しいコインを発行できるアドレスを知らないので、使用できません。代わりに、より低いレベルの関数を使用する必要があります：
* `composeAndSaveDivisibleAssetPaymentJoint`を` byteballcore / divisible_asset.js`から削除しました。
`byteballcore / indivisible_asset.js`からの` composeAndSaveIndivisibleAssetPaymentJoint`
例については、https://github.com/byteball/headless-byteball/blob/master/play/create_divisible_asset_payment.jsとhttps://github.com/byteball/headless-byteball/blob/master/play/create_indivisible_asset_payment.jsを参照してください。 。

＃ 白書

詳細については、[ホワイトペーパー]（https://byteball.org/Byteball.pdf）の第24章を参照してください。