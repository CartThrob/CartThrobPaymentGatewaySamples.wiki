If your Gateway makes use of the `createToken` method (something that's required for use in Subscriptions), you'll have to use the `CartThrob_token` object. 

### Basic Usage

```php
$token = uniqid('sample_token_', true); //this would normally be the Token from the Gateway
return new Cartthrob_token(['token' => $token]);
```