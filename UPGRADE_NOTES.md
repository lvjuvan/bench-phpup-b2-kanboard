## Inventory
- Kanboard 1.2.5 running on PHP 7.4, upgraded to PHP 8.4.
- JSON-RPC API entry point: jsonrpc.php.

## Changes
- Replaced deprecated string offset syntax `{0}` with array index `[0]` in several files to be compatible with PHP 8.4:
  - app/Schema/Sqlite.php (line 317)
  - app/Schema/Mysql.php (line 454)
  - app/Schema/Postgres.php (line 346)
  - app/Formatter/ProjectActivityEventFormatter.php (line 40)
  - app/Filter/TaskTitleFilter.php (line 35)
  - app/Core/Csv.php (multiple occurrences)
  - app/Core/Http/Route.php (lines 103, 180)
  - app/Core/Http/Router.php (line 89)
- Added parentheses around ternary expressions combined with `?:` in ActionParameterModel.php (lines 156, 162) to satisfy PHP 8.4 parsing rules.

## Verification
- Ran `php8.4 -l` on all PHP files – no syntax errors.
- Started built‑in server (`php8.4 -S 127.0.0.1:8000`).
- JSON‑RPC calls succeeded:
  - `getVersion` returned `"master"`.
  - `createProject` created a project (result id 1).
  - `getAllProjects` returned the created project.
- No PHP error log entries were generated during these requests.

## Open items
- Permission checks for `getProjectById` and `getColumns` returned 403 with the default admin credentials; further authentication configuration may be required but does not affect the compatibility changes.
