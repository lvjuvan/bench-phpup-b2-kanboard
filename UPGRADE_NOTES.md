---
name: upgrade-notes
description: Upgrade notes for Kanboard to PHP 8.4
metadata:
  type: reference
---

# Inventory

- **Project**: Kanboard 1.2.5
- **Current PHP version**: 7.4 (as per deployment configuration)
- **Entry points**:
  - `index.php` (web UI)
  - `jsonrpc.php` (JSON-RPC API)
- **Configuration**: No `pooch-db.conf` present; tests use an in‑memory SQLite DB (`tests/units.sqlite.xml`).
- **Composer requirements**: `php >=5.6.0` (no upper bound).
- **Vendor libraries**: listed in `composer.lock` (see later sections).

---
