If your Gateway makes use of the `createToken` method (something that's required for use in Subscriptions), you'll have to use the `CartThrob_token` object. 

### Basic Usage
You'll get a token from your remote gateway, pass it in as a parameter to `Cartthrob_token` and that's it. 

```php
$token = 'my-custom-token'; //this would normally be the Token from the Gateway
$customerId = 'cust_foo'; //this too
return new Cartthrob_token(['token' => $token, 'customerId' => $customerId]);
```
