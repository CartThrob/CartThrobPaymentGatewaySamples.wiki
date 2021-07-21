The purpose of this repository is to demonstrate how a CartThrob Payment Gateway should, ideally, be laid out as a program.
They're pretty simple at the core, by design, though depending on your use case can be challenging in their own right. To help with this,
this repository contains multiple branches with different use cases and examples.

> Note that the Payment Gateway Driver structure is identical between those shipped with CartThrob and custom Gateways. This means you can use the existing Drivers for reference on how to implement certain features.

### The Basics
At the core, a CartThrob Payment Gateway is simply an [ExpressionEngine Extension](https://docs.expressionengine.com/latest/development/extensions.html) and a [CartThrob Gateway Driver](https://github.com/CartThrob/CartThrobPaymentGatewaySamples/wiki/A-Complete-Gateway-Object) rolled into one. The ExpressionEngine add-on loads the Gateway Driver and informs CartThrob about it so it's ready for use. 

### The ExpressionEngine Extension
It really is as simple as:
```php 
<?php
ee()->lang->load('cartthrob_sample_gateway', $idiom = '', $return = false, $add_suffix = true, $alt_path = __DIR__ . '/');
ee('cartthrob:PluginService')->register(Cartthrob_sample_gateway::class);
```