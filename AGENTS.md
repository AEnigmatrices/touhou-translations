# Touhou Translations: contributor and assistant instructions

These instructions apply to the whole repository. Follow explicit directions from
the archive owner when adding or correcting content. Do not infer editorial
decisions from Reddit flags or from similar earlier records.

## Repository maintenance

- The source of truth is the JSON in `src/data/posts/`, `src/data/artists/`
  and `src/data/characters/`. Astro loads these collections and generates the
  gallery, directory indexes, post pages and browser-facing JSON.
- For routine content additions, edit the data records using the shared
  schemas and existing field conventions. The local `/admin` route is
  available through `pnpm run dev` as a development-only authoring helper.
- The `generated/`, `build/`, `.astro/`, `.cache/` and `test-results/`
  directories contain derived or temporary output. Regenerate them through
  the existing scripts when needed. Keep generated files out of the PR.
- For corrections, find the existing record using its stable ID and preserve
  fields outside the owner's request. When correcting a verified accidental
  artist duplicate, update all affected post references and preserve the
  canonical artist's ID and sort order. Check that no references are left
  dangling.
- When changing tooling, keep the Node engine range, CI runtime, Node
  typings, lockfile and development instructions synchronized. Use the
  pnpm version pinned in `package.json`.

## Adding Reddit translation posts

1. Read `src/lib/content/schemas.ts`, `scripts/validateContentData.ts` and
   representative files in `src/data/`; check whether the Reddit post ID is
   already present. Do not duplicate records.
2. Retrieve and verify the original Reddit post, publication time, caption,
   all artwork images and illustrator/source attribution. Use the retrieval
   workflow below when the regular Reddit pages or JSON endpoint are
   unavailable. If essential information is missing, ask the owner for it.
3. Add exactly one `src/data/posts/YYYY/MM/<reddit-id>.json` using the
   post's **UTC publication month**, with existing field names and four-space
   JSON indentation:
   - `date`: Unix timestamp in **milliseconds**.
   - `reddit`: original Reddit URL with the same post ID as the filename.
   - `url`: HTTPS artwork URLs, including every gallery image in order.
   - `src`: verified original artwork link or relevant official source.
   - `desc`: the translator's original commentary, retaining relevant
     formatting and links; keep routine illustrator credits in `artistId`.
   - `artistId`, `characterIds`, `nsfw`: use the policies below.
4. Identify artists **before creating new records**. Search all existing files
   under `src/data/artists/` for matching verified X/Twitter and Pixiv
   account URLs, including a person's primary and secondary accounts.
   Reuse their existing artist ID even if their current display name, the
   source post's credit, or the social handle differs. Distinct people with
   identical names must remain separate records; do not merge on name alone.
   For example, `@campagne_9` is already `kanpa`, and `@tktgm0703`
   explicitly identifies itself as a secondary account of `@meltedsnow59`
   (`kakunohito`, preferred name `角の人`). The account `@rindoueyamigusa`
   is a verified secondary account of `@Eyamigusa8823` (`eyami_doori`,
   preferred name `えやみ通り`). Do not create parallel IDs for already
   represented artists or their verified alternate accounts.
5. For the artist record's **`name`**, prefer the artist's self-chosen name
   on their X/Twitter and/or Pixiv profile, **not the spelling supplied in
   a Reddit submission's illustrator credit or a romanization invented from
   the artist ID**. Compare available profiles and choose the short,
   distinctive preferred name, preserving its native writing system;
   omit temporary event notices, emoji, follower counts, and descriptive
   suffixes. If a profile provides both a native name and a reading (for
   example, X `民（tami)` and Pixiv `民`), use `民`. If profiles conflict,
   an alias/secondary-account relationship is unclear, or the preferred
   name is otherwise ambiguous, ask the owner to decide before changing
   or adding the artist. Never invent an identity or account.
6. Only when an artist is truly new, add
   `src/data/artists/<stable-artist-id>.json`, with their verified
   `name`, verified `linkTwitter` and/or `linkPixiv`, and `portrait` pointing
   to a valid asset or an existing `portraits/placeholders/` portrait.
   One verified social account is sufficient;
   Pixiv is optional and must never be invented. Assign `sortOrder`
   as **the current maximum artist sort order + 1**, allocating
   consecutive ascending numbers when adding several artists together;
   avoid reusing gaps. Keep existing IDs and sort orders stable when
   correcting display names or consolidating accidental duplicates.
   If a canonical existing artist name is uncertain, retain it provisionally
   and ask the owner before renaming it.
7. Check `src/data/characters/` for exact character IDs; examine all
   supplied images, including background appearances, when assigning tags.
   Use visual appearances and the relevant post context to identify
   characters, including small cameos and alternate outfits. Honor every
   explicit addition or removal requested by the owner. Create a character
   record only when needed, with valid work code, portrait and unique sort
   order. Never duplicate IDs in `characterIds`.
