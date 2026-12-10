---
version: 0.10.0
name: generate-image
description: |
  Generate a single image with Clickraft. Invokes `clickraft generate create` with an
  AI model slug (e.g. nano-banana-3) and a text prompt, saves the result locally so the
  agent can look at it, and returns the result URL.

  Use when: "generate an image", "create an image", "render an image", "make an
  image", "make a picture", "produce a hero image", "generate a product photo",
  "render with my brand model", "image from this prompt", "make me a graphic",
  "transparent PNG", "upscale this to 8K", "edit only this area" (mask), "make an SVG",
  "split this image into layers".

  NOT for: a finished product photoshoot or set (use `product-photoshoot`), a named
  product look like "hero shot" or "flatlay" (use `product-image-presets`), video
  (use `product-video-presets`, `ugc-video` or `ad-multiplier`), thumbnails (use
  `thumbnail-generation`), character sheets (use `character-sheet`).

  Chain with: any skill above. A finished `data.resultUrl` is a valid
  `--reference-image` or `--start-frame` for the next call.
argument-hint: "[prompt] [--model-slug <slug>] [--aspect-ratio <W:H>] [--resolution <1K|2K|4K|8K>] [--brand-model <uuid>] [--product <uuid>:<imageId>] [--reference-image <url|path>] [--mask-image <png>] [--background transparent] [--max-layers <2-6>]"
allowed-tools: Bash(clickraft:*), Read
---

# Generate an image with the Clickraft CLI

## Quick start

```bash
clickraft generate create --json --no-wait --model-slug nano-banana-3 \
  --aspect-ratio 1:1 --prompt "<user's prompt in English>"
clickraft generate wait <jobId> --json --timeout 100 --output ./clickraft-output/
```

Submit with `--no-wait`, then wait on the returned `data.jobId`. Agent shells are killed
after about 2 minutes, and a job can sit in the queue for several minutes before it starts.
If `generate wait` comes back with `E_TIMEOUT` (exit code 6), the job is still running: run
the same `generate wait <jobId>` again. Never create the job a second time.

`--output` saves the finished image as `./clickraft-output/<jobId>.<ext>` and reports
the path in `data.savedPath`. **Open that file (Read) and look at it before you
reply** — check it matches the request (subject, text, composition). Then surface
`data.savedPath` and `data.resultUrl` to the user.

## UX rules

1. Be concise. No raw IDs, no JSON dumps. Print the saved path, the resultUrl, and a
   one-line summary of what you see in the image.
2. Detect the user's language and reply in it. The prompt sent to the CLI via
   `--prompt "..."` stays English whatever the user's language: translate the intent
   (style, composition, scene, mood, lighting) to English before submitting. Text that
   must appear in the image stays verbatim. CLI flags stay English.
3. Don't batch-ask. Pick the default for the user's modality and submit. Ask one thing only if a required field is genuinely missing.
4. Don't pre-estimate cost or downgrade models silently — see "Cost handling".
5. Polling is silent: `--no-wait`, then `generate wait`, with no status narration.

## When to ask

Default: act with sensible defaults.

Ask one labeled-options question ONLY when:

- Modality is ambiguous (image vs video vs audio).
- Family resolves to ≥3 slugs with materially different quality/cost — surface the top 2.
- A required input is genuinely missing (no prompt, no reference image on "edit this").

Never ask about aspect ratio, resolution, or duration — default and submit. The user re-runs with overrides if needed.

## Model selection

Static catalog. Pick by intent. Pass the chosen slug as `--model-slug` to
`clickraft generate create`.

- **`nano-banana-3`**: the default, Google's newest image model. Use it for ordinary
  generation, photoreal scenes, a trained identity (`--brand-model`) and characters kept
  consistent across images. It takes up to 14 references (10 object + 4 character), and
  it and `nano-banana-2` are the only ones with extreme ratios (1:4, 1:8, 4:1, 8:1).
  Default resolution is 1K at the `medium` thinking level (about 149 credits); pass
  `--resolution 2K` only when the user wants a larger file. It also does what no other
  model here does: a **transparent background** (PNG with alpha, up to 4K), an **8K**
  render, a **hard-mask edit** (change only the white area of a mask), **web search**
  grounding for a real product, place or current event, and a **thinking level** for a
  complex, many-part prompt. Its options are in "Nano Banana 3 options" below. It is
  also the platform default (`isDefault` in `models list`).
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
- **`gpt-image-2.6-sunburst`** with `--quality high`: for precise edits of a supplied
  image, and compositions where a reference must be kept faithful (up to 8
  `--reference-image`). It is cheaper (about 106 credits at 1:1), but for photoreal scenes
  `nano-banana-3` stays the pick. It takes no `--resolution`: the
  size comes from the ratio (16:9 → 2048×1152).
