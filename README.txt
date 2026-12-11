MY GROCERY TRACKER - VERSION 34

WHAT'S NEW IN VERSION 19
1. Add to Shopping Cart now displays Shop name as compact checkbox-style choices, matching the Expiry Tracking controls. Shop selection is single-choice because each cart entry is purchased from one shop. The selected shop continues to be saved with the cart item and purchase record.
2. Monthly spending no longer has Year or Month filters. It shows monthly totals across all recorded purchases.
3. Compare selected months now contains a Year dropdown and month checkboxes for the selected year.
4. You can select months in one year, change the Year dropdown, and select additional months in another year. Earlier selections remain selected, allowing cross-year comparisons.
5. The comparison totals, purchase counts, and item spending table include only the selected months.

ALL PREVIOUS FEATURES RETAINED
- Grocery Vault, including the existing Enable Product Filter checkbox and Category / Brand filters.
- Shopping cart, quantity, unit price, purchase date, shop, and all expiry tracking modes.
- Expiry Tracker, compact product/category/brand rows, Category / Brand filters, and editable expiry batches.
- Purchase records, clickable filters, search, date filters, edit and delete.
- Item price history with Product, Shop, Brand, and Category filters.
- Manage Categories and Manage Purchase Stores.
- Full JSON backup / restore and CSV import / export.
- Existing browser storage keys and purchase data are unchanged.

INSTALL / UPDATE
1. Unzip this archive.
2. Replace the files in your existing GitHub Pages repository with the contents of the "My Grocery Tracker" folder.
3. Commit and push the changes.
4. Reopen the website. If the old version remains visible, close the tab and reopen it after a short wait so the v35 service-worker cache can activate.

DATA NOTE
Replacing website files does not delete existing browser data. Export a full app backup (JSON) before updating as a precaution. The app continues using the existing browser storage keys, so purchases, Grocery Vault items, cart entries, customised categories and stores, and expiry data remain on the same browser/device.


Version 28 fix: Restored the optional Brand input in the Add to Shopping Cart form. This resolves the missing mBrand element that caused the Add to Cart action to fail. Service worker cache version updated to grocery-tracker-v21.


Version 34 updates:
- Removed Shopping Budget and Cart Total from Shopping Cart.
- Added Overall Purchase Amount and Filtered Purchase Amount to All Purchases.
- Purchase amount summaries update automatically for the current search, date range, and category/brand/store filters.
- Overall amount always includes all completed purchase records.


Version 35 update:
- Added Shopping Cart filters matching Grocery Vault: search by product name or category, category filter chips, optional Enable Product Filter for product-name chips, and Clear filters.
- Filter actions preserve the original cart item indexes, so Make purchased and Remove continue to act on the correct item when the cart is filtered.
- Updated the service-worker cache to grocery-tracker-v35.
