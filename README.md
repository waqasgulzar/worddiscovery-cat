# Word Discovery Content Catalog

Remote content delivery and sync repository for **Word Discovery** (`https://github.com/waqasgulzar/worddiscovery-cat`).

## Structure

```text
worddiscovery-cat/
├── index.html          # Web dashboard preview
├── version.json        # Manifest with current catalog version & level count
└── v1/
    └── pack.json       # Validated JSON pack containing all 17 levels, 5 chapters & recipes
```

## How Sync Works

1. The Android mobile app starts up with built-in SQLite data seeded directly from C# code.
2. When the app checks for new levels, it fetches `v1/pack.json` via GitHub Pages or raw GitHub CDN.
3. If `pack.schemaVersion` > current local version, SQLite updates automatically without requiring an app store update.
