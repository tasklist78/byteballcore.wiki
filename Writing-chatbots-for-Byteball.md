チャットボットはユーザーと通信し、さまざまなサービスを提供します。サービスは通常支払いと結びついています。

＃前提条件

チャットボットを実行するには、ヘッドレスノードが必要です。ヘッドレスノードはデフォルトで完全ノードです。機能のサブセットは軽いノードでも機能するかもしれませんが、フルノード専用に設計されていることに注意してください。

ボット用の新しいnode.jsパッケージを作成します。あなたは `byteballcore`からモジュールを必要とするでしょう（あなたのプロジェクトの依存関係にそれを加えてください）。支払いを送る場合には、` headless-byteball`も必要です。あなたの `package.json`はこれらの依存関係をリストするべきです：
`` ``
"依存関係"：{
"headless-byteball"： "git + https：//github.com/byteball/headless-byteball.git"、
"byteballcore"： "0.2.33"、
.....
}
`` ``
あなたのモジュールを使用していない場合でも、 `require（）` wallet.js（ハブからのメッセージを処理します）：
`` ``
require（ 'byteballcore / wallet.js'）;
`` ``
##設定

あなたのconf（conf.jsまたはconf.json）にあなたのボット名とあなたのペアリングコードの一部となるペアリングの秘密を指定してください：
`` ``
exports.deviceName = '私のテストのボット';
exports.permanent_pairing_secret = '0000';
`` ``
ノードを起動すると、完全なペアリングコードが出力されます。
`` ``
======私のペアリングコード：A2WMb6JEIrMhxVk+I0gIIW1vmM3ToKoLkNF8TqUV5UvX@byteball.org/bb#0000
`` ``
あなたのウェブサイトにこのペアリングコードを `byteball：`スキームとのリンクとして公開すると、ユーザーはあなたのリンクをクリックしてボットとチャットを開くことができます（リンクはByteballアプリで開き、チャットを開始します）。
`` ``
<a href="byteball:A2WMb6JEIrMhxVk+I0gIIW1vmM3ToKoLkNF8TqUV5UvX@byteball.org/bb#0000">テストボットとチャット</a>
`` ``

##データベース

DAGを検査する必要がある場合（ほとんどの場合、必要です）、トランザクションの詳細を参照するには、 `db`モジュールが必要です
`` ``
var db = require（ 'byteballcore / db.js'）;
`` ``
あなたのByteballデータベースのコピーでSQLクエリを実行します。カスタムテーブルを追加することもできます。明らかに、カスタムテーブルの外部のデータは変更したくないということです。

＃チャットメッセージを受信する

チャットメッセージを受信するには、イベントバスで「テキスト」イベントを購読します。
`` ``
var eventBus = require（ 'byteballcore / event_bus.js'）;
eventBus.on（ 'text'、function（from_address、text）{
    //ここにあなたのコード
}）;
`` ``
`from_address`はユーザーのデバイスアドレスです（支払いアドレスと混同しないでください）。` text`は彼のメッセージです。

＃チャットメッセージを送信する
`` ``
varデバイス= require（ 'byteballcore / device.js'）;
device.sendMessageToDevice（user_device_address、 'text'、 'ボットからユーザーへのテキストメッセージ'）;
`` ``

＃ペアリング通知を受信する
ユーザーがボットとデバイスをペア設定すると（ボットのリンクをクリックするなど）、ペアリング通知が届き、ユーザーを歓迎することができます：
`` ``
eventBus.on（ 'paired'、function（from_address）{
varデバイス= require（ 'byteballcore / device.js'）;
device.sendMessageToDevice（from_address、 'text'、getMyWelcomeText（））;
}）;
`` ``

＃コマンド
定義済みのコマンドにアクセスするには、以下のようにレスポンスをフォーマットします。
`` ``
このリンクをクリックしてください：[コマンド名]（コマンド：コマンドコード）
`` ``
ユーザは角括弧で囲まれた "コマンド名"のテキストを見ることができ、リンクとして強調表示され、ユーザがクリックすると、アプリケーションはあなたのボットに `コマンドコード`のテキストを送ります。