8. Respect one-off editorial instructions over third-party metadata.
   For example, the Tokyo Tower food/drinks menu post `1wpx0k4` is
   credited to **Ayumi**, not baba, by the owner's explicit instruction.
   For post `1ynv7qf`, the owner explicitly chose **Shihatsu Rensou** as the
   display name for the credited account `@8qM0INgvyA48idO`.

## Reddit retrieval and source verification

Direct Reddit pages, the JSON API and RSS feeds can become unavailable.
The archive should still use verified original metadata.

- Try the original post URL and its JSON endpoint when available. The
  official public embed at
  `https://embed.reddit.com/r/touhou/comments/<reddit-id>/` can provide
  the canonical Reddit URL, post ID, media URL or gallery type and precise
  UTC publication time. The HTML contains a `shreddit-screenview-data`
  element whose HTML-decoded `data` attribute has the post's
  `created_timestamp` in milliseconds. Check the returned ID against the
  requested ID.
- When a Reddit embed omits the caption, use the public Arctic Shift
  archive if available. For this project, querying the translator's
  submissions by author and UTC date range has worked:
  `https://arctic-shift.photon-reddit.com/api/posts/search?author=Aenigmatrix&after=YYYY-MM-DD&before=YYYY-MM-DD&limit=100&sort=asc`.
  Choose UTC bounds that include the full publication period (use the day
  after the final post as the `before` bound). Split large batches into
  smaller date windows as needed, and compare returned IDs against every
  requested ID. The archived `selftext`, `permalink`, `url`,
  `gallery_data.items` and `media_metadata` provide the original caption,
  URL and gallery sequence. Compare archived `created_utc` (seconds) with
  the embed timestamp and use the precise millisecond value when available.
  If only whole-second publication time is verified, multiply by 1000
  and report the available precision.
- For a gallery, follow the order in `gallery_data.items` and match each
  media ID with its metadata and MIME type. Verify the resulting HTTPS
  artwork URLs and visually inspect every image for character tags. Keep
  direct original Reddit artwork URLs, such as
  `https://i.redd.it/<media-id>.png`, when they are valid. Keep research
  downloads and contact sheets outside tracked project files.
- Preserve the translator's Markdown, links, emoji and relevant
  commentary from `selftext`. Extract the credited artwork link into
  `src` and resolve the illustrator to `artistId`. Remove routine
  illustrator-credit lines from `desc`.
- Confirm the credited artist using the original source and their public
  profiles. If X/Twitter is unavailable, a public third-party mirror of
  its post metadata (for example,
  `https://api.fxtwitter.com/<handle>/status/<status-id>`) may expose the
  author name, profile website and linked accounts.
  Compare with the artist's Pixiv profile where available. Search by all
  verified account URLs and aliases before allocating a new ID. Ask the
  owner when the credited account appears to repost collected artwork
  and the original illustrator is uncertain.
- A removed Reddit post may still have its original permalink, caption
  and artwork in the public archive. If the owner requested that post
  and its essential data can be verified, preserve its original URL and
  note the removal in the PR. New posts may take time to appear in the
  archive. Ask the owner to supply a missing caption or credit when it
  cannot be retrieved, and verify any remaining available metadata.

## NSFW: owner-controlled, explicit opt-in

**Set `"nsfw": false` on every newly added post unless the owner explicitly
instructs you to mark that specific post NSFW on the Astro site.** Only an
explicit, post-specific request authorizes `"nsfw": true`.

Never carry over Reddit's NSFW flag automatically. Do not infer the site's
NSFW classification from an original caption, the artwork, or your judgment.
The Astro archive has its own exceptional NSFW category controlled solely
by the owner. Do not change an existing post's NSFW flag without an explicit
request from the owner.

## Validation, review and delivery

- Check the strict content schemas and verify post-ID/URL equality, UTC
  year/month paths, valid artist and character references, portrait assets,
  unique sort orders, and complete gallery URLs. Preserve unchanged fields
  when the owner requests a narrowly scoped correction.
- Use a Node.js 26 release meeting the engine requirement in
  `package.json`, preferably the version pinned by the CI workflow
  (currently 26.15.1), and the pinned pnpm version. Run
  `pnpm install --frozen-lockfile`, `pnpm run test`, `pnpm run build`,
  `pnpm exec playwright install chromium`, and `pnpm run test:e2e`.
  GitHub's pull-request workflow runs the same verification. The media
  metadata build can continue using original artwork URLs when Reddit
  does not return responsive image sources. Report this fallback and
  confirm the actual build verification result.
- Work on a feature branch, open a PR for review, and leave `main`
  unchanged unless the owner asks for a merge. Exclude any temporary
  research files, fetched images, ad-hoc scripts or workflows from the PR.
  Report missing sources or unrun tests instead of claiming success.
