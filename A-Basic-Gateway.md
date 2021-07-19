A simple Payment Gateway is just a simple PHP Class wrapped in an ExpressionEngine Add-on. 
That said, every Gateway must follow a couple rules:

1. Your payment gateway object MUST inherit from  "Cartthrob_payment_gateway"
2. There MUST be, at a minimum, a `title` property (with the name of the gateway) 
   and a `charge($creditCardNumber)` method.

That's it. Your charge method does the magic YOU create. 

### Example Object
```php 
<?php
class Cartthrob_sample_gateway extends Cartthrob_payment_gateway
{
    public $title = 'ct.payments.sample_gateway.title';

    public function charge($creditCardNumber): \CartThrob\Transactions\TransactionState
    {
        // magic goes here
    }
}
```

Once you have the above ready, you just need to wrap it up in an ExpressionEngine Extension, call some magic to register your fancy new Payment Gateway, 
and you're off to the races. 

```php 
<?php
ee()->lang->load('cartthrob_sample_gateway', $idiom = '', $return = false, $add_suffix = true, $alt_path = __DIR__ . '/');
ee('cartthrob:PluginService')->register(Cartthrob_sample_gateway::class);
```