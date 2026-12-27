# Lean Local

Prototype for small coffee cafés: stock, waste, rush board, checklists, weekly report, and a waiting page for guests.

| Page | Address |
|---|---|
| Café app | `/` |
| Guest waiting animation | `/cup/` |
| Printable table QR card | `/qr/` |

## Publish (GitHub + Vercel)

1. Unzip. On github.com create a new repository, choose "uploading an existing file", and drag in everything **inside** the `lean-local-site` folder. Commit.
2. On vercel.com: Add New > Project > import that repository.
3. Framework preset: **Other**. No build command, no output directory. Deploy.
4. Open `your-address.vercel.app/qr/` and print the card.

## Limits

- Data is stored only in the browser of the device that enters it. No login, no sync between phones. Clearing browser data deletes it, so download the CSV regularly.
- The guest page is an animation. It is not linked to real orders.
- Drink recipes, prices and shot counts are examples to confirm with the café.
- Libraries included: three.js (MIT) and qrcode-generator by Kazuhiko Arase (MIT).
