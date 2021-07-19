With only few exceptions, all payment methods that interact with your remote payment gateway will have to return an instance of `CartThrob\Transactions\TransactionState`. Below is the implementation for the various use cases. 

### Authorized
```php
use CartThrob\Transactions\TransactionState;

$state = new TransactionState();
$state->setAuthorized()->setTransactionId($trans_id)
```