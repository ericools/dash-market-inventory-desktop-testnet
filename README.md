# Dash Market Inventory for Linux (testnet)

Test builds of **Dash Market Inventory** for x86_64 Linux: a spreadsheet-style inventory editor for Dash Market / Yappr shop owners on Dash Platform **testnet**.

- Grid columns: Status (Active/Paused + delete), Item Name, SKU, Link, Price, Quantity, Value, Cost, Margin, Wanted Stock, Variance, Notes.
- Click a column header to sort items high → low, and click again for low → high. Variants inside an item always stay in their order on Dash.
- Items with variants expand and collapse, as in the mobile app.
- Price, SKU, quantity, Active/Paused and delete come from the storefront contracts (v12 and v11-beta). You push edits to Dash with **Save to Dash**.
- Link, Cost, Wanted Stock and Notes are stored only on your computer, in `~/.local/share/dash-market-inventory/<identity>-<shop>.csv`.
- **Link** sets a row's quantity from another SKU, for example `RED-5 * 2` or `BOX10/10`.
- The top of the window shows Total Inventory Value. Below it are search boxes for item name and SKU.
- Sign in with DashPay ("Sign in with Dash" QR code) or an identity key. You can also view any shop read-only.
- Keys are encrypted with your system keyring. Without a keyring they are kept in memory only.

## Install

**AppImage**

```
chmod +x dash-market-inventory-0.1.1-testnet-x86_64.AppImage
./dash-market-inventory-0.1.1-testnet-x86_64.AppImage
```

If it doesn't start:
- Ubuntu 22.04+ may need `sudo apt install libfuse2`.
- On Ubuntu 24.04 the Chromium sandbox may be blocked by AppArmor. Run it with `--no-sandbox`, or install the .deb.

**Debian / Ubuntu**

```
sudo apt install ./dash-market-inventory-0.1.1-testnet-amd64.deb
```

Download from the Releases page. Testnet only. Saving publishes document updates to Dash Platform testnet and uses Platform credits.
