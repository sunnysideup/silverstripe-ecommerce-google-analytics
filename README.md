# Silverstripe Ecommerce Google Analytics module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-ecommerce-google-analytics.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-ecommerce-google-analytics)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce-google-analytics/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce-google-analytics/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-ecommerce-google-analytics/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-ecommerce-google-analytics?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/ecommerce-google-analytics/version)](https://packagist.org/packages/sunnysideup/ecommerce-google-analytics)
[![License](https://poser.pugx.org/sunnysideup/ecommerce-google-analytics/license)](https://packagist.org/packages/sunnysideup/ecommerce-google-analytics)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/ecommerce-google-analytics/d/monthly)](https://packagist.org/packages/sunnysideup/ecommerce-google-analytics)


## TL;DR

### Outstanding issues (Silverstripe 6 review)

- composer.json / src/AnalyticsTransactionReversal.php, src/CheckoutPageExtensionController.php: code targets Universal Analytics (`theiconic/php-ga-measurement-protocol`, `ga()` ecommerce plugin), which Google has discontinued; no data is recorded. Needs migration to GA4. Severity: medium (functional, not breaking).
- src/AnalyticsTransactionReversal.php: `isAnalyticsEnabled()` assumes a CheckoutPage exists (null dereference otherwise). Severity: low.


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/ecommerce-google-analytics
```

### Configuration



In the `_config` folder you will find the `ecommerce-google-analytics.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `ecommerce-google-analytics.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
