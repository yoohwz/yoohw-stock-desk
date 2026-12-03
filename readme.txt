=== Stock Desk for WooCommerce ===
Contributors: yoohw
Tags: woocommerce, inventory, stock management, low stock, csv export
Requires at least: 6.3
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 0.1.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Find low-stock products, adjust WooCommerce stock in bulk, review stock movement history, and export inventory and history to CSV.

== Description ==

Stock Desk for WooCommerce gives store teams one place in WordPress admin to check stock, update quantities after a count or delivery, and review what changed.

* **Find products.** Search by product name, SKU, or ID. Filter by category or stock status, including low stock and out of stock.
* **Adjust stock.** Select one or more products on the current page to set, increase, or decrease stock. Choose a reason and add a note if needed. Each adjustment reports how many updates succeeded, failed, or were skipped.
* **Review stock history.** See the quantity before and after each recorded change, along with its source, reason, and any note. Filter by product ID, source, reason, or date.
* **Export to CSV.** Download inventory or stock history with the current filters applied across all result pages.

Stock Desk uses your existing WooCommerce quantities, backorder settings, and low-stock thresholds. WooCommerce continues to handle inventory emails. Stock Desk is free to use and requires no account or license key.

== Installation ==

1. Install and activate WooCommerce 8.0 or later.
2. In WordPress admin, go to **Plugins > Add New Plugin**, search for **Stock Desk for WooCommerce**, then install and activate it. If you already have the ZIP file, use **Upload Plugin**.
3. Enable stock management in WooCommerce for the products you want to manage, then open **Stock Desk > Inventory**.

== Frequently Asked Questions ==

= How do I adjust stock? =

In **Stock Desk > Inventory**, select one or more rows, choose an action, enter the quantity and reason, and click **Apply to selected**. Each adjustment applies to up to 25 products on the current page. Viewing stock history and exporting CSV require permission to manage WooCommerce. Adjusting stock also requires permission to edit the affected products.

= How does Stock Desk handle variations? =

Variations that manage their own stock appear as separate rows. When variations share stock managed by the parent product, the shared quantity appears once on the parent. Search by a variation's SKU or ID to find the product that owns its stock.

= What changes does stock history record? =

While tracking is active, Stock Desk records manual adjustments, standard WooCommerce stock updates, stock reductions and restorations from orders, and refunds that restock items. Changes made before tracking began or written directly to the database are outside this history. Concurrent updates from other tools can affect the before-and-after quantities reported for those updates.

= Does Stock Desk support decimal quantities, backorders, and HPOS? =

Yes. WooCommerce controls backorders and uses whole-number quantities by default. Stock Desk respects WooCommerce quantity filters when the store is configured to use decimal quantities. It supports WooCommerce High-Performance Order Storage (HPOS).

= Can I import stock from a CSV file? =

Stock Desk exports inventory and history as CSV. For imports, use the WooCommerce product CSV importer.

= What happens to my stock and history if I remove the plugin or activate Premium? =

Deactivating or uninstalling Stock Desk retains its history and settings. When Premium is active, it takes over stock adjustments and tracking. Existing history from this plugin remains available to view and export separately. Switching leaves WooCommerce quantities as they are.

= What data does Stock Desk store? =

Stock history is stored in your WordPress database. Records can include a product ID, name and SKU, quantities, a timestamp, the source and reason, and a user ID or order reference where applicable. Notes are optional. Avoid adding personal information to them. Stock Desk sends no telemetry.

== Changelog ==

= 0.1.3 =
* Update the display name to Stock Desk for WooCommerce and refresh the plugin listing.
* Read database diagnostics for stock adjustments through the WordPress database API.

= 0.1.2 =
* Update the plugin folder and translation text domain to yoohw-stock-desk.

= 0.1.1 =
* Update internal identifiers while preserving existing stock history and adjustment records.

= 0.1.0 =
* Initial version with inventory views, stock adjustments, stock history, and CSV exports.
