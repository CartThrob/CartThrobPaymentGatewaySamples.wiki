While not 100% required, it's recommended that you use [Composer](https://getcomposer.org/) to setup your auto loading and handle dependency needs. 

####
```json
{
  "name": "cartthrob/cartthrob_sample_gateway",
  "description": "Example of using Omnipay with your custom CartThrob Payment Gateway add-on.",
  "minimum-stability": "stable",
  "authors": [
    {
      "name": "CartThrob",
      "email": "hello@cartthrob.com"
    }
  ],
  "autoload": {
    "classmap": [
      "src/Cartthrob_sample_gateway.php"
    ]
  },
  "require": {
    "omnipay/dummy": "^3.0"
  }
}
``` 

Note that you need to declare your driver file in the `autoload/classmap` structure as well as use external libraries your Gateway add-on may need. 