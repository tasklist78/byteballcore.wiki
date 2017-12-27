Textcoinは、チャットアプリ（Telegram、Whatsapp、WeChatなど）などのメールやその他のテキストベースのメディアを通じて送信される支払いです。 https://medium.com/byteball/sending-cryptocurrency-to-email-5c9bce22b8a9 を参照してください。テキストコインは、紙、スクラッチカード、またはPIN用の封筒に印刷し、ペーパーウォレットのように渡すこともできます。

サーバー側（ヘッドレス）のウォレットからテキストコインを送信するのは簡単です。Byteballのアドレスに送信するのと同じ機能を使用しますが、受信者のByteballアドレスではなく、

* `textcoin：userEmailAddress`：電子メールへの送信、または
* `textcoin：someUniqueIdentifierOtherThanEmail`：他のテキストベースのメディア経由で送信します

例: `textcoin:pandanation@wwfus.org` または `textcoin:ASDFGHJKL`.

サンプルコード：
```
var headlessWallet = require（ 'headless-byteball'）;

let opts = {
	asset: null, 
	amount: 1000, // bytes
	to_address: "textcoin:pandanation@wwfus.org",
	email_subject: "Payment in textcoin"
};

headlessWallet.issueChangeAddressAndSendMultiPayment(opts, (err, unit, assocMnemonics) => {
	....
});

```
`opts`オブジェクトにはオプションのフィールド` email_subject`があります。このフィールドはユーザに送信される電子メールの件名です。電子メールを送信するには、[設定ファイル]（https://github.com/byteball/byteballcore#configuring）に次のフィールドを設定する必要があります。
* `from_email`：あなたの電子メールが送信されるアドレス。あなたのドメインに属していなければなりません。さもなければ、電子メールは配信されないか、スパムとして分類されます
* `smtpTransport`：電子メール配信に使用されるSMTPトランスポートのタイプ：
    * `local` :(これはデフォルトです）` / usr / sbin / sendmail`を使用します
    * `direct`：受信者のMXサーバーに直接接続します。これにより、テキストコインを見ることができる仲介者の数が最小限に抑えられますが、再試行がないため信頼できません
    * `relay`：リレーサーバー経由で送信します。この場合、 `smtpRelay`にホスト名を設定する必要があります。認証が必要な場合は、 `smtpUser`と` smtpPassword`も設定する必要があります。

`issueChangeAddressAndSendMultiPayment`コールバックとそれに類似するすべての関数は、オプションの第3引数` assocMnemonics`を持っています。これは、入力パラメータから `address`によってインデックスされたすべての生成テキストコイン（BIP39ニーモニック）の連想配列です。
```
{
	"textcoin:pandanation@wwfus.org": "barely-album-remove-version-endorse-vocal-weasel-kitten-when-fit-elbow-crop"
}
```
配列のすべてのキーは、 `textcoin：`接頭辞を持っています（入力パラメータのように）。

電子メール以外のメディアを送信している場合は、 `assocMnemonics`を使用して各出力アドレスに対して生成されたニーモニックを見つけ出します（上記の例では、` textcoin：ASDFGHJKL`というキーで検索します）。

たとえば、特定のアクションに対してユーザーに報酬を与えるTelegramボットを作成している場合は、ニーモニックの先頭に `https：//byteball.org/openapp.html#textcoin？`を付けてクリック可能なリンクを作成します。
```
https://byteball.org/openapp.html#textcoin?barely-album-remove-version-endorse-vocal-weasel-kitten-when-fit-elbow-crop
```
そして、チャットで送信します。

もし、ATMからペーパーウォレットを印刷する場合は、上記のニーモニックを印刷します（また、任意でQRコードでエンコードし、印刷します）