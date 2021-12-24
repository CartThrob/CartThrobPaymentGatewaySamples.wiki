If you need more complex logic, here's the complete Payment Gateway API:

### Properties
`title`Used in outputting what your Gateway is called; note that this is filtered through the Language file.

`overview` A description displayed on the Gateway management page within CartThrob; note that this is filtered through the Language file.

`settings` A multidimensional array to generate the Settings form within the CartThrob Control Panel.

`fields` A simple array of the fields to output on the Checkout form when using the `{gateway_fields)` tag

`nameless_fields` An array of the fields to output on the Checkout form when using the `{gateway_fields)` tag that will not have a name parameter (useful for security from certain gateways like Stripe and Authorize.net)

`required_fields` A simple array of the required fields needed by the Gateway

`hidden` An array of any form fields to include in the generated form that are of the 'hidden' type

`embedded_fields` Arbitrary HTML input to include with the generated form

### Methods 

`charge($creditCardNumber)` Handles processing the credit card number for payment

`createToken($creditCardNumber)`For Payment Gateways that generate reusable Tokens, you'll wrap that up in this method.

`refund($transactionId, $amount, $creditCardNumber)` Processes the refund with the Gateway

`chargeToken($token, $customerId, $offsite)` Takes the provided Vault token and charges the amount stored in the `total()` method.

`refundForm(): array` Returns a <a href="https://docs.expressionengine.com/latest/development/shared-form-view.html">`shared/_form`</a> array to append to the refund form. 

### Complete Object Prototype

Here's a simple example of everything's laid out. 

```php 
<?php
class Cartthrob_sample_gateway extends Cartthrob_payment_gateway
{
    public $title = 'ct.payments.sample_gateway.title';

    public $overview = 'ct.payments.sample_gateway.overview';

    public $settings = [];

    public $fields = [];

    public $nameless_fields = [];

    public $required_fields = [];

    public $embedded_fields = '';

    public $hidden = '';

    public function charge($creditCardNumber): \CartThrob\Transactions\TransactionState
    {

    }

    public function refund($transactionId, $amount, $creditCardNumber): \CartThrob\Transactions\TransactionState
    {

    }

    public function createToken($creditCardNumber): \CartThrob\Transactions\TransactionState|\Cartthrob_token
    {

    }

    public function chargeToken($token, $customerId, $offsite): \CartThrob\Transactions\TransactionState
    {

    }

    public function refundForm(): array
    {

    }
}
```
### The Settings Property 

If your Gateway requires custom settings and configuration, you use the `$settings` property to define the form. 

Note that the format needs to match up with ExpressionEngine's form builder. 

```php
$settings = [
     [
         'name' => 'ct.payments.sample_gateway.api.public_key',
         'short_name' => 'public_key',
         'note' => 'ct.payments.sample_gateway.api.public_key.note',
         'type' => 'text',
         'default' => '',
     ],
     [
         'name' => 'ct.payments.sample_gateway.api.private_key',
         'short_name' => 'private_key',
         'type' => 'text',
         'default' => '',
     ],
     [
         'name' => 'ct.payments.sample_gateway.api.sandbox.public_key',
         'short_name' => 'sandbox_public_key',
         'note' => 'ct.payments.sample_gateway.api.sandbox.public_key.note',
         'type' => 'text',
         'default' => '',
     ],
     [
         'name' => 'ct.payments.sample_gateway.api.sandbox.private_key',
         'short_name' => 'sandbox_private_key',
         'type' => 'text',
         'default' => '',
     ],
     [
         'name' => 'ct.payments.sample_gateway.api.mode',
         'short_name' => 'mode',
         'type' => 'select',
         'options' => [
             'test' => 'sandbox',
             'live' => 'live',
         ],
     ],
 ];
```

The above will add a custom form onto the CartThrob Payments Settings page. 

### The Fields Properties

This is just an array of field names to generate for your Checkout form when using the `{gateway_fields}` tag. 

```php 
$fields = [
     'first_name',
     'last_name',
     'address',
     'address2',
     'city',
     'state',
     'zip',
     'company',
     'country_code',
     'shipping_first_name',
     'shipping_last_name',
     'shipping_phone',
     'shipping_address',
     'shipping_address2',
     'shipping_city',
     'shipping_state',
     'shipping_zip',
     'shipping_country_code',
     'phone',
     'email_address',
     'card_type',
     'credit_card_number',
     'CVV2',
     'expiration_year',
     'expiration_month',
 ];
```

#### The nameless_fields Property
For security, you can set specific fields to not be named, thus preventing them from being sent to the server. 

```php
$nameless_fields = [
    'credit_card_number',
    'CVV2',
    'expiration_year',
    'expiration_month',
];
```