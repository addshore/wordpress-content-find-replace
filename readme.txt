=== Shore Content Tweaks ===
Contributors: addshore
Tags: find, replace, regex, content, migration
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 8.0
Stable tag: 0.1.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Unlimited content find/replace rules with regex support, Wikimedia thumbnail rewrite preset, migration preview, and rollback snapshots.

== Description ==

Shore Content Tweaks provides:

* Unlimited rule-based find/replace for post content.
* Plain text or regex matching.
* Per-rule controls for ignore-case, admin behavior, and post type targeting.
* Built-in Wikimedia preset to round thumbnail sizes up to supported Wikimedia standards.
* Safe migration workflow: preview rewrites before applying, then rollback by run ID if needed.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/` or install via the Plugins screen.
2. Activate the plugin.
3. Open **Tools → Shore Content Tweaks**.
4. Add custom rules and/or click **Install Wikimedia Preset Rule**.
5. Save settings.
6. (Optional) Use the migration section to preview and apply DB rewrites.

== Development (Docker Compose) ==

The repository includes a local container setup in `docker-compose.yml`.

1. Start services:
`docker compose up -d db wordpress`
2. Install WordPress (first run only):
`docker compose run --rm wpcli core install --url=http://localhost:8080 --title='Shore Content Tweaks Dev' --admin_user=admin --admin_password=admin --admin_email=admin@example.com --skip-email`
3. Activate this plugin:
`docker compose run --rm wpcli plugin activate shore-content-tweaks/shore-content-tweaks.php --url=http://localhost:8080`
4. Validate it is active and loaded:
`docker compose run --rm wpcli plugin is-active shore-content-tweaks/shore-content-tweaks.php --url=http://localhost:8080`
`docker compose run --rm wpcli eval 'echo class_exists("WCFR_Plugin") ? "WCFR_Plugin loaded" : "WCFR_Plugin missing";' --url=http://localhost:8080`

Use `http://localhost:8080` for the frontend and `http://localhost:8080/wp-admin` for admin.
To stop containers, run `docker compose down` (or `docker compose down -v` to reset DB and WordPress data).

== Frequently Asked Questions ==

= Is regex required? =
No. Each rule can use plain text replacement or regex.

= What happens with invalid regex patterns? =
Invalid regex rules are skipped at runtime and warnings are shown to administrators.

= Can I undo a migration? =
Yes. Each applied migration run stores snapshots and can be rolled back from the Tools page.

== Screenshots ==

1. Rules management UI under Tools.
2. Migration preview table.
3. Rollback run list.

== Changelog ==

= 0.1.1 =
* Renamed to Shore Content Tweaks and updated plugin metadata.

= 0.1.0 =
* Initial release.
* Unlimited rules with regex/plain modes.
* Wikimedia preset support.
* Migration preview, apply, and rollback.

== Upgrade Notice ==

= 0.1.1 =
Renamed to Shore Content Tweaks; existing rule and migration settings are preserved. Deactivate the old plugin before installing this renamed package. Do not uninstall the old plugin, as uninstalling deletes its stored settings.

= 0.1.0 =
Initial release.
