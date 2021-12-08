To Integrate and use our endpoint, user need to grab the credentials and authentication themselves and working account should have sufficient balance on SMS.to to be able to send SMS or do Number Lookup. If you don't have already, [please get one here.](https://sms.to)

After creation of account, user can generate credentials from [here](https://smsto.local.intergo.co/app#/api/client)

## Authenticate credentials
### Using API Key Credential

```php
<?php

require ('./vendor/autoload.php');

use \Intergo\SmsTo\Credentials;
use Intergo\SmsTo\Module\Auth\Credential;

$apiKey = 'mxWCJy6l4zIoPXb2lvlVCA7XXXXXXXXXXXXXXXX';
$auth = new Credential(new Credentials\ApiKeyCredential($apiKey));
$credentials = $auth->verify();
```

### Using OAuth Credential
```php
<?php

require ('./vendor/autoload.php');

use \Intergo\SmsTo\Credentials;
use Intergo\SmsTo\Module\Auth\Credential;

$clientID = '9fKgec0XXXXXXXX';
$secret =  'xmdqzFT6Cl6NxXXXXXXXXXXXXXXXXXX';
$auth = new Credential(new Credentials\OauthCredential($clientID, $secret));
$credentials = $auth->verify();
```
