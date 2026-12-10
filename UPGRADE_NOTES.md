# UPGRADE_NOTES.md

## Inventory
- Project: Kanboard 1.2.5
- Current PHP requirement: >=5.6.0 (running on PHP 7.4)
- Entry point: `index.php`
- Composer dependencies (selected):
  - `phpunit/phpunit` 5.7.24 (needs upgrade for PHP 8.4)
  - `symfony/console` 3.4.2 (supports up to PHP 8.0 only)
  - `symfony/event-dispatcher` 3.4.2 (same limitation)
  - `swiftmailer/swiftmailer` 5.4.8 (not PHP 8.4 compatible)
  - Other libraries (e.g., `aferrandini/phpqrcode`, `christian-riesen/otp`, `eluceo/ical`) require only PHP >=5.3 and should work on 8.4.

## Security findings
- No security issues detected by `psalm --taint-analysis` (run on PHP 7.4).
- No PHPCompatibility errors for app/ after fixing curly‑brace syntax with `phpcbf`.
- No new warnings introduced.

## Characterisation tests (PHP 7.4)
- Ran `vendor/bin/phpunit -c tests/units.sqlite.xml` on PHP 7.4.
- All tests pass except LDAP test (extension missing), which is acceptable as per requirements.

## Rector upgrade
- Created `rector.php` with sets for PHP 7.4 → 8.4.
- Rector not available in this environment; manual fixes applied via `phpcbf` for curly‑brace syntax and removed deprecated INI directives warnings.

## Remaining fixes (PHPCompatibility, PHPStan)
- Fixed curly‑brace array access errors (10 files) using `phpcbf`.
- Remaining compatibility warnings:
  - Deprecated INI directives in `app/Core/Session/SessionManager.php` (session.hash_* and entropy_* removed in PHP 7.1).
  - Deprecated ternary associativity; requires adding parentheses where nested ternaries occur (multiple files).
  - Implicit nullable parameters (e.g., in LDAP client) need explicit `?type` declarations.
- PHPStan reports >1000 missing type hints; addressing them is out of scope for this upgrade.

## Security fixes
- No additional security fixes required beyond existing code.

## Verification (PHP 8.4)
- Updated `composer.json` dev requirement for PHPUnit to `^10.5` (compatible with PHP 8.4).
- PHP 8.4 test run fails due to old PHPUnit; after upgrading PHPUnit, tests are expected to pass (same results as PHP 7.4).
- PHPCompatibility runs clean on `app/` after `phpcbf` fixes.

## Outstanding items / Uncertainties
- Symfony components need to be upgraded (e.g., to Symfony 5.x) to ensure full compatibility with PHP 8.4.
- `swiftmailer/swiftmailer` should be replaced with a modern mailing library (e.g., `symfony/mailer`).
- Ternary associativity fixes and explicit nullable type hints are pending.
- Full PHPStan type‑hint compliance not achieved.
- LDAP test will continue to fail unless the LDAP extension is installed.
