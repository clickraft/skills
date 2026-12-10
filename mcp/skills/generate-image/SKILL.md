---
version: 0.10.0
name: generate-image
description: |
  Generate a single image with Clickraft. Calls `generate_create` with an
  AI model slug (e.g. nano-banana-3) and a text prompt, checks the result's preview
  and shows it in the generation widget.

  Use when: "generate an image", "create an image", "render an image", "make an
  image", "make a picture", "produce a hero image", "generate a product photo",
  "render with my brand model", "image from this prompt", "make me a graphic",
  "transparent PNG", "upscale this to 8K", "edit only this area" (mask), "make an SVG",
  "split this image into layers".

  NOT for: a finished product photoshoot or set (use `product-photoshoot`), a named
  product look like "hero shot" or "flatlay" (use `product-image-presets`), video
  (use `product-video-presets`, `ugc-video` or `ad-multiplier`), thumbnails (use
  `thumbnail-generation`), character sheets (use `character-sheet`).

  Chain with: any skill above. A finished result URL is a valid
  `referenceImages` entry or `startFrame` for the next call.
---

# Generate an image with Clickraft

## Quick start

```
generate_create({ modelSlug: "nano-banana-3", aspectRatio: "1:1",
  prompt: "<user's prompt in English>", requestId: "<unique id>" })
```

`generate_create` waits up to `timeoutSeconds` (default 25) and returns the job. If it is
still `queued` or `processing`, call `generate_wait({ jobId, timeoutSeconds: 60 })`. When
that time runs out it returns the job still running, which is not an error: call
`generate_wait` again with the same `jobId`. A job can sit in the queue for several
minutes before it starts. Never create the job a second time.

A finished image comes with a small preview. **Look at it before you reply** — check it
matches the request (subject, text, composition). The preview is small, so never claim
fine detail such as small text is verified from it. The result renders in the generation
widget and updates live: don't paste its URL or re-display it unless the user asks.

## UX rules

1. Be concise. No raw IDs, no JSON dumps. The widget shows the image; add a
   one-line summary of what you see in the image.
2. Detect the user's language and reply in it. The prompt sent to `generate_create`
   stays English whatever the user's language: translate the intent
   (style, composition, scene, mood, lighting) to English before submitting. Text that
   must appear in the image stays verbatim. Field values such as slugs and ratios stay English.
3. Don't batch-ask. Pick the default for the user's modality and submit. Ask one thing only if a required field is genuinely missing.
4. Don't pre-estimate cost or downgrade models silently — see "Cost handling".
5. Polling is silent: `generate_wait` calls run with no status narration.

## When to ask

Default: act with sensible defaults.

Ask one labeled-options question ONLY when:

- Modality is ambiguous (image vs video vs audio).
- Family resolves to ≥3 slugs with materially different quality/cost — surface the top 2.
- A required input is genuinely missing (no prompt, no reference image on "edit this").

Never ask about aspect ratio, resolution, or duration — default and submit. The user re-runs with overrides if needed.

## Model selection

Static catalog. Pick by intent. Pass the chosen slug as `modelSlug` to
`generate_create`.

- **`nano-banana-3`**: the default, Google's newest image model. Use it for ordinary
  generation, photoreal scenes, a trained identity (`brandModels`) and characters kept
  consistent across images. It takes up to 14 references (10 object + 4 character), and
  it and `nano-banana-2` are the only ones with extreme ratios (1:4, 1:8, 4:1, 8:1).
  Default resolution is 1K at the `medium` thinking level (about 149 credits); pass
  `resolution: "2K"` only when the user wants a larger file. It also does what no other
  model here does: a **transparent background** (PNG with alpha, up to 4K), an **8K**
  render, a **hard-mask edit** (change only the white area of a mask), **web search**
  grounding for a real product, place or current event, and a **thinking level** for a
  complex, many-part prompt. Its options are in "Nano Banana 3 options" below. It is
  also the platform default (`isDefault` in `models_list`).
- **`nano-banana-2`**: the previous default. It is faster (about 6 s per image against
  about 25 s) and takes the same references and ratios, up to 4K, but none of the
  `nano-banana-3` extras. Use it only when the user names it or asks for the quickest
  result.
- **`nano-banana-3-upscale`**: enlarges ONE existing image to 2K, 4K or 8K without
  changing it, keeping its aspect ratio. No prompt is needed. Use it as a finishing step
  when the user wants a bigger file, print or "8K" of an image they already have or just
  made. It enlarges at most 4× per edge, so 8K needs a 2K or larger source. See
  "Upscale an image".
