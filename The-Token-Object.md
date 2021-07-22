If your Gateway makes use of the `createToken` method (something that's required for use in Subscriptions), you'll have to use the `CartThrob_token` object. 

### Basic Usage
You'll get a token from your remote gateway, pass it in as a parameter to `Cartthrob_token` and that's it. 

```php
$token = 'my-custom-token'; //this would normally be the Token from the Gateway
$customerId = 'cust_foo'; //this too
return new Cartthrob_token(['token' => $token, 'customerId' => $customerId]);
```

#### Example
Here's an example using the Stripe Gateway driver. 

```php
public function createToken($ignored)
{
    $token = new Cartthrob_token();

    // if there's no token it means that the end user doesn't have javascript enabled
    if (false === ($card_token = ee()->input->post('payment-method-id'))) {
        return $token->set_error_message(ee()->lang->line('stripe_javascript_required'));
    }

    try {
        $params = [
            'payment_method' => $card_token,
            'email' => $this->order('email_address'),
            'description' => $this->customerId(),
        ];

        $customer = (object)$this->createRequest('createCustomer', $params)->send()->getData();
        if (!empty($customer->id)) {
            return $token->set_customer_id($customer->id)->set_token($card_token);
        }

        return $token->set_error_message(ee()->lang->line('stripe_unknown_error'));
    } catch (Exception $e) {
        return $token->set_error_message($e->getMessage());
    }
}
```