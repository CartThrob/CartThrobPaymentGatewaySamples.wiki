The purpose of this repository is to demonstrate how a CartThrob Payment Gateway should, ideally, be laid out as a program.
They're pretty simple at the core, by design, though depending on your use case can be challenging in their own right. To help with this,
this repository contains multiple branches with different use cases and examples.

> Note that the Payment Gateway Driver structure is identical between those shipped with CartThrob and custom Gateways. This means you can use the existing Drivers for reference on how to implement certain features.

### The Basics
At the core, a CartThrob Payment Gateway is simply an [ExpressionEngine Extension](https://docs.expressionengine.com/latest/development/extensions.html) and a [CartThrob Gateway Driver](https://github.com/CartThrob/CartThrobPaymentGatewaySamples/wiki/A-Complete-Gateway-Object) rolled into one. The ExpressionEngine add-on loads the Gateway Driver and informs CartThrob about it so it's ready for use and the Gateway driver does the heavy lifting of interacting with the remote Payment Gateway system(s). 

#### The ExpressionEngine Extension
It really is as simple as:
```php 
<?php
ee()->lang->load('cartthrob_sample_gateway', '', false, true, __DIR__ . '/');
ee('cartthrob:PluginService')->register(Cartthrob_sample_gateway::class);
```

#### The Driver Object
This is where things get a little more involved. While a simple Driver can be done in [under 10 lines](https://github.com/CartThrob/CartThrobPaymentGatewaySamples/wiki/A-Basic-Gateway), for complicated flows, you'll have to set it up accordingly. CartThrob does attempt to handle the heavy lifting on the most popular paradigms (embedded forms, offsite payments, etc) but you'll have to implement the Driver accordingly to do so.