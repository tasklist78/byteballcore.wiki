Byteballでユーザー定義のアセットを開始するには、2つの手順を完了する必要があります
* あなたのアセットを定義します。アセット定義は、Byteball DAGに送信する特殊なタイプのメッセージです（支払いとは異なります）
* 最初の使用トランザクションを送信してアセットを発行します。

# 新しいアセットの定義

アセット定義取引のサンプルはhttps://github.com/byteball/headless-byteball/blob/master/play/create_asset.js でご覧ください。

新しいアセットを定義するには、ヘッドレスウォレットが必要です。あなたの依存関係：
```
"dependencies": {
	"headless-byteball": "git+https://github.com/byteball/headless-byteball.git",
	"byteballcore": "^0.2.33",
	.....
}
```
あなたのモジュールで：
```
var headlessWallet = require('headless-byteball');
```
次に、この関数を呼び出して新しいアセット定義を作成します。
```
var composer = require('byteballcore/composer.js');
composer.composeAssetDefinitionJoint(my_address, asset, headlessWallet.signer, callbacks);
```
ここで、my_addressは、アセット定義メッセージを投稿するために使用するアドレスです。アドレスは、少なくとも取引手数料（約1000バイト）を支払うために資金提供されなければなりません。

`asset`はあなたのアセットのプロパティを記述するjavascriptオブジェクトです。次に例を示します。
```
var asset = {
	cap: 1000000,
	is_private: false,
	is_transferrable: true,
	auto_destroy: false,
	fixed_denominations: false,
	issued_by_definer_only: true,
	cosigned_by_definer: false,
	spender_attested: false
}
```
`cap`は、発行可能なコインの総数（マネーサプライ）です。省略された場合、数値は無制限です。

`is_private`：アセットがプライベート（blackbytesのように）か、公開されているか（bytesのように）を示します。

`is_transferrable`：アセットが任意のグループ間で自由に転送できるかどうか、またはすべての転送の送信者または受信者のどちらかに定義者アドレスが含まれるべきかどうかを示します。後者は有用であり得ます。例として、再販することができないロイヤリティポイントなどがあります。

`auto_destroy`：アセットが定義者アドレスに送られるときに破壊されるかどうかを示します。

`fixed_denominations`：アセットがblackbytesに類似した限定金種のコイン（銀行券）として存在するかどうかを示します。それが `true`の場合、定義には、すべての金種の配列とその金種のコインの数であるプロパティ` denominations`も含まれていなければなりません：
```
var asset = {
	....
	fixed_denominations: true,
	denominations: [
		{denomination: 1, count_coins: 1e10},
		{denomination: 2, count_coins: 2e10},
		{denomination: 5, count_coins: 1e10},
		{denomination: 10, count_coins: 1e10},
		{denomination: 20, count_coins: 2e10},
		{denomination: 50, count_coins: 1e10},
		{denomination: 100, count_coins: 1e10},
		{denomination: 200, count_coins: 2e10},
		{denomination: 500, count_coins: 1e10},
		{denomination: 1000, count_coins: 1e10},
		{denomination: 2000, count_coins: 2e10},
		{denomination: 5000, count_coins: 1e10},
		{denomination: 10000, count_coins: 1e10},
		{denomination: 20000, count_coins: 2e10},
		{denomination: 50000, count_coins: 1e10},
		{denomination: 100000, count_coins: 1e10}
	]
};
```

`issued_by_definer_only`：アセットが定義者アドレスによってのみ発行可能かどうかを示します。 `false`の場合、誰でもアセットを発行できます。この場合、` cap`は無制限でなければなりません。

`cosigned_by_definer`：アセットの各操作が定義者アドレスによって連帯保証されなければならないかどうかを示します。発行者（銀行）が取引を承認する前に、様々なコンプライアンスチェック（裁判所の命令により基金団体が逮捕されていないことなど）を実行したい規制されたアセットにとって便利です。

`spender_attested`：アセットの消費者が承認された証明者の1人によって証明されなければならないかどうかを示します。また、規制されたアセットにも役立ちます。 例えばKYCのユーザーのみにアセットへのアクセスを制限することができます。 `true`の場合、定義には承認された証明者アドレスのリストも含める必要があります。
```
var asset = {
	....
	spender_attested: true,
	attestors: ["ADDRESS1", "ADDRESS2"]
};
```
定義には、アセットを発行して転送する際の制限を指定する2つのオプションのプロパティー `issue_condition`と` transfer_condition`を含めることもできます。真偽値として評価され、アドレス定義と同じ言語で記述されます。
```
var asset = {
	....
	issue_condition: ["and", [
		["has one", {what: "output", asset: "this asset"}],
		["has", {what: "output", asset: "base", address: "MO7ZZIU5VXHRZGGHVSZWLWL64IEND5K2"}],
		["has one equal", {
			equal_fields: ["amount"], 
			search_criteria: [{what: "output", asset: "base"}, {what: "output", asset: "this asset"}]
		}]
	]],
	transfer_condition: ["and", [
		["has one", {what: "output", asset: "this asset"}],
		["has one equal", {
			equal_fields: ["address", "amount"], 
			search_criteria: [{what: "output", asset: "base"}, {what: "output", asset: "this asset"}]
		}]
	]]
};
```
上記の条件では、発行者がMO7ZZIU5VXHRZGGHVSZWLWL64IEND5K2アドレスに同量のバイト数を送信する場合に、新たに定義されたアセットを発行することができ、同時に、同じアドレスに同じ量のバイトが転送された場合に新しく定義されたアセットを転送することができます。

# アセットID

アセットが定義されると、それが定義されたユニットのハッシュがアセットの一意のIDになります。アセットは、将来の支払いと定義（スマートコントラクト）でこのIDによって参照されます。利便性のために独立したレジストリが存在することがありますが、プロトコルにはアセットのユーザー割り当て可能な名前はありません。

# 新しいアセットの発行

新しいアセットは、定義が確定した後に発行することができます。発行するには、発行が許可されているアドレス（通常は `issued_by_definer_only：true`、この場合は定義者アドレス）からアセットを使用するだけで、それが自動的に発行されます。

`wallet.sendMultiPayment()`、 `headlessWallet.issueChangeAddressAndSendPayment()`などの関数は、転送のみを行うことができ、新しいコインを発行できるアドレスを知らないので、使用できません。代わりに、より低いレベルの関数を使用する必要があります：
* `composeAndSaveDivisibleAssetPaymentJoint`を` byteballcore / divisible_asset.js`から削除しました。
`byteballcore / indivisible_asset.js`からの` composeAndSaveIndivisibleAssetPaymentJoint`
例については、https://github.com/byteball/headless-byteball/blob/master/play/create_divisible_asset_payment.js  と 
 https://github.com/byteball/headless-byteball/blob/master/play/create_indivisible_asset_payment.js  を参照してください。 。

# ホワイトペーパー

詳細については、[ホワイトペーパー]（ https://byteball.org/Byteball.pdf ）の第24章を参照してください。