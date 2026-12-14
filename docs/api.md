# Hey Fonts JSON API

A free, read-only JSON API for the Hey Fonts catalog. No key, no sign-up. It returns facts and links, never font files.

- Base URL: `https://www.heyfonts.com/api/`
- `GET` only (plus `HEAD` and `OPTIONS`). CORS is open to every origin, so you can call it from the browser.
- OpenAPI 3.1: [`../openapi.json`](../openapi.json), live at [heyfonts.com/api/openapi.json](https://www.heyfonts.com/api/openapi.json)

## Quick start

```bash
curl "https://www.heyfonts.com/api/fonts?category=script&commercial=1&per_page=3"
```

```js
const r = await fetch('https://www.heyfonts.com/api/fonts?q=retro&sort=popular');
const { total, fonts } = await r.json();
fonts.forEach((f) => console.log(f.name, f.commercial_use ? 'commercial OK' : 'personal use', f.url));
```

## Endpoints

| Endpoint | Returns |
| --- | --- |
| `GET /api/fonts` | Search and filter fonts, paged. |
| `GET /api/fonts/{slug}` | One font: license answer and uses, what's included, similar fonts. |
| `GET /api/filters` | Every filter value, with how many fonts have it. |
| `GET /api/openapi.json` | The OpenAPI description. |

## Search fonts

`GET /api/fonts`. Every parameter is optional and they combine.

| Parameter | Type | Values | Example |
| --- | --- | --- | --- |
| `q` | string | Words in the font or designer name, up to 80 characters. | `brush` |
| `category` | string | `serif`, `sans-serif`, `slab-serif`, `script`, `display`, `handwritten` | `script` |
| `commercial` | `1` | Only fonts whose license allows commercial use. | `1` |
| `license` | string | `ofl`, `apache`, `public-domain`, `creative-commons`, `creative-commons-nc`, `free-commercial`, `personal-only` | `ofl` |
| `language` | string | `cyrillic`, `czech`, `dutch`, `french`, `german`, `greek`, `hungarian`, `italian`, `polish`, `portuguese`, `romanian`, `russian`, `spanish`, `swedish`, `turkish`, `ukrainian`, `vietnamese` | `vietnamese` |
| `feature` | string | `swashes`, `ligatures`, `stylistic-sets`, `variable`, `color`, `monospace` | `swashes` |
| `sort` | string | `newest` (default), `popular` (the 100 most downloaded of all time), `trending` (the 100 most downloaded in the last 7 days) | `popular` |
| `page` | integer | Page number, from 1. | `2` |
| `per_page` | integer | Results per page, 1–50 (default 24). | `12` |

```
GET https://www.heyfonts.com/api/fonts?q=brush&per_page=1
```

```json
{
  "total": 349,
  "page": 1,
  "per_page": 1,
  "next": "https://www.heyfonts.com/api/fonts?q=brush&per_page=1&page=2",
  "prev": null,
  "fonts": [
    {
      "slug": "dark-brush-dark-brush-regular-font",
      "name": "Dark Brush",
      "category": "script",
      "designer": "Bangkit Tri Setiadi",
      "commercial_use": false,
      "license": "Personal use only",
      "published": "2026-12-09",
      "downloads": 4,
      "url": "https://www.heyfonts.com/script/dark-brush-dark-brush-regular-font/",
      "download_page": "https://www.heyfonts.com/download/dark-brush-dark-brush-regular-font",
      "preview_image": "https://www.heyfonts.com/icons/dark-brush.webp",
      "api": "https://www.heyfonts.com/api/fonts/dark-brush-dark-brush-regular-font"
    }
  ]
}
```

Follow `next` until it's `null` to page through results. `commercial_use` is `true`, `false` or `null` (the download doesn't say).

## One font

`GET /api/fonts/{slug}`, with the slug from search results or the font page's address.

```
GET https://www.heyfonts.com/api/fonts/zayttan-font
```

```json
{
  "slug": "zayttan-font",
  "name": "Zayttan",
  "summary": "Zayttan is a script font by Glorytype, with 4 styles. It has 256 characters and covers 231 languages. …",
  "url": "https://www.heyfonts.com/script/zayttan-font/",
  "download_page": "https://www.heyfonts.com/download/zayttan-font",
  "markdown": "https://www.heyfonts.com/script/zayttan-font/index.md",
  "category": { "slug": "script", "label": "Script", "url": "…" },
  "designer": { "name": "Glorytype", "url": "…" },
  "license": {
    "commercial_use": false,
    "answer": "Not with this download: it's free for personal use only.",
    "name": "Personal use only",
    "uses": [
      { "use": "Personal projects (invitations, school, home)", "answer": "allowed", "note": null },
      { "use": "Logo or brand identity", "answer": "not_allowed", "note": "Ask the designer for a commercial license" }
    ],
    "details": "https://www.heyfonts.com/license/personal-only/",
    "disclaimer": "Read from the files in the download. A summary, not legal advice: …"
  },
  "published": "…",
  "downloads": 850,
  "file": { },
  "includes": { },
  "description": "…",
  "similar": [ ],
  "similar_commercial_ok": [ ]
}
```

Each entry in `license.uses` answers `allowed`, `not_allowed` or `ask_the_designer`. `includes` lists styles, formats, characters, languages and OpenType features found in the font files.

## Filters

`GET /api/filters` returns every filter value above with its font count, for building menus.

## Errors and limits

Errors use the HTTP status and a JSON body:

```json
{ "error": { "code": "bad_filter", "message": "Unknown category.", "allowed": ["serif", "sans-serif", "…"] }, "docs": "…" }
```

| Status | Code | When |
| --- | --- | --- |
| 400 | `bad_filter` | A filter value isn't allowed; `allowed` lists the good ones. |
| 404 | `not_found` | No live font with that slug. |
| 405 | `method_not_allowed` | Anything but GET, HEAD or OPTIONS. |
| 429 | `rate_limited` | More than 60 requests in a minute. Wait for `Retry-After` (60 seconds). |

Up to **60 requests a minute** per client. Responses may be cached for 5 minutes; cache them on your side too.

## Markdown and llms.txt

Every page on heyfonts.com has a Markdown version for agents:

- Add `index.md` to the page's address: `https://www.heyfonts.com/script/zayttan-font/index.md`
- Or send `Accept: text/markdown` with the normal address.

[`/llms.txt`](https://www.heyfonts.com/llms.txt) describes the whole site for language models.