- **`nano-banana-3-svg`**: an SVG file plus a PNG preview, when the user asks for an SVG
  or an image whose text must stay editable (a poster, a social card, a logo lockup to
  tweak in a design tool). The headline and body text come out as live `<text>`; the
  imagery is embedded raster, not traced vector paths, so don't promise a scalable vector
  illustration. See "SVG output".
- **`nano-banana-3-layers`**: splits ONE existing image into a background and transparent
  layers, when the user wants to move, swap or restyle parts of an image separately. See
  "Split an image into layers".
- **`gpt-image-2.6-sunburst`** with `quality: "high"`: for precise edits of a supplied
  image, and compositions where a reference must be kept faithful (up to 8
  `referenceImages`). It is cheaper (about 106 credits at 1:1), but for photoreal scenes
  `nano-banana-3` stays the pick. It takes no `resolution`: the
  size comes from the ratio (16:9 → 2048×1152).
- **`nano-banana-pro`** at `resolution: "2K"`: for finished commercial product images
  where label and material fidelity matter, or when the user asks for "best",
  "professional" or "Pro". It costs about 3× the default, so don't pick it for a draft.
  For a full product set, use the `product-photoshoot` skill, which locks this model.
- **`gpt-image-2`**: when the image must carry exact text (headlines, posters, labels,
  quoted strings) and there is no reference image. When a reference must be kept
  faithful, use `gpt-image-2.6-sunburst` instead.
- **`gpt-image-2.6-flare`**: the fast GPT Image 2.6 variant (about 12 s per image against
  about 35 s for Sunburst), for quick iteration. It costs the same as Sunburst at every
  quality, so it saves time, not credits.

When two could apply: an SVG or editable text in a file → `nano-banana-3-svg`; one image
split into parts → `nano-banana-3-layers`; transparent background, 8K, a mask, or web
search → `nano-banana-3`; a bigger copy of an existing image → `nano-banana-3-upscale`; exact
text with no reference → `gpt-image-2`; editing a supplied image or keeping a reference
faithful → `gpt-image-2.6-sunburst`; otherwise → `nano-banana-3`. Constraints change, so before
setting a ratio, resolution or quality, check that model's constraints with
`models_list({ slug })`.

When the user names a model explicitly, use that slug — skip the decisions
above. Pass any slug the user names directly to the tool; the server validates
it.

## Intent to aspect ratio

Resolve the aspect ratio from the user's intent. Default to the listed
value. Do NOT ask the user about aspect ratio if intent is clear from the
listed keywords.

| Intent keywords | Aspect ratio |
|---|---|
| story, Instagram story, vertical, reel cover | 9:16 |
| Instagram post, square, social square | 1:1 |
| hero, banner, website header, landing page, email header | 16:9 |
| Pinterest, pin, vertical pin | 2:3 |
| portrait | 3:4 |
| landscape, widescreen | 4:3 |

Override rules:
- If the user names an aspect ratio or dimensions explicitly (e.g. "1024x1536",
  "9:16", "vertical 2:3"), use that. Skip the table.
- If the intent doesn't match any listed keyword, use `1:1` without asking. The user
  re-runs with another ratio if they want one.

Pass the chosen aspect ratio as `aspectRatio: "W:H"` to `generate_create`.

## Brand model context

A brand model is a trained identity -- a person's face, body, or style -- saved
in the user's Clickraft account. It is distinct from `modelSlug`, which
selects the generation engine (e.g. `nano-banana-3`). Brand models inject a
consistent identity into the generated image so the same person appears across
multiple outputs.

Field: `brandModels: [{ id }]`, or `[{ id, imageType: "<pose>" }]` for a pose. Up to 3
per call.

**Pass only the `id` by default.** The server then uses the model's primary image.

Pose names are `front`, `3/4-right`, `right`, `left`, `3/4-left`, `back`,
`face-closeup`, `hands` and `approved`. A pose works only if that particular brand model
has an image of that angle stored, and many have none. Shared system models
(`source: "system"`) reject every pose. No tool lists a model's poses. So:

- Add a pose only when the user asks for an angle.
- Check it first with the free `generate_estimate` and the same fields.
- If you get `BRAND_MODEL_POSE_NOT_FOUND`, drop the pose and use only the `id`.

Each brand model can appear only once per call ("Duplicate brand model ID").

Discovery -- resolve a named brand model to its UUID:

Call `brand_model_list()` and read `brandModels[].id` and `brandModels[].name`.

