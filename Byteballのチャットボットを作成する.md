チャットボットはユーザーと通信し、さまざまなサービスを提供します。サービスは通常支払いと結びついています。

# 前提条件

チャットボットを実行するには、ヘッドレスノードが必要です。ヘッドレスノードはデフォルトで完全ノードです。機能のサブセットは軽いノードでも機能するかもしれませんが、フルノード専用に設計されていることに注意してください。

ボット用の新しいnode.jsパッケージを作成します。あなたは `byteballcore`からモジュールを必要とするでしょう（あなたのプロジェクトの依存関係にそれを加えてください）。支払いを送る場合には、` headless-byteball`も必要です。あなたの `package.json`はこれらの依存関係をリストするべきです：
```
"dependencies": {
	"headless-byteball": "git+https://github.com/byteball/headless-byteball.git",
	"byteballcore": "^0.2.33",
	.....
}
```
あなたのモジュールでその関数を使用していなくても使用していない場合でも、 `require()` wallet.jsを行ってください（ハブからのメッセージを処理するのにつかいます）：
```
require('byteballcore/wallet.js');
```
## 設定

あなたのconf（conf.jsまたはconf.json）にあなたのボット名とあなたのペアリングコードの一部となるペアリングの秘密コードを指定してください：
```
exports.deviceName = 'My test bot';
exports.permanent_pairing_secret = '0000';
```
ノードを起動すると、完全なペアリングコードが出力されます。
```
====== my pairing code: A2WMb6JEIrMhxVk+I0gIIW1vmM3ToKoLkNF8TqUV5UvX@byteball.org/bb#0000
```
あなたのウェブサイトにこのペアリングコードを `byteball:` スキームとのリンクとして公開すると、ユーザーはあなたのリンクをクリックしてボットとチャットを開くことができます（リンクはByteballアプリで開き、チャットを開始します）。
```
<a href="byteball:A2WMb6JEIrMhxVk+I0gIIW1vmM3ToKoLkNF8TqUV5UvX@byteball.org/bb#0000">Chat with my test bot</a>
```

## データベース

DAGを検査する必要がある場合（ほとんどの場合、必要です）、トランザクションの詳細を参照するには、 `db`モジュールが必要です
```
var db = require('byteballcore/db.js');
```
あなたのByteballデータベースのコピーでSQLクエリを実行します。カスタムテーブルを追加することもできます。当然、カスタムテーブル外のデータは変更したくないでしょう

# チャットメッセージを受信する

チャットメッセージを受信するには、イベントバスで「テキスト」イベントを購読します。
```
var eventBus = require('byteballcore/event_bus.js');
eventBus.on('text', function(from_address, text){
    // your code here
});
```
`from_address`はユーザーのデバイスアドレスです（支払いアドレスと混同しないでください）。` text`は彼のメッセージです。

# チャットメッセージを送信する
```
var device = require('byteballcore/device.js');
device.sendMessageToDevice(user_device_address, 'text', 'Text message from bot to user');
```

# ペアリング通知を受信する
ユーザーがボットとデバイスをペア設定すると（ボットのリンクをクリックするなど）、ペアリング通知が届き、ユーザーを歓迎することができます：
```
eventBus.on('paired', function(from_address){
	var device = require('byteballcore/device.js');
	device.sendMessageToDevice(from_address, 'text', getMyWelcomeText());
});
```

# コマンド
定義済みのコマンドにアクセスするには、以下のようにレスポンスをフォーマットします。
```
click this link: [Command name](command:command code)
```
ユーザは角括弧で囲まれた "コマンド名"のテキストを見ることができ、リンクとして強調表示され、ユーザがクリックすると、アプリケーションはあなたのボットに `コマンドコード`のテキストを送ります。

# 支払いのリクエスト
有効なByteballアドレスをユーザーの応答テキストの含めると、どこでも、そのアドレスはユーザーのチャットウィンドウで自動的に強調表示され、クリックするとユーザーは任意の量の任意のアセットをこのアドレスに支払うことができます。

