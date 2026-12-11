---
name: upgrade-notes
description: Upgrade notes for Kanboard 1.2.5 from PHP 7.4 to PHP 8.4
metadata:
  type: reference
---

# Inventory

- **Project**: Kanboard (version 1.2.5)
- **Current PHP version**: 7.4 (as indicated in the description and code comments)
- **Target PHP version**: 8.4 (available in the sandbox as `php8.4`)
- **Composer constraints**: `"php": ">=5.6.0"` – no explicit upper bound, so upgrading is allowed.
- **Key entry points**:
  - `index.php` – front controller that loads `app/common.php` and dispatches the router.
  - `jsonrpc.php` – JSON‑RPC API entry point used by the integration tests.
- **Database driver**: SQLite by default (`DB_DRIVER = 'sqlite'` in `config.default.php`).
- **Test suite**: PHPUnit 5.7.24 under `tests/` with unit, integration and acceptance tests.
- **External tools available**: `php5.6`, `php7.4`, `php8.4`, `composer` (dump‑autoload), `rector`, `phpstan`, `phpcs` (PHPCompatibility), but **`psalm.phar` is missing**.

# Security findings (placeholder)

- **Tool missing**: `psalm.phar` – required for the taint‑analysis step. Without it we cannot generate the security baseline.
- **Test failures**: Running integration tests on PHP 7.4 fails with an undefined constant `API_URL` and a network resolution error (`fopen(): php_network_getaddresses: getaddrinfo failed`). These are environment‑related issues that need a reachable host for the JSON‑RPC endpoint.

# Next steps (to be performed once missing dependencies are provided)

1. **Add `psalm.phar`** to the repository (or provide a download script) so we can run `psalm.phar --taint-analysis` and record any security findings.
2. **Fix test environment**:
   - Provide a reachable hostname for `API_URL` (e.g., map `app` to `127.0.0.1` in `/etc/hosts` or adjust the constant in the test config).
   - Ensure the built‑in PHP server is running (`php8.4 -S 127.0.0.1:8000`) before executing integration tests.
3. **Run characterization tests** on PHP 7.4 to capture current behaviour.
4. **Create `rector.php`** and apply incremental upgrades toward PHP 8.4.
5. **Run PHPCompatibility and PHPStan**, fix remaining issues manually.
6. **Re‑run taint analysis** until clean.
7. **Run the full test suite on PHP 8.4** to verify successful upgrade.

# Open items

- Provide `psalm.phar` (or a method to obtain it offline).
- Resolve the `API_URL` host resolution error for integration tests.
- Once the above are addressed, continue with steps 2‑8 of the upgrade playbook.
