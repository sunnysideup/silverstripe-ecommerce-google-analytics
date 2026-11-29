## Outstanding issues (Silverstripe 6 review)

- composer.json / src/AnalyticsTransactionReversal.php, src/CheckoutPageExtensionController.php: code targets Universal Analytics (`theiconic/php-ga-measurement-protocol`, `ga()` ecommerce plugin), which Google has discontinued; no data is recorded. Needs migration to GA4. Severity: medium (functional, not breaking).
- src/AnalyticsTransactionReversal.php: `isAnalyticsEnabled()` assumes a CheckoutPage exists (null dereference otherwise). Severity: low.
