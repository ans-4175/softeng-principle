# Client engineering

`interaction-design` decides what the screen should do. This file decides what the code behind it must get right: where state lives, how data arrives, what happens when it fails, and why the page takes twelve seconds.

## Where state lives

| Kind of state | Home | Failure mode when it lives in the wrong place |
|---|---|---|
| **Server state** (orders, users, anything the database owns) | A query cache keyed by resource | Copied into component state, goes stale, two copies disagree |
| **URL state** (filters, tabs, pagination, search) | The URL | Back button loses the view, links can't be shared, refresh resets |
| **Client state** (open/closed, draft input, selection) | Component or a small store | Global store becomes the dumping ground for everything |
| **Derived state** | Computed on render | Duplicated copy drifts, "why is the total wrong" |

Rules: one owner per piece of state. If two places hold the same data, they will disagree (Gall: single source of truth; hard-won by every app that tried otherwise). Do not copy props into state unless the state genuinely diverges.

## Fetching data

- Model four outcomes, always: **loading**, **empty**, **error**, **partial**. A spinner that never resolves is an error state nobody wrote.
- Avoid request waterfalls: fetch independent resources in parallel, not a parent's data then a child's data then a grandchild's.
- Guard against races: abort or ignore responses from superseded requests, otherwise a fast old request overwrites a slow new one.
- Cache with an owner and an invalidation rule. "Refetch everything on focus" is a workaround, not a policy (`patterns.md` caching).
- Optimistic updates need a rollback path and a visible failure; otherwise the UI lies and the user finds out by refreshing.
- Never trust the response shape you assumed. Validate at the boundary; a changed API field becomes a blank screen, not a bug report.

## Forms

- Validate on the client for speed, **again on the server for truth**. Client validation is a UX feature, not a security control.
- Protect against double submit: disable while pending, plus an idempotency key on the server for money or one-time actions (`patterns.md` idempotency).
- Preserve input on failure. A form that clears itself after a server error teaches users to hate the product.
- Show errors where the fix is: next to the field, not in a toast that disappears, not only at the top of the page.
- Multi-step flows: save progress, allow going back without losing data, and never lose the final submit.

## Rendering and safety

- **XSS:** never inject user or third-party content as HTML. If you must (`dangerouslySetInnerHTML`, `v-html`, `innerHTML`), sanitise it, and treat markdown, filenames and error messages as untrusted too.
- URL parameters and hash fragments are user input: parse them, validate them, don't interpolate them into queries or routes.
- Server-side rendering needs matching client output, or hydration errors and flicker; anything time-, locale- or `window`-dependent runs after mount.
- **Auth in the browser is UX, never security.** Route guards hide screens; the server still has to authorise every request (`security.md`). A hidden admin button is not a permission check.
- Store tokens the boring way: `httpOnly` cookie preferred over `localStorage`; handle expiry, refresh and logout on every tab.
- Anything shipped to the client is public: API keys, feature flags you meant to keep secret, internal URLs, comments.

## Errors and observability

- One error boundary per route/section so a broken widget doesn't blank the app.
- Report errors with a correlation id the user can quote, and the release version. Client logs without a version cannot be debugged.
- Never swallow: `catch {}` around a fetch is how "it silently did nothing" gets shipped (`ai-code.md`).
- Show the user what to do next, not the internal error code. Ship the raw detail to the logs.

## Performance

- Measure with real metrics (LCP, INP, CLS) instead of guessing, then fix the largest contributor. See the `web-perf` style audit: render-blocking resources, dependency chains, caching headers.
- Images: correct dimensions, modern format, lazy below the fold, no 4 MB hero.
- Ship less JavaScript first: code splitting per route, no 900 KB library for one date picker, no client-side filtering of 5 000 rows.
- Long lists: virtualise beyond a few hundred rows, or paginate.
- Keep the main thread free: heavy computation off the render path, debounce input, don't re-render the tree on every keystroke.
- Waterfalls are the usual cause of "12 seconds": API → API → API in sequence, each with its own spinner.

## Edge cases worth a minute each

- First load vs. repeat load (empty cache, expired session, offline).
- Slow network and partial failure: three parallel requests, one fails.
- Session expiry mid-form; two tabs editing the same record.
- Locale, timezone, currency formatting (`Intl`, not string concatenation).
- Very long text, very short text, zero results, 10 000 results.
- Keyboard-only use and focus order after a modal opens or closes (`interaction-design`).

## Misuse to avoid

- A global state library for three screens; a state library for form state.
- `useEffect`/watcher to compute derived data instead of computing it during render.
- Duplicating the server's business rules in the client and calling it "shared logic" (it drifts; keep the rule on the server, mirror only the message).
- Client-side authorisation presented as security.
- Fetching everything on mount in a provider, then every screen filtering the big array.
- Blanket `try/catch` returning `[]` so the UI "works" — a silent failure that outlives the fix.
