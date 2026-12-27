# Stefan Gabriel Andrei — Executive portfolio

Use Node.js 24. Run `npm ci`, then `npm run dev`. Open the project path
`/Executive-Career-Website/` on the local server. Run `npm run build` to
generate static files in `dist/` and `npm run preview` to check them.

## Edit content

Each section has a JSON array under `src/data/`. Replace the empty array
with entries in display order. Use this structure for each entry.

```json
[
  {
    "meta": "[Date or category]",
    "title": "[Heading]",
    "body": "[Approved text]",
    "url": "https://example.org/",
    "linkText": "[Link label]"
  }
]
```

Only title and body are required. Use `\n\n` between paragraphs.
For contact links use an approved HTTPS or mailto address.
Keep confidential material out of the repository. Draft previews are public
if uploaded elsewhere, even with noindex enabled.

## Publish

Keep `approved` false in `src/data/site.json` until every entry has been
reviewed and all sample text removed. Set it to true, rebuild and verify
all pages. Empty sections block an approved build. Merge into main.
In GitHub Settings → Pages select GitHub Actions. Under Actions run
**Deploy portfolio** manually on main. Pushes do not deploy.
Update site and base in astro.config.mjs if the owner or repository changes.