- **`nano-banana-pro`** at `--resolution 2K`: for finished commercial product images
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
setting a ratio, resolution or quality, check `clickraft models list --json` →
`data.models[].constraints.capabilities`.

When the user names a model explicitly, use that slug — skip the decisions
above. Pass any slug the user names directly to the CLI; the CLI validates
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

Pass the chosen aspect ratio as `--aspect-ratio <W:H>` to `clickraft generate
create`.

## Brand model context

A brand model is a trained identity -- a person's face, body, or style -- saved
in the user's Clickraft account. It is distinct from `--model-slug`, which
selects the generation engine (e.g. `nano-banana-3`). Brand models inject a
consistent identity into the generated image so the same person appears across
multiple outputs.

Flag: `--brand-model <uuid>` or `--brand-model <uuid>:<pose>`. Repeatable, up
to 3 per call.

**Pass the bare uuid by default.** The server then uses the model's primary image.

Pose names are `front`, `3/4-right`, `right`, `left`, `3/4-left`, `back`,
`face-closeup`, `hands` and `approved`. A pose works only if that particular brand model
has an image of that angle stored, and many have none. Shared system models
(`source: "system"`) reject every pose. No command lists a model's poses. So:

- Add a pose only when the user asks for an angle.
- Check it first with the free `clickraft generate estimate` and the same flags.
- If you get `E_BRAND_MODEL_POSE_NOT_FOUND`, drop the pose and use the bare uuid.

Each brand model can appear only once per call ("Duplicate brand model ID"). In zsh,
write `"${UUID}:back"`, because `$UUID:back` is read as a modifier.

Discovery -- resolve a named brand model to its UUID:

```bash
clickraft brand-model list --json
```

Read `data[].id` and `data[].name` (`data` is the list itself).

When to ask: the user says "my model", "use my face", or names a brand model by
name but not UUID. List brand models and ask which one. The user's own models
(`source: "user"`) come before shared system ones. Names can repeat, so on a clash show
each candidate's `thumbnailUrl` (it can be null) rather than the name alone.

When to act: the user provides a UUID directly, or only one brand model exists
in the account (use it without asking).

When to skip: generic prompts with no identity reference ("a cat on a roof")
don't need a brand model.

```bash
clickraft generate create --json --no-wait \
  --model-slug nano-banana-3 \
  --brand-model 8f3a1b2c-... \
  --prompt "portrait in a coffee shop, warm lighting"
```

## Product context

A product is a catalog item with reference images (e.g. a shoe, a bottle, a
handbag) stored in the user's Clickraft account. The server uses the reference
images to render the product faithfully in the output.

Flag: `--product <uuid>` or `--product <uuid>:<imageId>`. Repeatable; the
server enforces a per-model cap on how many products a single call accepts.

Discovery -- search the product catalog:

```bash
clickraft product list --json --search "red sneaker"
```

Read `data.products[].id` and `data.products[].title`.

When to ask: the user references a product by name ("the red sneaker",
"my latest shoe") but hasn't provided a UUID. Search the catalog and confirm. Catalogs
often hold two products with the same title, and then the title can't tell them apart:
show each candidate's primary image, or pick the one whose image matches what the user
showed.

Each `--product` contributes one image: the given `imageId`, otherwise the primary image.

When to act: the user provides a UUID directly, or the search returns exactly
one match.

When to skip: no product is mentioned in the prompt.

```bash
clickraft generate create --json \
  --model-slug nano-banana-3 \
  --product a1b2c3d4-... \
  --prompt "product on a marble countertop, soft studio lighting"
```

## Reference image context

