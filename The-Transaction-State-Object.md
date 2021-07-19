With only few exceptions, all payment methods that interact with your remote payment gateway will have to return an instance of `CartThrob\Transactions\TransactionState`. Below is the implementation for the various use cases. 

### Basic Use
```php
use CartThrob\Transactions\TransactionState;

$state = new TransactionState();
$trans_id = ''; //returned by the payment gateway
return $state->setAuthorized()->setTransactionId($trans_id);
```