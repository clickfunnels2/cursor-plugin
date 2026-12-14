---
name: clickfunnels-pages
description: >
  Create, read, and update ClickFunnels 2.0 pages programmatically - funnel
  pages, site pages, checkout pages, opt-ins. The page body is authored in PML
  (Page Markup Language); the DSL itself lives in the Page Markup Skill.
version: "1.0"
author: ClickFunnels
tools:
  - http
references:
  - path: https://accounts.myclickfunnels.com/llms.txt
    description: Quick-reference index - product overview, login, funnels, broadcasts, API docs.
  - path: https://accounts.myclickfunnels.com/.well-known/page-markup/skill.md
    description: PML reference - elements, attributes, design system, examples. Read this before authoring any `markup` field.
  - path: https://accounts.myclickfunnels.com/.well-known/blogs/skill.md
    description: Companion API for managing blog posts (also use PML for the body).
  - path: https://accounts.myclickfunnels.com/.well-known/funnels/skill.md
    description: Funnel workflow APIs that wire pages into split tests and conditional splits.
---

# ClickFunnels Pages Skill

The HTTP surface for creating and updating CF2 pages. Internal page content is
authored in **PML (Page Markup Language)** - for the DSL itself (elements,
attributes, design system), see the
[Page Markup Skill](https://accounts.myclickfunnels.com/.well-known/page-markup/skill.md). This document covers the
API surrounding that field: authentication, the page CRUD endpoints, and the
checkout-products attachment shape.

## When to use this skill

- Creating a new funnel or site page from a brief or prompt
- Reading back the current markup of an existing page (`GET ... ?expand[]=markup`)
- Replacing or extending an existing page's content programmatically
- Attaching or removing products from a checkout page
- Building multi-page funnels via the API (one page per call, then compose with the [Funnels Skill](https://accounts.myclickfunnels.com/.well-known/funnels/skill.md))
- Saving live page content and reading it back

## Authentication

Use an API key: an access token made for an OAuth application, sent as a Bearer
token.

A team admin makes the key once. Under Account > Team > Platform Applications
(`/account/teams/{team_id}/platform/applications`), open an application or create
one, then create an access token for it
(`/account/platform/applications/{id}/access_tokens/new`). The form can limit the
key to categories and to workspaces.

```
Authorization: Bearer <access_token>
```

Keep the key secret and reuse it: there is no token request to make. It can be
revoked from the application's page.

Do not use the OAuth password grant (`POST /oauth/token` with
`grant_type=password` and the application's client id and secret) in a new
integration. A new application is refused it with `unauthorized_client`. An
existing integration that uses it should move to an API key.

## Saving live page content

There is currently no separate page publish or publish-status operation in the
public API. `PUT /api/v2/pages/:id` or `PATCH /api/v2/pages/:id` saves supported
page content as live content. Use `GET /api/v2/pages/:id` to read it back;
the page's returned `url` is a computed address, not proof that the public
page is reachable or that cache invalidation has finished.

A ClickFunnels-hosted page outside a funnel is only public when its site is.
Read `status` from `GET /api/v2/workspaces/:workspace_id/site`: on a `draft`
(Coming Soon) site, visitors who are not signed in are sent to the site's
coming-soon page instead of the page, and on a `password_protected` site they
must enter the site password first. Funnel pages serve either way, and so do
external (SDK) pages, which are served from the customer's own host. `status`
is read-only; it is changed in the site settings in ClickFunnels.

The API reference calls these HTTP operations
[`updatePages`](https://developers.myclickfunnels.com/reference/updatepages)
and [`getPages`](https://developers.myclickfunnels.com/reference/getpages).
These names are OpenAPI operation IDs; make the HTTP requests shown below.

For an internal page, send `markup` only when creating a disposable page or
when the person has explicitly approved replacing that page's content. A read
with `expand[]=markup` is lossy and is never a safe way to copy an existing
editor page back into an update. This write is not a saved-draft promotion and
does not promise to delete an older draft blob.

```http
GET /api/v2/pages/63
Authorization: Bearer <access_token>

PUT /api/v2/pages/63
Authorization: Bearer <access_token>
Content-Type: application/json

{"page":{"markup":"<section><row cols=\"1\"><column><headline>Hi</headline></column></row></section>"}}

GET /api/v2/pages/63
Authorization: Bearer <access_token>
```

`PUT` and `PATCH` use the same existing update operation and the `page` JSON
root. The path accepts a numeric `id` or that page's opaque `public_id`; the
response uses a numeric `id`, a string `public_id`, and the normal unwrapped
Page resource. Add `expand[]=markup` only when you need the lossy PML read.
Both reads and writes require access to the workspace and page; restricted
tokens need funnels read or write scope respectively.

The existing 401, 403, 404, 400, and 422 errors retain their English `error`
and nullable `hint` fields; malformed JSON or PML is a 400, while a field for
the wrong page type is a 422.

The hosting model determines what the write does:

- Internal `page`: `markup` replaces the live visual tree. The editor reads
  live content first when present; this does not promote a saved draft.
- `custom_html_page`: `custom_html` replaces the ClickFunnels-hosted HTML body.
  Read it with `GET /api/v2/pages/:id/custom_html` or MCP's `html` action.
- External SDK page: deploy the content on your own host. Updating
  `external_url` changes its ClickFunnels registration, not the hosted body.

Writes request the existing cache invalidation, but the public URL can keep
serving the previous version until that invalidation reaches the edge cache.
Adding your own query parameter (`?cb=123`) does not get past that cache. To
see what a write saved right away, load the page URL with `?preview=true`
appended (`https://example.com/sales?preview=true`): that request skips the
cache and renders the latest saved content. Use it to check your work, not as
the link you give visitors. Read back the resource and check its URL
separately when public delivery matters.

**The visitor URL of a page in a funnel is its step's path, not the page's
`url`.** Creating a page with `funnel` gives the funnel step the path you asked
for and the page itself a suffixed one: the response carries
`"show_page_step": {"current_path": "/ebook-order"}` and
`"url": "https://<domain>/ebook-order--4aa39"`. Give people
`https://<funnel domain>` + `show_page_step.current_path`. The step is served on
the funnel's domain, which can differ from the host in the page's `url`: read
the funnel (`GET /api/v2/funnels/:id`) and, when its `domain_id` is set, use
that domain's `name` (`GET /api/v2/domains/:id`). When the funnel's
`domain_id` is null, the step is on the workspace's default site domain, which
the page's `url` does not reliably show (a shared page, or a page from another
site, keeps its own host): get that domain's id from
`GET /api/v2/workspaces/:workspace_id/url_redirects/availability?current_path=/any-path`
with no `domain_id` (the response's `domain_id`) and read its `name`. The
suffixed `url` (also the
`page.url` in a funnel's `structure` read) shows the page on its own, outside
the funnel: an opt-in form there does not move the visitor on to the next step.
Two exceptions. An external (SDK) page's `show_page_step.current_path` is null:
its visitor link is its own `url`, the external address you registered. And a
page linked into several funnels carries one `show_page_step`, by default the
first one, which may belong to another funnel: read it through
`GET /api/v2/workspaces/:workspace_id/pages?filter[funnel_ids]=<funnel_id>` so
the step shown is the one in your funnel.
There is currently no
atomic release of every page in a funnel. The funnel's `live_mode` is for payment
processing, not page visibility; see the [Funnels Skill](https://accounts.myclickfunnels.com/.well-known/funnels/skill.md#payment-mode-and-page-content).

For MCP, call `describe_category("funnels")` and use `fetch` or `update` on
`page`, `custom_html_page`, or `external_page` with a granted `workspace_id`,
record `id`, and flat `attributes` on updates. The connector supplies the
HTTP `page` root.

## Reading Current Markup

Before editing a page, read its current markup to understand the existing structure:

```
GET /api/v2/pages/:page_id?expand[]=markup
Authorization: Bearer <access_token>
```

Response: **200 OK** (the page resource, with the `markup` field included)
```json
{
  "id": 42,
  "name": "Landing Page",
  "markup": "<section bg=\"#0f172a\" padding=\"100 40\">...</section>"
}
```

Markup serialization is per-page work, so it is opt-in via `expand[]=markup` on
every endpoint (show, list, create, update). Returns an empty string `""` when
the page has no content yet. Always read first when the task is to modify or
extend an existing page rather than replace it.

**This read is lossy.** The serializer only has an equivalent for the elements
documented in the Page Markup Skill. Anything else the ClickFunnels editor
supports is dropped from the string with no error and no placeholder, so what
you get back can be an incomplete picture of the real page. Never treat a
round-tripped read as a safe basis for a rewrite: see
[STOP: get approval before overwriting an existing page](https://accounts.myclickfunnels.com/.well-known/page-markup/skill.md#stop-get-approval-before-overwriting-an-existing-page).

Add `markup_placeholders=true` to the read and each element PML cannot express
comes back as `<unsupported id="..." type="..."/>` in its place. Send the
placeholders back unchanged and a `markup` write keeps those elements exactly
as stored; leave one out and that element is deleted. The elements PML does
write are still rebuilt from your markup, so their settings PML cannot express
are still lost, and the approval rule above still applies. See
[`<unsupported>`](https://accounts.myclickfunnels.com/.well-known/page-markup/skill.md#unsupported-placeholder-for-an-element-pml-cannot-express).

```
GET /api/v2/pages/:page_id?expand[]=markup&markup_placeholders=true
Authorization: Bearer <access_token>
```

## Edit selected page elements with MCP

1. Call `read_action` with `resource: "page"`, `action: "list_elements"`, the workspace ID, and the page ID. Read `data.items` for element IDs, types, `editable_attributes`, and `page_updated_at`. If `data.next_after` is present, pass it as `params.after` to continue with the same filters.
2. In workspaces with page restore enabled, call `take_action` with `resource: "page"` and `action: "update_elements"` using the same workspace and page IDs. In `params`, pass `if_unmodified_since` using the timestamp from the list, and `operations` with an `element_id` and `set` for each edit. A successful batch saves directly to the live page. A button destination change can replace the existing click action.
3. If the update returns 409, list the elements again and review the current page before retrying.
4. To undo a content change, call the page's `versions` read action. Find the version saved for that write, then call `restore_version` with its ID in `params.version_id`.

## Change one element

To fix alt text, a link, a button's label or a heading on an existing page,
change that one element instead of rewriting the page's `markup`. No other
element is touched (the write is refused if one would change), so content PML
cannot express is safe, and no approval for a whole-page rewrite is needed.

```
PATCH /api/v2/pages/:page_id/elements/:element_id
Authorization: Bearer <access_token>
Content-Type: application/json

{"element": {"alt": "Two kangaroos making a green smoothie"}}
```

Response: **200 OK**
```json
{
  "id": "6Z-mGxya-50",
  "type": "Image/V2",
  "dom_class": "id-6Z-mGxya-50",
  "html_id": "hero-photo",
  "parent_id": "6Z-mGxya-47",
  "editable_attributes": {"alt": "Two kangaroos making a green smoothie", "width": "320px", "height": null, "lazy_loading": true},
  "page_id": 63,
  "page_updated_at": "2026-11-19T19:46:35.234Z"
}
```

- `:element_id` is the element's `id` from the element list below, its own
  HTML id (the `id` attribute in the markup) when only one element has it, or
  the `id-...` class the published page puts on it (`dom_class`).
- What each element type takes:

| Element type | Settings |
|---|---|
| `Image/V2`, `Image/V1` | `alt`, `width`, `height`, `lazy_loading` |
| `Button/V1` | `href`, `target`, `aria_label` |
| `Link/V1` | `href`, `target`, `aria_label` |
| `Headline/V1` | `level` (`h1`-`h6`), `text` |
| `Icon/V1` | `aria_label` |

- Send only the settings you change. A setting the element does not take is
  ignored; a request with none it takes, or a value it cannot hold, is a 422
  and nothing is saved.
- `alt` can't contain `{{` or `{%`; quotes are fine.
- `href` must start with `/`, `#`, `?`, `http:`, `https:`, `mailto:`, `tel:`
  or `sms:`. `href` and `aria_label` can't contain `"`, `<`, `>`, `{{` or
  `{%`. On a button that showed or hid elements, or submitted a form, it
  makes it a plain link (that action is cleared).
- `text` replaces a headline's text and its inline formatting with plain text.
  It is shown as typed, liquid included, and can't contain `{% endraw %}`.
- The change goes to the live page, which is also what the editor opens.
  There is no `if_unmodified_since` check: an editor save that finishes after
  you read the page, or while this call runs, can be overwritten by it, and
  someone with the page open in the editor undoes it when they next save.
- A `markup` write gives every element it builds a new id (an element kept
  through an `<unsupported>` placeholder keeps its own), so read ids again
  after one.

### Change several elements at once

```
PATCH /api/v2/pages/:page_id/elements
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "if_unmodified_since": "2026-11-17T19:46:35.234Z",
  "operations": [
    {"element_id": "6Z-mGxya-50", "set": {"alt": "Two kangaroos making a green smoothie"}},
    {"element_id": "cta", "set": {"href": "/contact"}}
  ]
}
```

- All operations are applied, or none. One invalid operation saves nothing and
  the error names it (`operations[1]: ...`). As for one element, a setting an
  element does not take is ignored; an operation with none it takes is invalid.
- `if_unmodified_since` is required: the page's `updated_at` exactly as you read
  it. If the page was saved in the editor or written through the API after
  that (with the exceptions below), the call returns **409** and saves nothing. Read the page again,
  check your changes still apply, and resend with the new `updated_at`. Never
  resend the same batch with a later time just to get past a 409: that would
  overwrite the person's work.
- The response holds `page_updated_at`; use it as the next batch's
  `if_unmodified_since`.
- The guard catches every editor save that finished before your call. An
  editor save landing during the call itself (well under a second) can still
  be overwritten.
- It does not protect the other way. Someone who already has the page open in
  the editor writes back the whole page they loaded when they next save, which
  undoes your batch. Tell the person before changing a page they may have open.
- Only editor saves and API writes move `updated_at`, and not every API write:
  a page update that changes only head code, footer code or custom CSS does
  not. Nor does a change made by the editor's AI chat (an AI edit or a version
  revert). The 409 does not catch these.

### Find the element

```
GET /api/v2/pages/:page_id/elements?type=image
Authorization: Bearer <access_token>
```

Returns every element of the page in document order (content, then popup)
with the same fields as the update response. `parent_id` is the `id` of the
nearest listed element it sits in, and null for a top-level section (of the
page or of its popup), so a non-null `parent_id` always names another element
of the unfiltered list. Elements the
API cannot change (sections, columns, blocks only the editor makes) are listed
with empty `editable_attributes`; parts of an element (its text, list items)
are not listed. `type` is `image`, `button`, `link`, `headline`, `icon` or an
exact editor type (`Paragraph/V1`). Page with `per_page` and `after` (the last
`id` you got), or follow the `Link` header.

## Add a tracking pixel or custom code

**Never use `markup` for this.** Adding a Meta/Facebook pixel, a Google tag, or
any other script or style is what `head_code`, `footer_code` and `custom_css` are
for. They are additive: `append` mode (the default) adds to whatever is already
there and touches nothing else on the page. A `markup` write, by contrast,
replaces the page's entire tree, so using it to inject a pixel means rewriting
every section from scratch and risking the whole page for a one-line change.

```
PATCH /api/v2/pages/:page_id
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "page": {
    "head_code": "<script>!function(f,b,e,v,n,t,s){...}</script>",
    "head_code_mode": "append"
  }
}
```

- `head_code` injects before `</head>` - use this for pixel base code.
- `footer_code` injects before `</body>` - use this for anything that must run
  after the page renders.
- `custom_css` is raw CSS with no `<style>` wrapper.
- Each field takes a matching `*_mode` of `append` (default) or `replace`. Prefer
  `append`. Use `replace` only when you intend to discard the existing code, and
  read the current value first (`?expand[]=head_code`) so you know what you are
  discarding. Send `null` to clear a field.
- Internal pages only. These fields return 422 on external (SDK) pages - on those,
  the pixel belongs in the HTML you host yourself.

If someone asks you to "add a pixel to the page", this section is the whole job.
Do not read the markup, do not rewrite the body, and do not treat a pixel request
as permission to touch the page's content.

## Building a Page

Markup is validated as part of building. There is no separate validate endpoint:
the build call is validate-then-apply atomically, and an invalid markup returns
a 400 response without persisting any state. For the parser error shapes, see
[Page Markup Skill -> Error Reference](https://accounts.myclickfunnels.com/.well-known/page-markup/skill.md#18-error-reference).

### Apply markup to an existing page

**STOP before you send this.** A `markup` write replaces live page content, and
PML covers only a subset of what the ClickFunnels editor can build. If this
page could have been created or edited in the editor, ask the person for
explicit approval first and tell them
editor-only content will not survive. "Update the page" is not that approval.
The full rule, including the cases where you do not need to ask, is in
[STOP: get approval before overwriting an existing page](https://accounts.myclickfunnels.com/.well-known/page-markup/skill.md#stop-get-approval-before-overwriting-an-existing-page).

```
PATCH /api/v2/pages/:page_id
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "page": {
    "markup": "<section bg=\"#0f172a\" padding=\"100 40\">...</section>"
  }
}
```

On success: **200 OK** with the updated page resource. Pass `?expand[]=markup`
to also receive the round-tripped PML in the response.

### Create a new page with markup

Generate and save a random `Idempotency-Key` (such as a UUID) for each intended
native page. If the response is lost, retry the same create attributes with the
same key as the same caller in the same workspace. You get the current page with
`Idempotent-Replayed: true`, including its funnel link when still attached. A replay's
`design_review`, when available, reports findings on the current saved page
without applying fixes again. Use the funnel structure to check the saved step
before adding another page.

```
POST /api/v2/workspaces/:workspace_id/pages
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "page": {
    "name": "Landing Page",
    "markup": "<section bg=\"#0f172a\" padding=\"100 40\">...</section>"
  }
}
```

On success: **201 Created** with the new page resource. The build is transactional
- if the markup is invalid, no page is created and you get a 400 response.

On invalid markup (either endpoint): **400 Bad Request**
```json
{
  "error": "Bad request: Markup is not valid PML: unknown top-level element(s) <bad-tag>. ... (line 3)"
}
```

### Setting a page's path (`current_path`)

`current_path` is the page's **own** path/slug within its site or funnel (e.g.
`"/order"`, `"/middle"`). It is optional on create - omit it and ClickFunnels
derives one.

! **FORBIDDEN - never build a nested `current_path`.** A page's `current_path`
must be its **own standalone path/slug only** - never a parent path (the funnel's
path, a site path, etc.) concatenated with the page's own slug. When a page is a
funnel step, ClickFunnels composes the full, nested public URL automatically from
the funnel/step hierarchy; the caller must **never** guess, prefix, or build that
composed URL itself when setting `current_path`.

Real-world example - funnel path `mangia-mangia-catering`, with a funnel step of
its own:

- **Wrong** (funnel path prefixed onto the step's slug) -> `"current_path": "mangia-mangia-catering/catering"` -> yields the broken nested URL `https://<workspace>.myclickfunnels.com/mangia-mangia-catering/catering`
- **Right** (the funnel step's own standalone path) -> `"current_path": "mangia-mangia-catering"` -> yields the correct URL `https://<workspace>.myclickfunnels.com/mangia-mangia-catering`

### Manage products on a checkout page

A `<checkout/>` element renders the products attached to its show_page_step.
The page-create and page-update endpoints accept a sibling `show_page_step`
block for managing that list.

! **Do not use `funnel.products` or `funnel.product_ids`** - those shapes
were briefly considered during development and are now explicitly rejected
with a 400. The supported field is `show_page_step.product_ids` as a
sibling of (not nested inside) `funnel`.

Attach on create (the page must be linked to a funnel via the `funnel` block):

```
POST /api/v2/workspaces/:workspace_id/pages
{
  "page": {
    "name": "Order",
    "current_path": "/order",
    "funnel": { "funnel_id": "<funnel_public_id>" },
    "show_page_step": {
      "product_ids": ["<product_public_id>", "<product_public_id>"]
    }
  }
}
```

Append on update (the page must already be part of a funnel):

```
PATCH /api/v2/pages/:page_id
{
  "page": {
    "show_page_step": {
      "product_ids": ["<product_public_id>"]
    }
  }
}
```

Both are **additive only** - products listed are appended; duplicates (across
requests or within a single batch) are skipped; nothing is ever removed via
this field. All-or-nothing - if any public ID does not resolve to a workspace
product, the page is not created/updated and a 400 is returned.

#### Order bumps

An **order bump** is an optional add-on offered next to the main products.
Bumps live on the same step as the main products, distinguished by a flag on
the attachment. Attach them with `show_page_step.bumps`, a sibling of
`product_ids` with the same additive, all-or-nothing semantics - one object per
bump, each carrying its own copy:

```
PATCH /api/v2/pages/:page_id
{
  "page": {
    "show_page_step": {
      "product_ids": ["<main_product_public_id>"],
      "bumps": [
        {"product_id": "<bump_product_public_id>", "preheadline": "One-time offer"}
      ]
    }
  }
}
```

The two blocks are **independent** - each affects only the products it names,
and neither is paired with the other by position. Send either, both, or neither:

| Sent | Result |
|------|--------|
| `product_ids` only | Those products attach as main products. Bumps already on the step keep their flag and copy. |
| `bumps` only | Those products attach (or are promoted) as order bumps. Main products already on the step are untouched. |
| Both | Each list is applied on its own terms. Mains are appended first, so they sort ahead of the bumps. |
| 2 in `product_ids`, 1 in `bumps` | Two main products and one bump. No pairing is inferred - the bump is not "the bump for" either main product, and its `preheadline` applies to that one bump only. |
| The same product in both | 400. On a given step a product is one or the other, so nothing is saved. |

- A product **already attached** as a main product is promoted to a bump when
  sent in `bumps` - it keeps its position, variants and prices. This is how an
  existing attachment becomes a bump.
- `product_ids` never demotes a bump back to a main product. To do that,
  detach the product (see below) and re-attach it via `product_ids`.
- `preheadline` is the short line of copy shown above that one bump's offer.
  Sending it for a product that is already a bump replaces that bump's copy,
  so it is also how you edit it; omit it to leave the current copy alone.
- Every `bumps` entry needs a `product_id` (400 otherwise), and the block must
  be an array of objects - an array of bare ids is a 400, not a silent no-op.
- `bumps` is accepted on page create and update, but **not** on
  `POST /api/v2/workspaces/:workspace_id/pages/external` (422) - create the
  external page first, then PATCH it.

To remove products, use the dedicated DELETE:

```
DELETE /api/v2/pages/:page_id/products
Content-Type: application/json

{ "product_ids": ["<product_public_id>", "<product_public_id>"] }
```

Returns **204 No Content** on success. Transactional batch - if any id does
not resolve, or any id is not currently attached to the step, no products are
detached. Detaching is by product id and ignores the bump flag: main products
and order bumps are removed the same way.

The live list of attached products is exposed on every page response under
`show_page_step.products` - read it back to confirm state. Each entry carries
`bump` (true for order bumps) and `bump_preheadline` (the copy sent as that
bump's `preheadline`).

#### Common product errors

| Error | Cause |
|-------|-------|
| 400 "Cannot attach products to a page that isn't part of a funnel." | `show_page_step.product_ids` or `bumps` sent on a standalone page (POST without a `funnel` block, or PATCH on a non-funnel page) |
| 400 "Product(s) cannot be listed in both product_ids and bumps: ..." | The same product was sent as both a main product and an order bump in one request |
| 400 "Every show_page_step.bumps entry requires a product_id." | A `bumps` entry carried only a `preheadline` |
| 400 "show_page_step.bumps must be an array of objects, each with a product_id." | `bumps` was sent as an array of bare product ids, or as something other than an array |
| 400 "show_page_step.bumps has unsupported keys: ..." | A `bumps` entry carried a key other than `product_id` / `preheadline` (a typo like `bump_preheadline`) |
| 400 "Product(s) not found: ..." | One or more public IDs do not resolve to a product in the workspace |
| 400 "`funnel.products` is not supported. Use `show_page_step.product_ids` ..." | Legacy shape - move the array out of the `funnel` block into a sibling `show_page_step` block |
| 400 "product_ids is required" (DELETE) | Empty/missing `product_ids` in the DELETE body |
| 404 "Product(s) not attached to this page: ..." (DELETE) | Resolved product is not currently attached to the step |

## Positioning a page within a funnel

When you attach a page to a funnel via `funnel.funnel_id`, you can control where
the new step lands with a top-level **`sort_order`** (0-based):

- `sort_order: 0` inserts before the first step.
- `sort_order: N` inserts at index N, shifting later steps down by one.
- Omit `sort_order` to append at the end.
- Out-of-bounds values (negative, or greater than the current step count) -> 422.

```
POST /api/v2/workspaces/:workspace_id/pages
{ "page": { "name": "Middle", "current_path": "/middle", "sort_order": 1, "funnel": { "funnel_id": "<funnel_public_id>" } } }
```

On update, `sort_order` repositions the page's existing step (the page must
belong to exactly one step), and `funnel.show_page_step_id` swaps the page onto
an existing step (the previous page is orphaned - kept in the workspace, no
longer attached to any step). When both are sent, the swap wins.

## Crawler access (AI opt-out)

Four independent booleans on every internal and custom HTML page control which
automated visitors may read it. They are returned on every page response and
writable on create and update. On a custom HTML page they are writable on update
only: create the page, then `PATCH` the flags. They act on the page's URL (the
domain's `sitemap.xml` and `robots.txt`), not its body, so they work the same on
HTML you supplied. A funnel step page with `seo_index: true` is listed in its
domain's `sitemap.xml`.

| Field | `true` means | Example user agents |
|---|---|---|
| `seo_index` | traditional search engines may index the page | Google, Bing, DuckDuckGo |
| `block_ai_crawler` | AI companies are **blocked** from training models on the page | GPTBot, ClaudeBot, Google-Extended |
| `block_ai_search` | AI answer engines are **blocked** from indexing and citing it | OAI-SearchBot, PerplexityBot |
| `block_ai_assistant` | AI assistants are **blocked** from opening it on request | ChatGPT-User, Claude-User |

Watch the polarity: `seo_index` is an *allow* flag, the three `block_ai_*`
fields are *block* flags. All four default to `false`, so a page starts out
hidden from search engines but open to all three AI categories. The four flags
are independent - `seo_index` does not gate any of the `block_ai_*` fields, and
each AI category maps to its own set of user agents.

Blocks are enforced through the domain's `robots.txt`, which is the surface AI
crawlers actually honor - meta tags and the sitemap do not apply to them.

```
PATCH /api/v2/pages/:page_id
{ "page": { "block_ai_crawler": true, "block_ai_search": true, "block_ai_assistant": false } }
```

Response (abridged):

```json
{
  "id": 61,
  "public_id": "eldUyN",
  "name": "Great Page",
  "seo_index": false,
  "block_ai_crawler": true,
  "block_ai_search": true,
  "block_ai_assistant": false
}
```

### Opting a whole site out

There is no bulk endpoint. List the workspace's pages and PATCH each one:

```
GET /api/v2/workspaces/:workspace_id/pages
PATCH /api/v2/pages/:page_id   # once per page
```

### Coverage limits

A block is expressed as `Disallow` rules in the domain's `robots.txt`, built
from every path ClickFunnels serves the page at on that domain:

- the page's own URL (its page-level `current_path`),
- its **funnel step paths**, when it is a step in a funnel,
- `/`, when it is the site's home page.

A page that ClickFunnels serves only through another resource's URL (a theme or
template page other than the home page, a blog or course page) contributes **no
rules**. Its preference is stored and reads back correctly, but nothing enforces it.

So do not read a `200` as proof that a page is blocked. To confirm, fetch the
domain's `/robots.txt` and look for the specific path you care about under the
relevant user-agent group. Paths are emitted anchored, as two rules each
(`Disallow: /your-path$` and `Disallow: /your-path?`).

**External (SDK) pages reject these fields with a 422.** A page hosted on your
own domain has no ClickFunnels path for a `Disallow` rule to target, so the
preference could never take effect. Serve `robots.txt` from your own origin
instead.

## External (SDK) Pages

An *external* page is hosted on the customer's own domain; ClickFunnels tracks
and embeds it via the SDK rather than rendering PML. An external page can be
created directly inside a funnel, or **standalone** (registered with an SDK
token but not yet a step in any funnel - see below).

### Create an external page

```
POST /api/v2/workspaces/:workspace_id/pages/external
{
  "page": {
    "name": "Upsell",
    "external_url": "https://acme.example.com/upsell",
    "sort_order": 1,
    "funnel": { "funnel_id": "<funnel_public_id>" }
  }
}
```

- **Required:** `external_url`.
- **Funnel block (optional):** `funnel.funnel_id` (append/insert) or
  `funnel.show_page_step_id` (swap onto an existing step). Omit the whole
  block to create a standalone external page.
- Positioning (with `funnel.funnel_id`): `sort_order` for a 0-based index, or
  `funnel.after_show_page_step_id` to insert right after a specific step - pass
  the `show_page_step_id` you read from [Funnel Structure](https://accounts.myclickfunnels.com/.well-known/funnels/skill.md#funnel-structure).
  Omit both to append. Positioning params without their funnel target are a
  422: `sort_order` and `funnel.after_show_page_step_id` both require
  `funnel.funnel_id`.
- **Rejected** (422): `markup`, `theme_id`, `current_path`, `seo_*`,
  `block_ai_crawler`, `block_ai_search`, `block_ai_assistant`, `head_code`,
  `footer_code`, `custom_css`, `live_data_changes`, `show_page_step.product_ids`.

### Standalone external pages

Creating with only `external_url` (+ optional `name`/`description`) registers
the page and mints its SDK token without placing it in any funnel. A
standalone page:

- serves the SDK for visit tracking (`/init` works as normal);
- cannot take form submissions or checkout yet - those return a
  `page_not_in_funnel` error until the page becomes a funnel step;
- is the way to place an external page inside a **split branch**: create it
  standalone, then pass its id as `branches[].page_id` on a conditional split
  or as the fresh-variant `page_id` on a split test (see
  [Funnels Skill](https://accounts.myclickfunnels.com/.well-known/funnels/skill.md#placing-an-external-sdk-page-in-a-branch)).
  You can also attach it later by swapping it onto an existing step
  (`PATCH /api/v2/pages/:id` with `funnel.show_page_step_id`).

The response carries an `sdk` block:

```json
{ "sdk": { "token": "cfp_...", "external_url": "https://acme.example.com/upsell" } }
```

Paste the token into the page's `<head>` and load the SDK script:

```html
<meta name="cf-page-token" content="cfp_...">
<script src="https://sdk.myclickfunnels.com/sdk.js" defer></script>
```

### Update an external page

`PATCH /api/v2/pages/:id` is unified for internal and external pages. On an
external page only `name`, `description`, `sort_order`,
`funnel.show_page_step_id`, and `external_url` are valid (internal-only fields
like `markup`, `seo_*` and `block_ai_*` return 422). Updating `external_url`
preserves the SDK token - no need to re-paste the meta tag.

## Delete a page

```
DELETE /api/v2/pages/:id
```

`204 No Content` on success. Works for internal and external pages - the page's
funnel steps are torn down first, then the page (and, for external pages, its
SDK registration).

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| 400 "Markup is not valid PML: ..." | Invalid DSL | See [Page Markup Skill -> Error Reference](https://accounts.myclickfunnels.com/.well-known/page-markup/skill.md#18-error-reference) |
| 400 "Markup appears to be truncated: ..." | The `markup` you sent stops mid-construct, so it was cut off before you finished writing it. The page was left untouched. | Re-send the complete document; never send just the missing tail. If you only needed to add a script, use [Add a tracking pixel or custom code](#add-a-tracking-pixel-or-custom-code) instead. |
| 401 "API key missing or invalid" | Missing, revoked, or wrong token | Re-authenticate |
| 404 "Not found" | Page does not exist, or token does not have access | Check page id and authorization |
| 422 "external_url is required for external pages." | Missing `external_url` on `/pages/external` | Provide a valid http(s) URL |
| 422 "sort_order ... is out of bounds" | Position past the funnel's step count | Use a value between 0 and the step count |
| Public URL still shows the old content after a successful write | The edge cache has not been invalidated yet. A query parameter such as `?cb=123` is served from the same cache entry. | Load the URL with `?preview=true` to see the saved content now; the public URL catches up once the cache is invalidated. |
