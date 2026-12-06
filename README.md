# Chronograph Arcade — Encrypted Card Packs

Public distribution repository for encrypted `.cfpx` card packs used by **Chronograph: Before or After?**.

- `packs/chronograph.cfpx` — AES-256-GCM sealed pack synchronized automatically by the arcade cabinet Admin panel.
- Raw files are encrypted and cannot be read directly by link without the build-time `PACK_SYNC_KEY`.

To publish an updated pack from the main app repository:
```bash
npx tsx scripts/seal-pack.ts ./my-cards.json ../chronograph-packs/packs/chronograph.cfpx "$PACK_SYNC_KEY"
```
Then commit and push `packs/chronograph.cfpx` to `main`.