特定の金額の特定のアセットをリクエストする場合は、この方法で支払請求を書式設定します。
```
Any text before [payment description, will be ignored](byteball:YOURBYTEBALLADDRESS?amount=123000&asset=base) any text after
```
金額はバイトなどの最小単位です。 `&asset=...`部分を省略すると、基本アセット（bytes）が仮定されます。別の資産で支払いを請求したい場合は、blackbytesの場合は、その識別子を`oj8yEksX9Ubq7lLc+p6F2uyHUuynugeVq4+ikT67X6E=`（これを忘れずにURLエンコードしてください）と指定してください。

トランザクションごとに、ユーザーごとに一意の支払い先住所を生成することをお勧めします。このコード例は、
```
var walletDefinedByKeys = require('byteballcore/wallet_defined_by_keys.js');
walletDefinedByKeys.issueNextAddress(wallet, 0, function(objAddress){
	var byteball_address = objAddress.address;
	// work with this address, then send it over to the user
	device.sendMessageToDevice(user_device_address, 'text', "Please pay to "+byteball_address);
});
```
# 支払いを待つ
ヘッドレスウォレットを含めると
```
var headlessWallet = require('headless-byteball');
```
あなたのアドレスのいずれかが支払いを受け取ったときに通知を受けることができます
```
eventBus.on('new_my_transactions', function(arrUnits){
	// react to receipt of payment(s)
});
```

`arrUnits`はあなたのアドレスのトランザクションを含むユニットの配列です（より正確には、ユニットハッシュ）。 `new_my_transactions`イベントは送信トランザクションに対してもトリガされますので、新しいトランザクションが、支払いを期待しているアドレスの1つへ入金するかどうかを確認する必要があります。

# 支払いの完了を待つ
あなたのトランザクションが安定したときに通知されるようにするには、 `my_transactions_became_stable`イベントを登録してください：
```
eventBus.on('my_transactions_became_stable', function(arrUnits){
	// react to payment(s) becoming stable
});
```
`arrUnits`はやはり安定したユニットの配列で、あなたのアドレスを含む少なくとも1つのトランザクションを含んでいます。

あるいは、新しいメインチェーンインデックス（MCI）が安定するたびに発行されるイベント `mci_became_stable`を登録することができます：
```
eventBus.on('mci_became_stable', function(mci){
	// check if there are any units you are interested in 
	// that had this MCI and react to their becoming stable
});
```

# 支払いを送る

お支払いを送信するには、ヘッドレスウォレットを含める必要があります
```
var headlessWallet = require('headless-byteball');
```
この関数を使用します。
```
headlessWallet.issueChangeAddressAndSendPayment(asset, amount, user_byteball_address, user_device_address, function(err, unit){
	if (err){
		// something went wrong, maybe put this payment on a retry queue
		return;
	}
	// handle successful payment
});
```
`asset`はあなたが支払っているアセット（bytesの場合は` null`）、 `amount`は最小単位の支払い額です。支払いが成功した場合は、コールバックにそのユニットを取得し、それを保存したり、このユニットにさらなるイベントを見ることができます。

# スマートコントラクトを提供する

ユーザーと新しいスマートコントラクトを作成する場合、通常は次のようになります。
* 支払いアドレスを送信するようにユーザーに依頼します（これはスマートコントラクトに含まれます）
* スマートコントラクトの当事者としてユーザーのアドレスとあなたのアドレスを使用して新しい契約を定義します
* スマートコントラクトにあなたの分担金を支払う
* 同時に、特別なフォーマットの支払い要求（上記の支払い要求とは異なる）をユーザーに送信して、その分担金を要求します。あなたはユーザーの支払いを待つ
* ユーザがウォレット内のスマートコントラクト定義を見て、支払いに同意する
* あなたは支払い通知を受け取り、それが確認されるのを待ちます
* 支払いが確認された後、スマートコントラクトは完全に資金提供されます