When to ask: the user says "my model", "use my face", or names a brand model by
name but not UUID. List brand models and ask which one. The user's own models
(`source: "user"`) come before shared system ones. Names can repeat, so on a clash show
each candidate's `thumbnailUrl` (it can be null) rather than the name alone.

When to act: the user provides a UUID directly, or only one brand model exists
in the account (use it without asking).

When to skip: generic prompts with no identity reference ("a cat on a roof")
don't need a brand model.

```
generate_create({ modelSlug: "nano-banana-3",
  brandModels: [{ id: "8f3a1b2c-..." }],
  prompt: "portrait in a coffee shop, warm lighting", requestId: "<unique id>" })
```

## Product context

A product is a catalog item with reference images (e.g. a shoe, a bottle, a
handbag) stored in the user's Clickraft account. The server uses the reference
images to render the product faithfully in the output.

Field: `products: [{ id }]` or `[{ id, imageId }]`. The server enforces a per-model cap
on how many products a single call accepts.

Discovery -- search the product catalog:

Call `product_list({ search: "red sneaker" })` and read `items[].id`, `items[].title`
and `items[].images[]` (`id`, `url`, `isPrimary`).

When to ask: the user references a product by name ("the red sneaker",
"my latest shoe") but hasn't provided a UUID. Search the catalog and confirm. Catalogs
often hold two products with the same title, and then the title can't tell them apart:
show each candidate's primary image, or pick the one whose image matches what the user
showed.

Each product entry contributes one image: the given `imageId`, otherwise the primary image.

When to act: the user provides a UUID directly, or the search returns exactly
one match.

When to skip: no product is mentioned in the prompt.

```
generate_create({ modelSlug: "nano-banana-3",
  products: [{ id: "a1b2c3d4-..." }],
  prompt: "product on a marble countertop, soft studio lighting", requestId: "<unique id>" })
```

## Reference image context

Use `referenceImages` when the user supplies an arbitrary visual reference
that is not a trained brand model or a catalog product -- mood boards, style
references, composition guides, or user-uploaded photos.

Field: `referenceImages: [url, …]`, up to 14 per call; each model has its own cap
(`nano-banana-3`: 14, `gpt-image-2.6-sunburst`: 8), checked before any charge. Only
http(s) URLs work: publicly accessible links, earlier result URLs, or uploaded files.

For a file the user attached or has on their device, call
`upload_widget({ accept: "image", maxFiles, label })` as the only tool in that turn, then
wait for the user's next message, which lists the uploaded URLs. If you already hold the
image bytes, `upload({ contentBase64, filename })` returns a URL instead. Never ask the
user for base64.

