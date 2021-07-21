CartThrob ships with the [Omnipay Payment Processing Library](https://omnipay.thephpleague.com/) (version ^3.0) and makes heavy use of it in the internal Payment Gateway Drivers. While CartThrob includes drivers for Stripe, PayPayl, and others, you can implement additional Omnipay drivers within your custom add-on. 

> Note that you can find a work example of this in the omnipay branch of this repo. 

### Getting Started
Using Omnipay in your CartThrob Gateway is as easy as using Omnipay in any project; just add the driver to your composer file and use Omnipay as directed for the Omnipay Driver. 

#### Composer Example
The one included in the `omnipay` branch is below:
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