ほとんどのステップは既によく知られていますが、以下ではスマートコントラクトの作成と提供について説明します。これらの2つのステップは、ユーザーが新しいスマートコントラクトを設計するときにGUIウォレットで行われる処理に似ています。詳細については、https://github.com/byteball/byteball/blob/master/src/js/controllers/correspondentDevice.js#L289を参照してください。

## スマートコントラクト定義を登録する
コントラクトを定義するjavascriptオブジェクトを作成します。
```
var arrDefinition = ['or', [
	['and', [
		['address', USERADDRESS],
		conditions when user can unlock the contract
	]],
	['and', [
		['address', MYADDRESS],
		conditions when I can unlock the contract
	]]
]];
```
上記の定義であなたのアドレスとユーザーアドレスの位置を記述する別のオブジェクトを作成します：
```
var device = require('byteballcore/device.js');
var assocSignersByPath = {
	'r.0.0': {
		address: user_address,
		member_signing_path: 'r', // unused, should be always 'r'
		device_address: user_device_address
	},
	'r.1.0': {
		address: my_address,
		member_signing_path: 'r', // unused, should be always 'r'
		device_address: device.getMyDeviceAddress()
	}
};
```
このオブジェクトのキーは、 `r`（" root "から）、続いて定義の`or`と`and`の条件で配列へのインデックスが続きます。条件はネストすることができるので、多くのインデックスが存在する可能性があります。それらはドットで区切られています。

次に、スマートコントラクトアドレスを作成します。
```
var walletDefinedByAddresses = require('byteballcore/wallet_defined_by_addresses.js');
walletDefinedByAddresses.createNewSharedAddress(arrDefinition, assocSignersByPath, {
	ifError: function(err){
		// handle error
	},
	ifOk: function(shared_address){
		// new shared address created
	}
});
```
アドレスが正常に作成された場合、アドレスはすでに自動的にユーザーに送信されているため、ユーザーのウォレットはそれを認識します。

## スマートコントラクト支払いの依頼を送る

ユーザーがスマートコントラクトに自分の分担金を支払うように要求するには、支払要求とスマートコントラクトの定義の両方を含むbelo javascriptオブジェクト `objPaymentRequest`を作成し、オブジェクトをbase64でエンコードしてユーザーに送ります：
```
var arrPayments = [{address: shared_address, amount: peer_amount, asset: peerAsset}];
var assocDefinitions = {};
assocDefinitions[shared_address] = {
	definition: arrDefinition,
	signers: assocSignersByPath
};
var objPaymentRequest = {payments: arrPayments, definitions: assocDefinitions};
var paymentJson = JSON.stringify(objPaymentRequest);
var paymentJsonBase64 = Buffer(paymentJson).toString('base64');
var paymentRequestCode = 'payment:'+paymentJsonBase64;
var paymentRequestText = '[your share of payment to the contract]('+paymentRequestCode+')';
device.sendMessageToDevice(correspondent.device_address, 'text', paymentRequestText);
```
ユーザーのウォレットはこのメッセージを解析し、ユーザー定義可能な形式でスマートコントラクトの定義を表示し、ユーザーに要求された金額の支払いを提供します。支払いがDAGに表示されると、支払い待ちのコードが呼び出されます。

# コードサンプル

上記の関数を実装するコードのサンプルを作業する場合は、既存のチャットボットのソースコードを参照してください。
* [蛇口](https://github.com/byteball/byteball-faucet)：お支払いの送付
* [BTC交換](https://github.com/byteball/btc-exchange)：支払いの送受信
* [商人](https://github.com/byteball/byteball-merchant)：秘密鍵の保管なしで支払いを受け取る
* [内部資産の交換](https://github.com/byteball/byteball-exchange)：オファー契約
* [GUIウォレット](https://github.com/byteball/byteball)：ロボットではありませんが、契約を提供するためのコードがあります