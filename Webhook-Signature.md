SMSto offers the ability to sign any webhook events it sends to your endpoints by including a signature in each event through the X-SMSto-Signature header.

This allows you to verify that the events were sent by SMSto, not by a third party. You can verify signatures either using our official class \Intergo\SmsTo\Module\Webhook\Signature, or manually using your own solution.

Webhook secret is retrieved from your account. Keep in mind that for every new endpoint provided a new webhook secret is generated.

Below we will show how to verify a Signature (the code is written in PHP)

```
$secret = "8dcb7573-c662-488d-abfd-87aeace751b7";

$payload = [
"trackingId" => "185c9d63-dae2-4614-b0f4-48453e870dcf",
"messageId" => "e7745289-7236-497f-acf2-f9cfd6a86f16",
"phone" => "+35799123456",
"message" => "this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text this is a long text ",
"status" => "SENT",
"parts" => 1,
"price" => 0.01,
];


//make sure to json encode the post params received from the callback
$encoded_payload = json_encode($payload);

$timestamp = 1651054297;
$signedPayload = "{$encoded_payload}.{$timestamp}";

echo "Secret = $secret".PHP_EOL;
echo "Payload = $payload".PHP_EOL;
echo "Signed Payload = $signedPayload".PHP_EOL;

echo "Generating Signature..".PHP_EOL;
echo "----------------------".PHP_EOL;
$signature = \Intergo\SmsTo\Module\Webhook\Signature::generateSignature($signedPayload,$secret);

echo "Signature = $signature".PHP_EOL;
echo "----------------------".PHP_EOL;

$header = "t=$timestamp,s=$signature";

echo "Header = $header".PHP_EOL;
echo "----------------------".PHP_EOL;

$isSignatureValid = \Intergo\SmsTo\Module\Webhook\Signature::verifySignature($encoded_payload,$header,$secret);

if($isSignatureValid){
    echo "Signature is valid".PHP_EOL;
}else{
    echo "Signature is not valid".PHP_EOL;
}
```