＃支払いのリクエスト
有効なByteballアドレスをユーザーの応答テキストのどこにでも含めると、そのアドレスはユーザーのチャットウィンドウで自動的に強調表示され、クリックするとユーザーは任意の量の任意の資産をこのアドレスに支払うことができます。

特定の金額の特定の資産をリクエストする場合は、この方法で支払請求を書式設定します。
`` ``
[支払いの説明の前にあるテキストは無視されます]（バイトボール：YOURBYTEBALLADDRESS？amount = 123000＆asset = base）
`` ``
金額はバイトなどの最小単位です。 `＆asset = ...`部分を省略すると、基本アセット（バイト）が仮定されます。別の資産で支払いを請求したい場合は、黒いバイトの場合は、その識別子を「oj8yEksX9Ubq7lLc + p6F2uyHUuynugeVq4 + ikT67X6E =」（それを忘れずにURLエンコードしてください）と指定してください。

トランザクションごとに、ユーザーごとに一意の支払い先住所を生成することをお勧めします。このコード例は、
`` ``
var walletDefinedByKeys = require（ 'byteballcore / wallet_defined_by_keys.js'）;
walletDefinedByKeys.issueNextAddress（ウォレット、0、関数（objAddress）{
var byteball_address = objAddress.address;
//このアドレスで作業し、それをユーザに送信する
device.sendMessageToDevice（user_device_address、 'text'、 "+ byteball_addressに支払う"）;
}）;
`` ``
＃支払いを待っています
ヘッドレスウォレットを含めると
`` ``
var headlessWallet = require（ 'headless-byteball'）;
`` ``
あなたの住所のいずれかが支払いを受け取ったときに通知を受けることができます
`` ``
eventBus.on（ 'new_my_transactions'、function（arrUnits）{
//支払いの領収書に反応する
}）;
`` ``

`arrUnits`はあなたのアドレスを含むトランザクションを含むユニットの配列です（より正確には、ユニットハッシュ）。 `new_my_transactions`イベントが発信トランザクションに対してもトリガされますので、新しいトランザクションが支払いを期待しているアドレスの1つをクレジットするかどうかを確認する必要があります。

＃支払いの完了を待っています
あなたのトランザクションが安定したときに通知されるようにするには、 `my_transactions_became_stable`イベントを購読してください：
`` ``
eventBus.on（ 'my_transactions_became_stable'、function（arrUnits）{
//決済に反応して安定する
}）;
`` ``
`arrUnits`はやはり安定したユニットの配列で、あなたのアドレスを含む少なくとも1つのトランザクションを含んでいます。

あるいは、新しいメインチェーンインデックス（MCI）が安定するたびに発行されるイベント `mci_became_stable`を購読することができます：
`` ``
eventBus.on（ 'mci_became_stable'、function（mci）{
//興味のあるユニットがあるかどうかをチェックする
//このMCIを持っていて、安定して反応する
}）;
`` ``

＃支払いを送る

お支払いを送信するには、ヘッドレスウォレットを含める必要があります
`` ``
var headlessWallet = require（ 'headless-byteball'）;
`` ``
この関数を使用します。
`` ``
headlessWallet.issueChangeAddressAndSendPayment（asset、amount、user_byteball_address、user_device_address、function（err、unit）{
if（err）{
//何かが間違っていた、おそらくこの支払いを再試行キューに入れる
戻る;
}
//成功した支払いを処理する
}）;
`` ``
`asset`はあなたが支払っている資産（バイトの場合は` null`）、 `amount`は最小単位の支払い額です。支払いが成功した場合は、コールバックにそのユニットを取得し、それを保存したり、このユニットにさらなるイベントを見ることができます。

＃スマート契約を提供する

ユーザーと新しいスマートコントラクトを作成する場合、通常は次のようになります。
*あなたは彼の支払いアドレスを送信するようにユーザーに依頼します（これは契約に含まれます）
*あなたは契約の当事者としてユーザーの住所とあなたの住所を使用して新しい契約を定義します
*あなたは契約にあなたのシェアを支払う
*同時に、特別なフォーマットの支払い要求（上記の支払い要求とは異なる）をユーザーに送信して、そのシェアを要求します。あなたはユーザーの支払いを待つ
*ユーザがウォレット内の契約定義を見て、支払いに同意する
*あなたは支払い通知を受け取り、それが確認されるのを待ちます
*支払いが確認された後、契約は完全に資金提供されます

