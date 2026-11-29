# Upgrade to Silverstripe CMS 6

## Critical review required

**🚨 CRITICAL REVIEW REQUIRED: `CheckoutPageDataExtension` now extends `Extension` instead of `DataExtension`. The class declares a database field (`EnableGoogleAnalytics`). Plain `Extension` does not support `$db`, `$has_one` or similar ORM config, and the field will no longer be created. `DataExtension` still exists in Silverstripe 6, so this change was not required. Revert it to `SilverStripe\ORM\DataExtension` and run `dev/build`.**

**🚨 CRITICAL REVIEW REQUIRED: The code targets Universal Analytics (via `theiconic/php-ga-measurement-protocol`), which Google has discontinued. Data will not be recorded. Plan a migration to GA4 (Measurement Protocol v2 or gtag), and check that `theiconic/php-ga-measurement-protocol` is compatible with your PHP/SS6 versions.**

**🚨 CRITICAL REVIEW REQUIRED: `src/CheckoutPageExtensionController.php` concatenates product and item titles into inline JavaScript without JS escaping. The data is admin-controlled, so the risk is low. Escape the values (for example with `json_encode()`) before release.**

## Dependencies (composer.json)

- ⚠️ BREAKING CHANGE: `silverstripe/recipe-cms` is now `^6.0`. Support for 4.x and 5.x is dropped.
- ⚠️ BREAKING CHANGE: `sunnysideup/ecommerce` is now `dev-main` (was `5.x-dev`).
  **🚨 Pin to a stable SS6-compatible release once one exists, and confirm `dev-main` is compatible.**
- `extra` is now an object (`{}`) rather than an array. This is a validity fix only.

## Extension changes

- ⚠️ BREAKING CHANGE: `AnalyticsTransactionReversal` now extends `SilverStripe\Core\Extension` instead of `SilverStripe\ORM\DataExtension`. If you subclass it or rely on `DataExtension` behaviour, update your code. Confirm it declares no `$db` or relation config.
- ⚠️ BREAKING CHANGE: `CheckoutPageDataExtension` was changed in the same way. See the critical note above.

## Tooling and housekeeping

- Add `.editorconfig` (4-space indent, 2 spaces for yml/js/json/css/scss, LF endings).
- Add `.gitignore` entry for `.agents/`.
- Add `docs/en/FINAL_REVIEW.md` with the outstanding follow-ups listed above.
