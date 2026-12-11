# Dash Market Inventory for Linux (testnet)

Test builds of **Dash Market Inventory** for x86_64 Linux: a spreadsheet-style inventory editor for Dash Market / Yappr shop owners on Dash Platform **testnet**.

- Grid columns: Status (Active/Paused + delete), Item Name, SKU, Link, Price, Quantity, Value, Cost, Margin, Wanted Stock, Variance, Notes.
- Click a column header to sort items high → low, and click again for low → high. Variants inside an item always stay in their order on Dash.
- **Resize columns** by dragging the edge of a header. Double-click an edge to reset that column; **Reset columns** (next to the search boxes) resets all of them. Dragging never sorts. Each column has a minimum width, Status stays leftmost, and your widths are remembered per signed-in user. With the edge focused, the left and right arrow keys resize by 10 px.
- Items with variants expand and collapse, as in the mobile app.
- The first image of each listing appears as a 22-pixel thumbnail in front of the item name. Hold the cursor over it to see it at three times that size. Rows stay the same height. Items with no image show a small empty square so names stay lined up. A variant row shows its own image only if the listing has one for that variant.
- Price, SKU, quantity, Active/Paused and delete come from the storefront contracts (v12 and v11-beta). You push edits to Dash with **Save to Dash**.
- Link, Cost, Wanted Stock and Notes are stored only on your computer, in `~/.local/share/dash-market-inventory/<identity>-<shop>.csv`.
- **Link** sets a row's quantity from another SKU, for example `RED-5 * 2` or `BOX10/10`. A linked row's Value is $0, because its stock is already counted on the source item. Links stay in that local file when you use Reload (Reload refreshes listings from Dash; it does not throw away local links). Quantity changes that come from a link still show as unsaved until you Save to Dash. **Discard** reverts unsaved Dash edits and removes any link whose computed quantity differs from the Dash quantity, then writes the local file so those links do not come back after Reload. Links whose quantity already matches Dash (for example after a successful Save) are kept. Cost, Wanted Stock and Notes are kept.
- **Linked cost.** A working Link also fills the row's **Cost**. For `*` and `/`, the cost uses the opposite of the quantity operator: `SRC * 3` makes Quantity = source × 3 and Cost = the source row's Cost ÷ 3; `SRC / 10` makes Quantity = source ÷ 10 and Cost = the source Cost × 10. Chains use each intermediate row's linked (and adjusted) cost. `+ N` and `- N` stay the same: they add or subtract N currency units (`SRC + 3` adds $3.00). The Cost cell shows 🔗, becomes read-only, and Margin follows it. Hover for the math. Money is rounded to the cent (half up), not floored like Quantity, and a result below zero shows $0.00. If the source row has no Cost, the linked row has none either (nothing is invented). A broken link or a loop leaves your own Cost in place and editable. The Cost you typed stays in the CSV and returns when you remove the link. Linked costs are calculated live and never written to the CSV.
- **Adjust a linked cost.** A small ± button next to a linked Cost opens a popover where you can add a **Plus ($)** amount, a **Minus ($)** amount, or a **Percent** (including a negative percent, e.g. -10% or +15%). The adjustment is applied after the link math, shown in the cell (for example `🔗 $12.40 (+15%)`), and stored in the local CSV's `cost_adj` column. Older CSV files without that column still load. Clearing the adjustment removes it. It only changes Cost while a working link is filling that cell; if you remove the link, your typed cost comes back and the saved adjustment is kept in the file, then applied again if you put the link back.
- **Delete pending.** Clicking the bin icon marks a listing for deletion on this computer only. The Status pill then says **Delete pending** (with a dashed outline) and an **Undo** button appears in the Item Name cell, next to the listing's name and badges, where it is fully visible. The footer says how many deletes are pending and that they reach Dash only when you use **Save to Dash**. **Discard** reverts pending deletes, and so does Undo. Reload keeps them, like other pending edits. If a Save to Dash doesn't confirm a delete, the row shows **Delete failed** with the reason, plus **Retry** (opens Save to Dash again) and **Undo**.
- **History change types.** Every History entry, both saves from this app and changes imported from Dash, shows what kind of change it was on the collapsed row: Created, Deleted, Quantity, Price, SKU, Status, Title, Variants, Images or Other. If an entry has one kind of change, the row shows the label and a short detail (for example `Quantity 5 → 3`) and has no disclosure triangle. If it has several kinds, the row shows a chip for each and keeps the triangle to open the full details. Created and Deleted rows have no triangle unless there is something else to show (for example an error on a failed save). Versions that can't be compared get no type label.
- **History.** The History screen lists the saves made from this app. **Load history from Dash** adds every earlier change to this shop's listings that Dash Platform has on record, and **Show imported changes** turns them on or off (your choice is remembered). Changes that match a save recorded on this computer (same transaction, or same listing and version) are highlighted as made from this app. Dash Platform itself keeps only the current version of each listing, so the earlier versions come from the Dash Platform Explorer, a third-party service (`testnet.platform-explorer.pshenmic.dev`, read-only requests). It cannot say which app made a change, so changes from the website, a phone or another computer are listed but not highlighted. Versions the service is missing are reported, never guessed.
- Items with variants show Price, Quantity and Value on the item row. Quantity is the total of variants that are not linked; a variant whose quantity comes from a working link is left out, because that stock is already counted on its source row. A link that is broken still counts in the total. Value is the sum of the variant values (a working link counts as $0). Cost, Margin, Wanted Stock and Variance are set per variant.
- Price and Cost accept `.99`, `$.99`, `0.99` or `5.`.
- The top of the window shows Total Inventory Value. Below it are search boxes for item name and SKU.
- **Import.** An **Import ▾** button after the SKU search box offers **Dash Market file (.csv)** and **Etsy export (.csv)**; each opens a file picker and then a **preview** where nothing has changed yet. The preview lists new items and items whose SKU already exists, with warnings and errors per row and a checkbox to include or leave out each row. **SKU decides what exists**: every item SKU and variant SKU in the file is compared (ignoring case) with the shop's listings and variants, including unsaved SKU edits and rows staged by an earlier import. A title match alone never counts. For each SKU that already exists, the preview shows the existing item next to the incoming values and asks **Skip** (the default) or **Overwrite**, with **Skip all** and **Overwrite all**; Import waits until every included conflict has a choice. Overwrite sets status, SKU, price, stock and per-variant price, stock and SKU from the file (variants matched by SKU, then by name); the existing description, category, tags, weight, images, title and variant structure are left alone, and the preview says so. Rows with no matching SKU become **new listings**. Importing only **stages** changes on this computer: new rows get a dashed outline and a New badge, edits to existing items show as unsaved, and nothing reaches Dash until **Save to Dash** (which now also creates new listings). **Discard** removes staged rows. Staged rows are remembered across restarts like other unsaved changes.
- **Etsy imports never bring in images** (Etsy doesn't allow hot-linking); add images to those listings separately. Variants are the cartesian product of the VARIATION values; the listing price is used for every variant; Etsy's listing-level quantity is not spread over variants. SKUs are matched to variants by their value (for example `Single Piece` ↔ `1`, `10 Pack` ↔ `10`), never by position; a SKU that can't be placed confidently is left blank and flagged in the preview. Prices keep the file's currency (no conversion). New Etsy listings are created Paused unless you choose Active in the preview.
- Sign in with DashPay or an identity key. You can also view any shop read-only. The "Sign in with Dash" QR code and **Copy sign-in link** carry DashPay's App Connect link, `dashpay://connect?v=2&n=t&r=…`. Scan it with a DashPay testnet build that handles `dashpay://connect` (11.9.2 or newer).
- Keys are encrypted with your system keyring. Without a keyring they are kept in memory only.

- **File → Save As…** (Ctrl+Shift+S) saves a copy of **everything currently in the client** as a CSV: every listing and variant, on Dash or staged by an import, with unsaved edits applied. It uses the Dash Market import template columns (Item Name, Price, Currency, Quantity, SKU, Item SKU, Group, Option1 Name, Option1 Value, …, Category, Tags, Weight, Description, Status, Image1) and adds Link, Cost, Cost Adj, Wanted Stock, Notes and Doc ID. The Import ▾ → Dash Market file reads it back, including those extra columns (they are optional). Listings marked for deletion are left out. The working local file stays where it is.
- **The working local file now follows the shop on Dash.** After the shop loads, rows in `~/.local/share/dash-market-inventory/<identity>-<shop>.csv` whose listing is no longer in the shop (deleted on Dash) are **moved to an archive file** `<identity>-<shop>.orphaned-local-data.csv` in the same folder, not deleted, and the footer says how many rows were moved, with a **Show archive** link. Every listing and variant that is on Dash gets a row in the working file, so it is no longer missing live listings. Rows of listings staged by an import are left alone.

## Install

**AppImage**

```
chmod +x dash-market-inventory-0.1.13-testnet-x86_64.AppImage
./dash-market-inventory-0.1.13-testnet-x86_64.AppImage
```

If it doesn't start:
- Ubuntu 22.04+ may need `sudo apt install libfuse2`.
- On Ubuntu 24.04 the Chromium sandbox may be blocked by AppArmor. Run it with `--no-sandbox`, or install the .deb.

**Debian / Ubuntu**

```
sudo apt install ./dash-market-inventory-0.1.13-testnet-amd64.deb
```

Download from the Releases page. Testnet only. Saving publishes document updates to Dash Platform testnet and uses Platform credits.

## License

Released under the MIT License, see [LICENSE](LICENSE).

## What's new in v0.1.13-testnet

- **Local fields work on staged rows.** Link, Cost, Cost Adj (the ± button on a linked cost), Wanted Stock and Notes can now be edited on listings that an import staged but that are not on Dash yet: single items, variants, and the main row of an item with variants. The data is stored under the staged listing's stable local id (`new:…`) in the same working file as the other local data, `~/.local/share/dash-market-inventory/<identity>-<shop>.csv`, so it survives reloads and app restarts. Rows keyed by a `new:` id are never treated as orphans.
- Margin, Variance, linked quantity and linked cost work on staged rows, and links between staged rows and live rows work in both directions. After a successful Save to Dash, the data moves to the new document id as before.
- **Discard** and removing a staged row also remove the local data entered on those staged rows. The Discard confirmation says so.
- **Save As** now writes an extra last column, **Item Notes**, which holds the notes of the main row of an item with variants. The importer reads it back. The earlier columns are unchanged.

