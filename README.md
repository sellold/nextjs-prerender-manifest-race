# Repro: dev server corrupts `prerender-manifest.json` → every route 500s

Next.js **16.2.12**, App Router, Turbopack (default).

## Run

```bash
npm install
npm run dev          # port 5177
```

Then hit the routes **concurrently** (this is what matters — it forces the race):

```bash
for loc in en es fr; do
  for p in "" /about /pricing /docs /blog /contact /terms /privacy /support /login /signup /dashboard; do
    curl -s -o /dev/null -w "%{http_code} /$loc$p\n" "http://localhost:5177/$loc$p" &
  done
done; wait
```

## Expected

All 200.

## Actual

500s, and the server log shows the same error for every page:

```
SyntaxError: Unexpected non-whitespace character after JSON at position 1448 (line 1 column 1449)
    at JSON.parse (<anonymous>)
```

`.next/dev/prerender-manifest.json` is now permanently corrupt — a complete JSON
document followed by the tail of a previous, longer version:

```
length 1482, JSON.parse fails at 1448
1400..1448 (valid JSON ends):  ...999cdb54c993fc61f7264e33c7a08818235e7a9ed716a"}}
1448..1482 (orphaned tail):       61f7264e33c7a08818235e7a9ed716a"}}
```

Polling the file every 50ms during the run shows both failure modes:

```
size=354  VALID
size=620  VALID
size=1034 VALID
size=0    CORRUPT   <- transient: torn read, readers get 0 bytes
size=1482 CORRUPT@1448  <- persistent: shorter write over longer, no truncate
```

Only `rm -rf .next` clears it, and only for one run.

## The trigger

`app/[locale]/layout.jsx` exports a `generateStaticParams` returning **more than
zero** params. That makes the dev server run an unsynchronized read-modify-write
on the manifest (`next-dev-server.js:638-668`) once per route, concurrently.

## Confirming the cause

Return `[]` from `generateStaticParams` in development:

```js
export function generateStaticParams() {
  if (process.env.NODE_ENV === 'development') return []
  return LOCALES.map((locale) => ({ locale }))
}
```

The guard at `next-dev-server.js:635` requires `prerenderedRoutes.length > 0` for
app paths, so the read-modify-write never runs. Same repro, same machine:

| | without | with |
|---|---|---|
| HTTP | 500s | 36/36 → 200 |
| manifest | `size=0`, then `1482 CORRUPT@1448` | `354 VALID`, never rewritten |
| `JSON.parse` failures | many | 0 |