ほとんどのステップは既によく知られていますが、以下では契約の作成と提供について説明します。これらの2つのステップは、ユーザーが新しい契約を設計するときにGUIウォレットで行われる処理に似ています。詳細については、https://github.com/byteball/byteball/blob/master/src/js/controllers/correspondentDevice.js#L289を参照してください。

##契約定義を登録する
コントラクトを定義するjavascriptオブジェクトを作成します。
`` ``
var arrDefinition = ['or'、[
['と'、[
['address'、USERADDRESS]、
ユーザーが契約を解除できる条件
]]、
['と'、[
['address'、MYADDRESS]、
契約解除の条件
]]
]];
`` ``
上記の定義であなたのアドレスとユーザーアドレスの位置を記述する別のオブジェクトを作成します：
`` ``
varデバイス= require（ 'byteballcore / device.js'）;
var assocSignersByPath = {
'r.0.0'：{
アドレス：user_address、
member_signing_path： 'r'、//未使用、常に 'r'
device_address：user_device_address
}、
'r.1.0'：{
アドレス：my_address、
member_signing_path： 'r'、//未使用、常に 'r'
device_address：device.getMyDeviceAddress（）
}
};
`` ``
このオブジェクトのキーは、 `r`（" root "から）、続いて定義の`または `と`と `の条件で配列へのインデックスが続きます。条件はネストすることができるので、多くのインデックスが存在する可能性があります。ドットで区切られています。

次に、スマート契約アドレスを作成します。
`` ``
var walletDefinedByAddresses = require（ 'byteballcore / wallet_defined_by_addresses.js'）;
walletDefinedByAddresses.createNewSharedAddress（arrDefinition、assocSignersByPath、{
ifError：function（err）{
//エラーを処理する
}、
ifOk：function（shared_address）{
//作成された新しい共有アドレス
}
}）;
`` ``
アドレスが正常に作成された場合、アドレスはすでに自動的にユーザーに送信されているため、ユーザーのウォレットはそれを認識します。

##契約支払いの依頼を送る

ユーザーが契約に自分のシェアを支払うように要求するには、支払要求と契約の定義の両方を含むbelo javascriptオブジェクト `objPaymentRequest`を作成し、オブジェクトをbase64でエンコードしてユーザーに送ります：
```
var arrPayments = [{address：shared_address、amount：peer_amount、asset：peerAsset}];
var assocDefinitions = {};
assocDefinitions [shared_address] = {
定義：arrDefinition、
署名者：assocSignersByPath
};
var objPaymentRequest = {支払い：arrPayments、定義：assocDefinitions};
var paymentJson = JSON.stringify（objPaymentRequest）;
var paymentJsonBase64 =バッファ（paymentJson）.toString（ 'base64'）;
var paymentRequestCode = '支払い：' + paymentJsonBase64;
var paymentRequestText = '[契約へのあなたの支払い分]（' + paymentRequestCode + '）';
device.sendMessageToDevice（correspondent.device_address、 'text'、paymentRequestText）;
`` ``
ユーザーのウォレットはこのメッセージを解析し、ユーザー定義可能な形式で契約の定義を表示し、ユーザーに要求された金額の支払いを提供します。支払いがDAGに表示されると、支払い待ちのコードが呼び出されます。

＃コードサンプル

上記の関数を実装するコードのサンプルを作業する場合は、既存のチャットボットのソースコードを参照してください。
* [蛇口]（https://github.com/byteball/byteball-faucet）：お支払いの送付
* [BTC交換]（https://github.com/byteball/btc-exchange）：支払いの送受信
* [商人]（https://github.com/byteball/byteball-merchant）：秘密鍵の保管なしで支払いを受け取る
* [内部資産の交換]（https://github.com/byteball/byteball-exchange）：オファー契約
* [GUIウォレット]（https://github.com/byteball/byteball）：ロボットではありませんが、契約を提供するためのコードがあります