# Dash Market Inventory for Linux (testnet)

Test builds of **Dash Market Inventory** for x86_64 Linux: a spreadsheet-style inventory editor for Dash Market / Yappr shop owners on Dash Platform **testnet**.

- Grid columns: Status (Active/Paused + delete), Item Name, SKU, Link, Price, Quantity, Value, Cost, Margin, Wanted Stock, Variance, Notes.
- Click a column header to sort items high → low, and click again for low → high. Variants inside an item always stay in their order on Dash.
- Items with variants expand and collapse, as in the mobile app.
- The first image of each listing appears as a 22-pixel thumbnail in front of the item name. Hold the cursor over it to see it at three times that size. Rows stay the same height. Items with no image show a small empty square so names stay lined up. A variant row shows its own image only if the listing has one for that variant.
- Price, SKU, quantity, Active/Paused and delete come from the storefront contracts (v12 and v11-beta). You push edits to Dash with **Save to Dash**.
- Link, Cost, Wanted Stock and Notes are stored only on your computer, in `~/.local/share/dash-market-inventory/<identity>-<shop>.csv`.
- **Link** sets a row's quantity from another SKU, for example `RED-5 * 2` or `BOX10/10`. A linked row's Value is $0, because its stock is already counted on the source item. Links stay in that local file when you use Reload (Reload refreshes listings from Dash; it does not throw away local links). Quantity changes that come from a link still show as unsaved until you Save to Dash. **Discard** reverts unsaved Dash edits and removes any link whose computed quantity differs from the Dash quantity, then writes the local file so those links do not come back after Reload. Links whose quantity already matches Dash (for example after a successful Save) are kept. Cost, Wanted Stock and Notes are kept.
- Items with variants show Price, Quantity and Value on the item row. Quantity is the total of variants that are not linked; a variant whose quantity comes from a working link is left out, because that stock is already counted on its source row. A link that is broken still counts in the total. Value is the sum of the variant values (a working link counts as $0). Cost, Margin, Wanted Stock and Variance are set per variant.
- Price and Cost accept `.99`, `$.99`, `0.99` or `5.`.
- The top of the window shows Total Inventory Value. Below it are search boxes for item name and SKU.
- Sign in with DashPay or an identity key. You can also view any shop read-only. The "Sign in with Dash" QR code and **Copy sign-in link** carry DashPay's App Connect link, `dashpay://connect?v=2&n=t&r=…`. Scan it with a DashPay testnet build that handles `dashpay://connect` (11.9.2 or newer).
- Keys are encrypted with your system keyring. Without a keyring they are kept in memory only.

## Install

**AppImage**

```
chmod +x dash-market-inventory-0.1.7-testnet-x86_64.AppImage
./dash-market-inventory-0.1.7-testnet-x86_64.AppImage
```

If it doesn't start:
- Ubuntu 22.04+ may need `sudo apt install libfuse2`.
- On Ubuntu 24.04 the Chromium sandbox may be blocked by AppArmor. Run it with `--no-sandbox`, or install the .deb.

**Debian / Ubuntu**

```
sudo apt install ./dash-market-inventory-0.1.7-testnet-amd64.deb
```

Download from the Releases page. Testnet only. Saving publishes document updates to Dash Platform testnet and uses Platform credits.
