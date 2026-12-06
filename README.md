# Chronograph Arcade — Encrypted Card Packs

Public distribution repository for encrypted `.cfpx` card packs used by **Chronograph: Before or After?**.

Every `*.cfpx` file inside `packs/` is automatically discovered when the cabinet admin clicks **«Синхронізувати пакети»** and appears as its own selectable pack in the Admin multi-select.

- `packs/ua-beer-craft.cfpx` — encrypted bonus pack (5 cards)
- `packs/dnipro-legends.cfpx` — encrypted bonus pack (5 cards)

### How to add a new pack
1. Create a local JSON file with `{ "packId": "my-pack", "packTitle": "Назва пакета", "cards": [...] }`.
2. Seal it from the main project folder:
   ```bash
   npx tsx scripts/seal-pack.ts ./my-pack.json ../chronograph-packs/packs/my-pack.cfpx "$PACK_SYNC_KEY"
   ```
3. Commit and push the new `.cfpx` file into `packs/` on `main`, then press **«Синхронізувати пакети»** in `/admin`.