Use `--reference-image` when the user supplies an arbitrary visual reference
that is not a trained brand model or a catalog product -- mood boards, style
references, composition guides, or user-uploaded photos.

Flag: `--reference-image <url|path>`. Repeatable, up to 14 per call; each model has its
own cap (`nano-banana-3`: 14, `gpt-image-2.6-sunburst`: 8), checked before any charge.

Local file paths are auto-uploaded by the CLI (via the upload primitive) before
the generation request is sent, which adds about 10 seconds. URLs must be publicly
accessible or GCS-signed URLs from a previous `clickraft upload`.

Whatever the flag order, the server sends images to the model in this order:
brand-model images, then `--reference-image` (in flag order), then `--product` images.
Write the prompt to match that order ("the person in the first image, the product in the
last"). The model's reference cap covers all three together; going over it fails with
`REFERENCE_LIMIT_EXCEEDED` and nothing is dropped silently.

How it differs from the other flags:
- `--brand-model` -- for trained identities (faces, personas). The server
  knows the identity and can render it from any pose.
- `--product` -- for catalog items with curated reference images managed in the
  Clickraft account.
- `--reference-image` -- for everything else: arbitrary URLs, local files, or
  images the user just pasted or uploaded.

```bash
clickraft generate create --json \
  --model-slug nano-banana-3 \
  --reference-image ./mood-board.png \
  --reference-image "https://example.com/style-ref.jpg" \
  --prompt "fashion editorial, same color palette as references"
```

## Combined: brand model with product

The most common advanced workflow: a brand model wearing or holding a product.
Both flags in a single call.

The flags handle identity and product; the prompt handles composition. Keep the
prompt focused on scene, pose, and lighting rather than re-describing who or
what -- the flags already carry that context.

Describe the angle in the prompt ("three-quarter view, garment fully visible"). Add a
pose suffix only after checking it exists (see "Brand model context").

```bash
clickraft generate create --json --no-wait \
  --model-slug nano-banana-3 \
  --brand-model 8f3a1b2c-... \
  --product a1b2c3d4-... \
  --prompt "walking down a city street at golden hour, wearing the product"
```

## Nano Banana 3 options

These flags work on `nano-banana-3` only (the upscale takes none of them). Leave each
one out unless the request needs it; the defaults are the usual pick.

| Flag | Values | When |
|---|---|---|
| `--thinking-level` | `minimal`, `medium` (default), `high` | `high` for a complex prompt with many parts, exact layouts or several references that must all be honored. It is slower (minutes at 8K) and costs more. `minimal` for fast, cheap drafts. |
| `--web-search` / `--no-web-search` | on / off (default off) | The image must show something real the model may not know well: a specific product, a building or place, a current event. The model looks it up on Google web and image search first. It costs extra credits. Not for an invented scene. |
| `--background` | `auto` (default), `transparent` | `transparent` returns a PNG with an alpha channel: cutouts, stickers, logos, assets to place on a website or another image. Only at 4K or below. |
| `--resolution` | `1K` (default), `2K`, `4K`, `8K` | `8K` only when the user asks for 8K, print or a very large file. 8K takes longer and costs much more. |
| `--mask-image <png>` | a PNG | A hard-mask edit; see "Edit only part of an image". |

Images go out one per call: for several, submit separate jobs.

A prompt that uses web search names the real thing plainly ("the Eiffel Tower at
night", "the <exact product name> in its retail box"). Web search does not lift the
likeness rule: never use it to render a real person's face.

### Transparent assets

For a cutout, sticker, icon or logo the user will place on something else:

```bash
clickraft generate create --json --no-wait --model-slug nano-banana-3 \
  --background transparent --resolution 2K --aspect-ratio 1:1 \
  --prompt "<subject>, isolated on a fully transparent background, no backdrop, no floor, no cast shadow, clean edges"
```

To cut out something from a photo (the user's product, a logo), pass that photo as the
first reference and write "the <subject> from the reference image, exactly as it is,
isolated on a fully transparent background". Never set `8K` with `transparent`: the
server refuses it before any charge. Don't send a transparent asset to the upscale
either (it has no transparent option): render it at the size the user needs, up to 4K.
When you open the saved PNG, transparent areas may show as black or a checker pattern;
that is the alpha channel, not a defect.

### Edit only part of an image (mask)

A hard-mask edit changes only the white area of a mask and keeps everything under black
exactly as it was. Use it for "change only the sky", "replace the shirt", "remove the
object on the left" when the rest must not move at all.

- The mask is a black-and-white PNG the same size as the image to edit: white = change,
  black = keep.
  The user supplies it, or you make one with a local image tool if you have one. A local
  file must end in `.png`.
- The image to edit is the FIRST reference image. Further reference images (for example
  the new object to put in) may follow it.
- The image to edit is still the first `--reference-image`; a brand model may be
  added and is placed after your images. A mask with a brand model but no reference
  image of your own is refused before any charge.
- The prompt describes only what goes into the white area ("a warm sunset sky with
  scattered pink clouds").
- Set the aspect ratio to the image's own (the nearest supported one), not from "Intent
  to aspect ratio": the ratio is sent to the model, and a wrong one reframes the image.

```bash
clickraft generate create --json --no-wait --model-slug nano-banana-3 \
  --reference-image ./street.png --mask-image ./sky-mask.png --aspect-ratio 3:2 \
  --prompt "Replace the sky with a warm sunset with scattered pink clouds"
```

`--mask-image` without a `--reference-image` is refused before anything is uploaded.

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

```bash
clickraft generate create --json --no-wait --model-slug nano-banana-3-upscale \
  --reference-image "<resultUrl of a 2K+ image, or ./photo.png>" --resolution 8K
```

(`--model` is an alias of `--model-slug`, so `--model nano-banana-3-upscale` works too.)

Upscale the image the user picked, not every draft. 8K jobs can take several minutes, so
expect several waits on the same job.

### SVG output

`nano-banana-3-svg` returns two files from one call: the SVG and a PNG preview. The
SVG keeps headline and body text as live, editable `<text>`; photos and detailed imagery
inside it are embedded raster (PNG or JPEG), not traced paths. Tell the user that when
they expect a pure vector file.

- Prompt required. At most ONE reference image (an image to rebuild as an SVG).
- `--resolution 1K` (default) or `2K`, any `nano-banana-3` ratio, and `--thinking-level`.
  No mask, no web search, no transparent background, one image per call.
- Price per call: 1K minimal / medium / high about 360 / 410 / 485 credits, 2K about
  495 / 545 / 620. Always estimate first (see "Cost handling").

```bash
clickraft generate create --json --no-wait --model-slug nano-banana-3-svg \
  --aspect-ratio 4:5 --prompt "Poster for a summer jazz night, headline 'JAZZ ON THE ROOF'"
clickraft generate wait <jobId> --json --timeout 100 --output ./clickraft-output/svg/
```

With `@clickraft/cli` `>= 0.29.0`, `--output <dir>` saves every file as
`<role>-<index>.<ext>` (`svg-0.svg`, `preview-1.png`) and lists them under `data.saved`;
`data.savedPath` is the preview. Open the preview to check the image. An older CLI saves
only the preview: tell the user the SVG is in the job's outputs and suggest updating the
CLI, then `clickraft generate get <jobId> --output <dir>` saves every file at no cost.

### Split an image into layers

`nano-banana-3-layers` takes exactly ONE image and returns its layers at 1K, at the
image's own ratio: `layer-0` is the full opaque background (it can be a JPEG), then one
transparent PNG per element, back to front.

- Exactly one `--reference-image`. The prompt is optional guidance ("separate
  the text from the product"). No `--resolution` or ratio.
- `--max-layers 2`–`6` (default 4) and `--thinking-level`. The call is charged for the
  maximum chosen even when fewer layers come back, so ask for only as many as the
  image has parts.
- Price per call = a base by thinking level + 68 credits per layer. At `medium`: 2 → 235,
  3 → 303, 4 → 371, 5 → 439, 6 → 507. Always estimate first.

```bash
clickraft generate create --json --no-wait --model-slug nano-banana-3-layers \
  --reference-image ./poster.png --max-layers 3 \
  --prompt "Separate the headline, the product and the background"
clickraft generate wait <jobId> --json --timeout 100 --output ./clickraft-output/layers/
```

`--max-layers` and saving every layer need `@clickraft/cli` `>= 0.29.0`: the files are
`layer-0.jpg` (or `.png`), `layer-1.png`, … under `data.saved`, and `data.savedPath` is the
background. An older CLI rejects `--max-layers` and saves only the background.

Both models are for agents only: they are not offered in the app's canvas, and a
workflow node cannot use them.

## Prerequisites

1. CLI installed and authenticated:

   ```bash
   clickraft --version       # must report >= 0.6.0
   clickraft tokens list     # must return at least one active token
   ```

   If not authenticated, instruct the user to run `clickraft login`.

2. A valid **AI model** slug for `--model-slug` (e.g. `nano-banana-3`). This is the
   generation engine, NOT a brand model — brand models go in `--brand-model`. The
   "Model selection" section covers the defaults; to see every available model:

   ```bash
   clickraft models list --json --category image
   ```

   Pick a slug from `data.models[].slug` (`isDefault` marks the platform default; this skill defaults to `nano-banana-3`).

## Invocation pattern

Always pass `--json` so the response is parseable. Submit with `--no-wait`, then wait:

```bash
clickraft generate create --json --no-wait \
  --model-slug <slug> \
  --aspect-ratio <W:H> \
  --prompt "<prompt in English>"
clickraft generate wait <jobId> --json --timeout 100 --output ./clickraft-output/
```

Jobs can wait in the queue for minutes before they start, and one account's jobs may run
one after another. Two or three timed-out waits in a row are normal. Keep waiting on the
same jobId and never re-create the job. Don't chain `generate wait` with `&&`, because a
timeout exits non-zero.

**Optional flags:**

| Flag | Use |
|---|---|
| `--aspect-ratio <W:H>` | Always set from "Intent to aspect ratio" (default `1:1`); a mask edit uses the edited image's ratio, and the upscale takes none |
| `--resolution <1K\|2K\|4K\|8K>` | nano-banana models only (`8K` on `nano-banana-3` and its upscale); omit for gpt-image models (size comes from the ratio) |
| `--quality <tier>` | gpt-image models: `high` for `gpt-image-2.6-sunburst` and `gpt-image-2.6-flare` (their default). Their tiers are `low`, `medium`, `high`, `xhigh`, `max`. For a throwaway draft only `low` saves much (about half of `high`); `medium` saves only about a fifth, so it is rarely worth it. `xhigh` and `max` cost about 2× and 4× `high`: see "Cost handling". The models list also shows a `complexity` setting for GPT Image 2.6; the CLI cannot set it, so leave it at its default |
| `--brand-model <uuid>[:<pose>]` | Brand model identity; repeatable, up to 3. Bare uuid by default. See "Brand model context" |
| `--product <uuid>:<imageId>` | Product catalog item; repeatable. See "Product context" |
| `--reference-image <url\|path>` | Arbitrary reference; repeatable, up to 14 (the model's own cap may be lower). Local paths auto-uploaded. See "Reference image context" |
| `--mask-image <url\|path>` | `nano-banana-3` hard-mask edit of the first reference image. See "Edit only part of an image" |
| `--thinking-level`, `--web-search`, `--background` | `nano-banana-3` only. See "Nano Banana 3 options" |

## Response envelope

On success the CLI prints:

```json
{
  "ok": true,
  "data": {
    "jobId": "...",
    "status": "completed",
    "resultUrl": "https://...",
    "thumbnailUrl": "https://...",
    "creditsCharged": 25,
    "savedPath": "/abs/path/clickraft-output/<jobId>.png"
  },
  "error": null,
  "meta": { "request_id": "...", "command": "generate create", "duration_ms": 8412 }
}
```

Read the final image URL from `data.resultUrl`. `data.thumbnailUrl` is often null, so don't rely on it. Both URLs are GCS-signed and stable for the asset's lifetime. Full envelope reference: `docs/ENVELOPE.md` in the [clickraft/skills](https://github.com/clickraft/skills/blob/main/docs/ENVELOPE.md) repo.

## The submit response

`generate create --no-wait` (equivalent: `--async`) returns at once. The response has `data.status = "queued"` and `data.resultUrl = null`. Resume later with `clickraft generate wait <jobId> --json --output ./clickraft-output/` (long-poll) or `clickraft generate get <jobId> --json --output ./clickraft-output/` (single-shot). `--output` only saves a completed job; otherwise the CLI notes `Not saved: …` on stderr and `data.savedPath` is absent.

## Cost handling

Default: submit without pre-estimating. Quality first.

Surface cost ONLY when:

1. **User asks.** Run `clickraft generate estimate` with the SAME flags you
   would pass to `generate create` (plus `--json`) and quote `data.creditCost`;
   `data.affordable` / `data.blockedReason` say whether the account can run it
   now. It charges nothing. (Needs the CLI release that ships `generate
   estimate`; an older CLI answers "Unknown command".)
2. **High-cost configuration.** `--resolution 4K` or `8K`, `nano-banana-pro`, `nano-banana-3-svg`,
   `nano-banana-3-layers`, `nano-banana-3` with `--thinking-level high` or `--web-search`, or
   `--quality xhigh`/`max` → run `generate estimate` first and say "this will use N
   credits" before submitting. Prices of `nano-banana-3` depend on the resolution, the
   thinking level and web search together, so always read them from the estimate. Don't ask, just inform. `--quality high` on
   `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare` is their normal default and needs no estimate.
3. **Insufficient balance.** On `E_INSUFFICIENT_CREDITS`, tell the user the
   exact gap and link to billing.

Do NOT pre-check balance every call (latency tax). Trust the server's `E_INSUFFICIENT_CREDITS` and handle in the error path. Do NOT downgrade models silently — switching behind the user's back is worse than running out.

## Error handling

On failure the envelope returns `ok: false` and the exit code is non-zero. Top error codes for this skill:

| `error.code` | What to do |
|---|---|
| `E_AUTH_TOKEN_MISSING` / `E_AUTH_TOKEN_EXPIRED` | Tell the user to run `clickraft login`. Do not retry. |
| `E_INSUFFICIENT_CREDITS` | Tell the user their account is out of credits + link to billing. Do not retry. |
| `E_TIMEOUT` (from `generate wait`, exit 6) | Not a failure: the job is still queued or running. Run `generate wait <same jobId>` again; never re-create it. |
| `E_BRAND_MODEL_POSE_NOT_FOUND` | That model has no image for the pose. Drop the pose and submit with the bare uuid. |
| `E_RATE_LIMITED` | Wait `error.retry_after_ms` (default 1000 if unset) and retry once. |
| `E_MODEL_NOT_FOUND` | Re-list models with `clickraft models list --json` and pick a different slug. |
| `E_GEN_CONTENT_REFUSAL` | The model refused the prompt for safety. Ask the user to rephrase. |

`nano-banana-3` inputs that cannot work (8K with a transparent background, a mask with no
reference image, a mask that is not a PNG, more references than the model takes) are
refused before any charge. Fix that one input and submit again. If `nano-banana-3` or its
upscale is not found, the account's server does not offer it yet. For an ordinary image,
submit the same request on `nano-banana-2` and tell the user you did. For a feature only
`nano-banana-3` has (transparent, mask, 8K, web search, a thinking level), tell the user
and don't silently swap in another model.

Full envelope + exit-code + error-code reference: [docs/ENVELOPE.md on GitHub](https://github.com/clickraft/skills/blob/main/docs/ENVELOPE.md).

## Compatibility

Requires `@clickraft/cli` `>= 0.6.0`. The CLI's `compatibility.json` declares the minimum skills version it supports; this skill's behaviour is locked against CLI `0.6.0` envelope semantics.

`--output` needs a CLI release that includes it. An older CLI rejects it with
`Unknown flag --output` (`E_INPUT_INVALID_FORMAT`, exit 2): rerun the same command
without `--output`, then fetch `data.resultUrl` with `curl -sSfo <path> <url>` and open
that file instead.

The `nano-banana-3` options (`--mask-image`, `--thinking-level`, `--web-search`,
`--background`, `--resolution 8K`, more than 8 `--reference-image`s) and the `--model`
alias need `@clickraft/cli` `>= 0.28.0`. An older CLI rejects them as unknown flags: ask
the user to update the CLI rather than dropping the option.

`--max-layers` and saving every file of a `nano-banana-3-svg` or `nano-banana-3-layers`
job need `@clickraft/cli` `>= 0.29.0`.
