It's a really good idea to setup your Payment Gateway to work with both Production and Live credentials especially if you plan to distribute or reuse your Gateway across multiple projects. 

#### Gateway Properties
One convention CartThrob adheres to is to set the working data to Gateway object properties within the object contructer; below is how the Pay Trace driver does it:

```php
public function __construct()
{
	if ($this->plugin_settings('mode') == 'test') {
	    $this->API_UserName = $this->plugin_settings('test_username');
	    $this->API_Password = $this->plugin_settings('test_password');
	    $this->testMode = true;
	} else {
	    $this->API_UserName = $this->plugin_settings('api_username');
	    $this->API_Password = $this->plugin_settings('api_password');
	    $this->testMode = false;
	}

	$this->API_Url = $this->plugin_settings('api_url');
	$this->integrator_id = $this->plugin_settings('integrator_id');

	$this->createClient();
}
```

#### Gateway Settings
For reference, here's the Settings that are setup for Paytrace:

```php
public $settings = [
	[
	    'name' => 'ct.payments.paytrace.api.username',
	    'short_name' => 'api_username',
	    'type' => 'text',
	    'default' => '',
	],
	[
	    'name' => 'ct.payments.paytrace.api.password',
	    'short_name' => 'api_password',
	    'type' => 'text',
	    'default' => '',
	],
	[
	    'name' => 'ct.payments.paytrace.api.sandbox.username',
	    'short_name' => 'test_username',
	    'type' => 'text',
	    'default' => '',
	],
	[
	    'name' => 'ct.payments.paytrace.api.sandbox.password',
	    'short_name' => 'test_password',
	    'type' => 'text',
	    'default' => '',
	],
	[
	    'name' => 'ct.payments.paytrace.api.integrator_id',
	    'short_name' => 'integrator_id',
	    'type' => 'text',
	    'default' => '',
	],
	[
	    'name' => 'ct.payments.paytrace.api.mode',
	    'short_name' => 'mode',
	    'type' => 'radio',
	    'default' => 'test',
	    'options' => [
		'test' => 'sandbox',
		'live' => 'live',
	    ],
	],
];
```