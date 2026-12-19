# Output fields of the Musement Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `id` | string | Review ID | **personal** |
| `date` | string | Review Date | `2026-11-03 00:00:00` |
| `rating` | number | Rating | `9.1` |
| `reviewerAge` | number | Reviewer Age | **personal** |
| `reviewerCountry` | string | Reviewer Country | `Spain` |
| `reviewerNickName` | string | Reviewer Nickname | **personal** |
| `locale` | string | Locale | `es-ES` |
| `travelerType` | string | Traveler Type | `AS-A-COUPLE` |
| `comment` | string | Comment | `Me gusto todo...es impresionante...aunque un poco caro` |
