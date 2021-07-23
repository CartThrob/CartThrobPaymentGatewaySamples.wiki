It's a really good idea to setup your Payment Gateway to work with both Production and Live credentials especially if you plan to distribute or reuse your Gateway across multiple projects. You can do this with a couple changes to your Gateway quite easily:

### Gateway Properties
One convention CartThrob adheres to is to set the working data to Gateway object properties within the object contructer; below is how Stripe does it. 

```php
public function __construct()
{
    $this->publishableKey = ($this->plugin_settings('mode') === 'live') ? $this->plugin_settings('api_key_live_publishable') : $this->plugin_settings('api_key_test_publishable');
    $this->secretKey = ($this->plugin_settings('mode') === 'live') ? $this->plugin_settings('api_key_live_secret') : $this->plugin_settings('api_key_test_secret');

    $this->omnipayGateway = Omnipay::create('Stripe\\PaymentIntents');
    $this->omnipayGateway->initialize(['apiKey' => $this->secretKey]);
}
```