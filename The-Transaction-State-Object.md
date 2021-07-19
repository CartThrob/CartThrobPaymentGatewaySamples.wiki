With only few exceptions, all payment methods that interact with your remote payment gateway will have to return an instance of `CartThrob\Transactions\TransactionState`. Below is the implementation for the various use cases. 

### Basic Use
Note that all Payment Requests should include a transaction ID from the remote Gateway as well as being set to their status. This is to allow debugging and a paper trail on all requests. How to access the remote Transaction ID is very much dependent and unique on a per gateway basis though so has been omitted from the examples. 

```php
use CartThrob\Transactions\TransactionState;

//fluent use
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setAuthorized()->setTransactionId($trans_id);

return $state;
```

You can also set it up on instantiation:
```php
return new TransactionState([
    'transaction_id' => '', //from remote gateway
    'failed' => true, 
    'error_message' => 'Example Message'
]);
```

### Authorized Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setAuthorized()->setTransactionId($trans_id);

return $state;
```

### Failed Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setFailed()->setTransactionId($trans_id);

return $state;
```

### Declined Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setDeclined()->setTransactionId($trans_id);

return $state;
```

### Expired Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setExpired()->setTransactionId($trans_id);

return $state;
```

### Canceled Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setCanceled()->setTransactionId($trans_id);

return $state;
```

### Processing Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setProcessing()->setTransactionId($trans_id);

return $state;
```

### Pending Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setPending()->setTransactionId($trans_id);

return $state;
```

### Failed Payment
```php
$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
$state->setFailed()->setTransactionId($trans_id);

return $state;
```