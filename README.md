# msw-glossary

Community glossary repository for [msw-translation](https://github.com/dodooodo/msw-translation).

Glossaries are imported directly from this repo via the **☁ Community Glossaries** button in the app.

## Structure

```
index.json                              ← app fetches this to list available glossaries
glossaries/
  maplestory-worlds/
    kr-zh-hant.json                     ← MapleStory Worlds general terms
```

## Glossary format

Each file follows the app's native format — multi-language entries with all supported languages:

```json
{
  "version": 1,
  "entries": [
    {
      "terms": {
        "Korean": "듀얼 보우건",
        "Traditional Chinese": "雙弩槍",
        "Simplified Chinese": "双弩枪",
        "Japanese": "デュアルボウガン",
        "English": "Dual Bowgun"
      },
      "match_mode": "exact",
      "notes": ""
    }
  ]
}
```

Fields not known can be omitted from `terms` — the app uses whatever languages are present.

## Contributing

- **Quick share** — export your glossary from the app (↓ 匯出), paste the raw URL in Discord/Reddit
- **Add to this repo** — open a PR adding your file under `glossaries/<game-name>/` and update `index.json`

## License

[MIT](https://github.com/dodooodo/msw-translation/blob/main/LICENSE) © 2026 dodooodo