Whatever the field order, the server sends images to the model in this order:
brand-model images, then `referenceImages` (in array order), then product images.
Write the prompt to match that order ("the person in the first image, the product in the
last"). The model's reference cap covers all three together; going over it fails with
`REFERENCE_LIMIT_EXCEEDED` and nothing is dropped silently.

How it differs from the other fields:
- `brandModels` -- for trained identities (faces, personas). The server
  knows the identity and can render it from any pose.
- `products` -- for catalog items with curated reference images managed in the
  Clickraft account.
- `referenceImages` -- for everything else: arbitrary URLs, uploaded files, or
  images the user just pasted or uploaded.

```
generate_create({ modelSlug: "nano-banana-3",
  referenceImages: ["<uploaded mood-board URL>", "https://example.com/style-ref.jpg"],
  prompt: "fashion editorial, same color palette as references", requestId: "<unique id>" })
```

## Combined: brand model with product

The most common advanced workflow: a brand model wearing or holding a product.
Both fields in a single call.

The fields handle identity and product; the prompt handles composition. Keep the
prompt focused on scene, pose, and lighting rather than re-describing who or
what -- the fields already carry that context.

Describe the angle in the prompt ("three-quarter view, garment fully visible"). Add a
pose (`imageType`) only after checking it exists (see "Brand model context").

```
generate_create({ modelSlug: "nano-banana-3",
  brandModels: [{ id: "8f3a1b2c-..." }],
  products: [{ id: "a1b2c3d4-..." }],
  prompt: "walking down a city street at golden hour, wearing the product",
  requestId: "<unique id>" })
```

## Nano Banana 3 options

These fields work on `nano-banana-3` only (the upscale takes none of them). Leave each
one out unless the request needs it; the defaults are the usual pick.

| Field | Values | When |
|---|---|---|
| `thinkingLevel` | `minimal`, `medium` (default), `high` | `high` for a complex prompt with many parts, exact layouts or several references that must all be honored. It is slower (minutes at 8K) and costs more. `minimal` for fast, cheap drafts. |
| `webSearch` | `true` / `false` (default off) | The image must show something real the model may not know well: a specific product, a building or place, a current event. The model looks it up on Google web and image search first. It costs extra credits. Not for an invented scene. |
| `background` | `auto` (default), `transparent` | `transparent` returns a PNG with an alpha channel: cutouts, stickers, logos, assets to place on a website or another image. Only at 4K or below. |
| `resolution` | `1K` (default), `2K`, `4K`, `8K` | `8K` only when the user asks for 8K, print or a very large file. 8K takes longer and costs much more. |
| `maskImage` | a PNG | A hard-mask edit; see "Edit only part of an image". |

Images go out one per call: for several, submit separate jobs.

A prompt that uses web search names the real thing plainly ("the Eiffel Tower at
night", "the <exact product name> in its retail box"). Web search does not lift the
likeness rule: never use it to render a real person's face.

### Transparent assets

For a cutout, sticker, icon or logo the user will place on something else:

```
generate_create({ modelSlug: "nano-banana-3", background: "transparent",
  resolution: "2K", aspectRatio: "1:1",
  prompt: "<subject>, isolated on a fully transparent background, no backdrop, no floor, no cast shadow, clean edges",
  requestId: "<unique id>" })
```

To cut out something from a photo (the user's product, a logo), pass that photo as the
first reference and write "the <subject> from the reference image, exactly as it is,
isolated on a fully transparent background". Never set `8K` with `transparent`: the
server refuses it before any charge. Don't send a transparent asset to the upscale
either (it has no transparent option): render it at the size the user needs, up to 4K.
The preview may show transparent areas as black, white or a checker pattern;
that is the alpha channel, not a defect.

### Edit only part of an image (mask)

A hard-mask edit changes only the white area of a mask and keeps everything under black
exactly as it was. Use it for "change only the sky", "replace the shirt", "remove the
object on the left" when the rest must not move at all.

- The mask is a black-and-white PNG the same size as the image to edit: white = change,
  black = keep.
  The user supplies it: collect it with `upload_widget` like any image.
- The image to edit is the FIRST reference image. Further reference images (for example
  the new object to put in) may follow it.
- The image to edit is still the first `referenceImages` entry; a brand model may be
  added and is placed after your images. A mask with a brand model but no reference
  image of your own is refused before any charge.
- The prompt describes only what goes into the white area ("a warm sunset sky with
  scattered pink clouds").
- Set the aspect ratio to the image's own (the nearest supported one), not from "Intent
  to aspect ratio": the ratio is sent to the model, and a wrong one reframes the image.

```
generate_create({ modelSlug: "nano-banana-3",
  referenceImages: ["<URL of the image to edit>"], maskImage: "<URL of the PNG mask>",
  aspectRatio: "3:2",
  prompt: "Replace the sky with a warm sunset with scattered pink clouds",
  requestId: "<unique id>" })
```

`maskImage` must be an http(s) URL, and it needs a `referenceImages` entry to edit.

No mask, but the user wants a small change? Use a normal edit instead (the image as a
reference, `gpt-image-2.6-sunburst`). Ask for a mask only when the rest of the image must
stay untouched pixel for pixel.

### Upscale an image

`nano-banana-3-upscale` takes exactly one image and returns it at 2K, 4K or 8K with the
same content and aspect ratio. Give it no prompt, no aspect ratio, no brand model and no
product: the one image is all it takes.

It enlarges an image at most 4× per edge, so the source size decides the highest target:

| Target | Smallest source | In practice |
|---|---|---|
| `8K` | about 2.1 MP (1360×1700 passes, 1120×1400 does not) | a 2K or larger render |
| `4K` | about 0.5 MP | any 1K image |
| `2K` | about 0.13 MP | almost any image |

A 1K image (the `nano-banana-3` default) goes to 4K at most. When the user wants 8K of
something not yet made, render it at 2K or larger first, then upscale. A source too small
for the target is refused before the model runs and the credits are refunded: pick the
next size down and say so in one line.

```
generate_create({ modelSlug: "nano-banana-3-upscale",
  referenceImages: ["<resultUrl of a 2K+ image, or an uploaded URL>"], resolution: "8K",
  requestId: "<unique id>" })
```

Upscale the image the user picked, not every draft. 8K jobs can take several minutes, so
expect several waits on the same job.

### SVG output

`nano-banana-3-svg` returns two files from one call: the SVG and a PNG preview. The
SVG keeps headline and body text as live, editable `<text>`; photos and detailed imagery
inside it are embedded raster (PNG or JPEG), not traced paths. Tell the user that when
they expect a pure vector file.

- Prompt required. At most ONE reference image (an image to rebuild as an SVG).
- `resolution: "1K"` (default) or `2K`, any `nano-banana-3` ratio, and `thinkingLevel`.
  No mask, no web search, no transparent background, one image per call.
- Price per call: 1K minimal / medium / high about 360 / 410 / 485 credits, 2K about
  495 / 545 / 620. Always estimate first (see "Cost handling").

```
generate_create({ modelSlug: "nano-banana-3-svg", aspectRatio: "4:5",
  prompt: "Poster for a summer jazz night, headline 'JAZZ ON THE ROOF'",
  requestId: "<unique id>" })
```

The result URL is the PNG preview. `generate_get` and `generate_wait` list every file in
`outputs` (`url`, `mimeType`, `role`, `index`): give the user the link of the `svg`
output. If the job comes back with no `outputs`, the connector is not updated yet: say the
SVG exists but this connector returns only the preview.

### Split an image into layers

`nano-banana-3-layers` takes exactly ONE image and returns its layers at 1K, at the
image's own ratio: `layer-0` is the full opaque background (it can be a JPEG), then one
transparent PNG per element, back to front.

- Exactly one `referenceImages` entry. The prompt is optional guidance ("separate
  the text from the product"). No `resolution` or ratio.
- `maxLayers` 2–6 (default 4) and `thinkingLevel`. The call is charged for the
  maximum chosen even when fewer layers come back, so ask for only as many as the
  image has parts.
- Price per call = a base by thinking level + 68 credits per layer. At `medium`: 2 → 235,
  3 → 303, 4 → 371, 5 → 439, 6 → 507. Always estimate first.

```
generate_create({ modelSlug: "nano-banana-3-layers",
  referenceImages: ["<URL of the image to split>"], maxLayers: 3,
  prompt: "Separate the headline, the product and the background",
  requestId: "<unique id>" })
```

The result URL is the background. `generate_get` and `generate_wait` list every layer in
`outputs` (`role` `layer`, `index` 0 to N−1). If `generate_create` has no `maxLayers`
field or the job comes back with no `outputs`, the connector is not updated yet: tell the
user; without `maxLayers` the default of 4 layers applies.

Both models are for agents only: they are not offered in the app's canvas, and a
workflow node cannot use them.

## Prerequisites

1. The Clickraft connector is connected. If a call fails with `AUTH_TOKEN_MISSING` or
   `AUTH_TOKEN_EXPIRED`, tell the user to reconnect the Clickraft connector.

2. A valid **AI model** slug for `modelSlug` (e.g. `nano-banana-3`). This is the
   generation engine, NOT a brand model — brand models go in `brandModels`. The
   "Model selection" section covers the defaults; to see every available model, call
   `models_list({ category: "image" })` and pick a `slug` (`isDefault` marks the platform default; this skill defaults to `nano-banana-3`).

## Invocation pattern

Submit, then wait only while the job is still running:

```
generate_create({ modelSlug: "<slug>", aspectRatio: "<W:H>",
  prompt: "<prompt in English>", requestId: "<unique id>" })
generate_wait({ jobId: "<jobId>", timeoutSeconds: 60 })
```

Give every intended generation its own `requestId`. If a call fails in transport, retry
with the SAME `requestId`: the server returns the original job instead of charging again.
A new `requestId` is a new, separately charged job.

Jobs can wait in the queue for minutes before they start, and one account's jobs may run
one after another. Two or three waits that return the job still running in a row are normal. Keep waiting on the
same `jobId` and never re-create the job.

**Optional fields:**

| Field | Use |
|---|---|
| `aspectRatio` | Always set from "Intent to aspect ratio" (default `1:1`); a mask edit uses the edited image's ratio, and the upscale takes none |
| `resolution` (`1K`, `2K`, `4K`, `8K`) | nano-banana models only (`8K` on `nano-banana-3` and its upscale); omit for gpt-image models (size comes from the ratio) |
| `quality` | gpt-image models: `high` for `gpt-image-2.6-sunburst` and `gpt-image-2.6-flare` (their default). Their tiers are `low`, `medium`, `high`, `xhigh`, `max`. For a throwaway draft only `low` saves much (about half of `high`); `medium` saves only about a fifth, so it is rarely worth it. `xhigh` and `max` cost about 2× and 4× `high`: see "Cost handling". The models list also shows a `complexity` setting for GPT Image 2.6; `generate_create` cannot set it, so leave it at its default |
| `brandModels: [{ id, imageType? }]` | Brand model identity; up to 3. Only the `id` by default. See "Brand model context" |
| `products: [{ id, imageId? }]` | Product catalog item. See "Product context" |
| `referenceImages: [url, …]` | Arbitrary reference; up to 14 (the model's own cap may be lower). URLs only. See "Reference image context" |
| `maskImage` | `nano-banana-3` hard-mask edit of the first reference image. See "Edit only part of an image" |
| `thinkingLevel`, `webSearch`, `background` | `nano-banana-3` only. See "Nano Banana 3 options" |
| `requestId` | Your own id for this intended generation; reuse it only to retry the same job |
| `timeoutSeconds` | How long `generate_create` holds before returning (default 25) |

## The result

`generate_create`, `generate_wait` and `generate_get({ id })` return the job: `jobId`,
`status`, and once it is completed, `resultUrl` (signed and stable for the asset's
lifetime) plus a small preview image. `generate_get` reads the state once without
waiting.

The result renders in the generation widget and updates itself. Use `resultUrl` to chain
into a further call (`referenceImages`, `startFrame`), not to show the user. To present a
final set after refinements, without the superseded attempts, call
`generate_show({ jobIds: [final ids in order] })` once.

## Cost handling

Default: submit without pre-estimating. Quality first.

Surface cost ONLY when:

1. **User asks.** Call `generate_estimate` with the SAME fields you would pass to
   `generate_create` and quote `creditCost`; `affordable` / `blockedReason` say whether
   the account can run it now. It charges nothing.
2. **High-cost configuration.** `resolution` `4K` or `8K`, `nano-banana-pro`, `nano-banana-3-svg`,
   `nano-banana-3-layers`, `nano-banana-3` with `thinkingLevel: "high"` or `webSearch: true`, or
   `quality` `xhigh`/`max` → call `generate_estimate` first and say "this will use N
   credits" before submitting. Prices of `nano-banana-3` depend on the resolution, the
   thinking level and web search together, so always read them from the estimate. Don't ask, just inform. `quality: "high"` on
   `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare` is their normal default and needs no estimate.
3. **Insufficient balance.** On `INSUFFICIENT_CREDITS`, tell the user the
   exact gap and give the pricing link from the error.

Do NOT pre-check balance every call (latency tax). Trust the server's `INSUFFICIENT_CREDITS` and handle in the error path. Do NOT downgrade models silently — switching behind the user's back is worse than running out.

## Error handling

A failed call returns its error text as `Error [CODE] (HTTP n)`. Top codes for this skill:

| Code | What to do |
|---|---|
| `AUTH_TOKEN_MISSING` / `AUTH_TOKEN_EXPIRED` | Tell the user to reconnect the Clickraft connector. Do not retry. |
| `INSUFFICIENT_CREDITS` | Stop. Tell the user their account is out of credits and give the pricing link from the error. Do not retry. |
| `BRAND_MODEL_POSE_NOT_FOUND` | That model has no image for the pose. Drop `imageType` and submit with only the `id`. |
| `BRAND_MODEL_DUPLICATE_ID` | The same brand model is listed twice. Keep one entry. |
| `REFERENCE_LIMIT_EXCEEDED` | Brand models, reference images and products together exceed the model's cap. Drop references or pick a model with a higher cap. |
| `RATE_LIMITED` | Wait a moment and retry once with the same `requestId`. |
| `MODEL_NOT_FOUND` | Call `models_list({ category: "image" })` and pick a different slug. |
| `GEN_CONTENT_REFUSAL` | The model refused the prompt for safety. Ask the user to rephrase. |

`nano-banana-3` inputs that cannot work (8K with a transparent background, a mask with no
`referenceImages`, a mask that is not a PNG, more references than the model takes) are
refused before any charge. Fix that one input and submit again. If `nano-banana-3` or its
upscale is not found, or `generate_create` has no `maskImage`, `thinkingLevel`,
`webSearch` or `background` field, the connector is not updated yet. For an ordinary
image, submit the same request on `nano-banana-2` and tell the user you did. For a feature
only `nano-banana-3` has, tell the user and don't silently swap in another model.

A job still `queued` or `processing` when a wait ends is not an error: call
`generate_wait` again with the same `jobId`; never re-create it.
