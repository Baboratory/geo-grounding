# Contributing

## Setup

```
pip install -e ".[dev]"
pre-commit install     # do this once per clone -- without it, nothing below runs automatically
python3 scripts/validate.py
```

**Every applicable check must pass before a change is committed** —
`black`, `ruff`, `mypy`, `codespell`, and `yamllint` run on every commit;
`scripts/validate.py` runs too, but only when a commit actually touches
`data/` or `schema/` (see `.pre-commit-config.yaml`'s `files:` scoping —
no point re-validating the dataset for a docs-only change).
`pre-commit install` makes this automatic on every `git commit`, but that's
a per-clone opt-in, not something that follows the repo itself — a fresh
clone runs nothing until someone runs that command, so don't treat
"I forgot to run pre-commit install" as an excuse — run
`pre-commit run --all-files` by hand if you're not sure it's wired up.

A GitHub Actions workflow (`.github/workflows/validate.yml`) runs the same
checks on every push and PR, so a forgotten local install still gets
caught — but that's a safety net, not a substitute for running it
yourself and seeing the result before you push.

`scripts/validate.py` specifically checks JSON Schema conformance plus a
set of cross-file rules JSON Schema alone can't express (see the rules
below — each one is enforced there). `tests/test_validate.py` is a pytest
suite for `validate.py` *itself* — not the dataset — with a deliberately-
broken fixture for each rule, so a regression in the validator gets caught
even if the real data currently happens not to trigger it. Runs as its own
pre-commit hook, scoped to changes touching `scripts/validate.py` or
`tests/`; run it by hand with `python3 -m pytest`.

## Adding or editing a country

The simplest full worked example is `LTU` (`data/countries/LTU/`) — a
`unitary-small` country with just a `WHOLE` region, no real subdivisions.
Copy its shape as your starting point rather than a more complex one like
`CHE` (federal, multiple regions, a hybrid region-level sourcing model) or
`FRA` (real regions) — those show what to do once you actually need the
extra structure, not what a first country should look like.

1. Decide `governanceType` first (`federal` / `unitary-large` / `unitary-small`
   / `dependent-territory`) — see DESIGN.md's "Core design decisions" for the
   criteria. This decides whether you need real regions or just `WHOLE`.
2. Create `data/countries/<ALPHA3>/country.yaml` against `schema/country.schema.json`.
   Every `languageUsage[].languageCode` you use needs a matching
   `data/languages/<code>.yaml` — check it already exists before writing it;
   if not, create it (`code`, `name.eng`, `name.local`, optionally
   `commonPhrases`), same as `deu`/`ita`/`roh` were added alongside `CHE`.
   `scripts/validate.py` fails loudly if you miss one, but don't rely on
   that catching it — it's easy to write the whole country file, hit
   validate, and only then realize three language files are missing.
3. Create `data/countries/<ALPHA3>/distinct-regions/whole.yaml` — **every**
   country needs exactly one `code: WHOLE` entry, even ones with real
   regions (it's the fallback content when a visitor's specific subdivision
   isn't curated yet — see DESIGN.md's "IP geolocation mapping").
4. If `hasSubdivisions: true`, work out which subdivisions need files using
   the rules below — for a **federal** country that is every first-level
   unit, for a **unitary-large** one it is the units that fire a coverage
   trigger — then add a real ISO 3166-2 region file for each, referenced in
   `country.yaml`'s `distinct-regions[]` with matching `adminUnitCodes[]`.
5. Fill in `regionCoverage` (see below) — required whenever
   `hasSubdivisions: true`.
6. Run `python3 scripts/validate.py` and fix everything it flags.

### Choosing which subdivisions to curate

**First check `governanceType` — it decides everything else.**

**Federal country: every first-level unit gets its own file.** All 26
cantons, all 83 federal subjects, all 36 states and union territories, all
50 US states plus DC. Don't test them, don't pick, don't group several
states into one file. A federal unit is legally its own entity with its
own laws, and people identify with it — someone from Kerala is from
Kerala, not "from India" — so answering them with the national `WHOLE`
file is the failure this dataset exists to prevent. See
[DESIGN.md](DESIGN.md#which-subdivisions-must-be-curated-the-coverage-floor)
for the reasoning. The only units you skip are the few that already have
their own separate country entry (e.g. `US-PR` is `PRI`), listed in
DESIGN.md.

If a federal country has more units than you can research in one PR, that
is fine — curate a batch, and record the rest in
`regionCoverage.gapReason`. What you must not do is decide some units
"don't need" a file.

**Unitary-large country: start from the complete list and test each unit.**
Write the list out, then test each unit against the five triggers in
DESIGN.md: a different official/recognized language, a different plurality
religion, its own law on something this dataset models, a different time
zone, or a different Köppen main class. Any unit that fires at least one
trigger needs a file. Any that fires none does not — `WHOLE` covers it.

**Do not start from a shortlist** (unitary-large). "The capital, the two
biggest cities and the largest economies" feels like the important-regions
list and is close to the opposite of it: capitals are typically the *least*
divergent unit in a country. Every large country in this dataset was built
that way before the rule existed, and every one came out with 3-6 regions
regardless of whether it had 16 subdivisions or 85 — the number was a
habit, not a finding.

**Don't stop at a comfortable number.** There is no target count for a
unitary-large country — eleven diverging units need eleven files, none need
none. For a federal country the target is simply all of them. Either way,
if it's more than one PR can hold, curate a batch and record the rest in
`regionCoverage.gapReason` so the gap is visible instead of silent.

### `regionCoverage` — declaring what you did and didn't cover

Required on every country file with `hasSubdivisions: true`:

```yaml
regionCoverage:
  tier: first-level            # which ISO 3166-2 level you curated at
  totalUnits: 26               # how many the country actually has at that tier
  status: partial              # complete | partial
  gapReason: "4 of 26 cantons curated (CH-ZH, CH-GE, CH-TI, CH-GR). CHE is
    federal, so all 26 are required; the other 22 are queued in TODO.md."
```

- `tier` — `first-level` for states/cantons/provinces, which is nearly
  always right. Use `second-level` only when the meaningful unit genuinely
  sits a level down (`UGA` curates districts, because Uganda's four
  first-level entries are broad statistical regions).
- `totalUnits` — the real count at that tier, from ISO 3166-2, not the
  number you curated. `python3 scripts/region_coverage.py <ALPHA3>` prints
  it; don't estimate it.
- `status: complete` — **federal:** every first-level unit has its own file
  (sibling-entry units excepted); `validate.py` rejects `complete` otherwise.
  **Unitary-large:** every subdivision that fires a trigger has a file (not
  every subdivision).
- `status: partial` — requires `gapReason`: for a federal country, how many
  units are still missing; for a unitary-large one, which trigger is
  unserved and which units are affected.

This field is the reason a coverage gap can be reviewed at all. Without it,
a country curated at 4 of 85 and a country curated at 4 of 4 produce
identical-looking files, both validate cleanly, and both read as finished.

## After you open a PR

A reviewer reads every PR, checks its facts against sources and checks the
format against the rules here. Expect one of three outcomes: a request for
changes (review comments on the PR; push fixes to the same branch), an
acceptance, or an acceptance with corrections the reviewer makes afterwards
(the closing comment lists them, so you can avoid them next time).

If your change gets accepted, expect your PR to end up **closed, not
merged** — the maintainers apply it and the closing comment references the
commit that actually incorporated it. That's the normal outcome here, not
a rejection; check the linked commit for exactly what landed. Your own
authorship isn't affected by this — the commit that lands keeps you as its
author, so it still counts as your contribution.

## Hard rules (enforced by `scripts/validate.py`)

- **Every statistic needs a source.** `ethnicGroups[].percent`,
  `languageUsage[].speakersShare`, `religions[].percent`,
  `legalConstraints[]`, `paymentMethodShares[].percent`, and
  `businessRhythm.notableShutdownPeriods[]` (when sourced) each require a
  `sourceId` pointing to an entry in that file's own `sources[]`. Each
  source needs `id`, `name`, `publisher`, `url`, and a `note` saying
  *exactly* what was taken from it, and `sources[].id` must be unique
  within the file — a duplicate would make `sourceId` references
  ambiguous. No authoritative source, no field — see the next rule.
  Primary official sources (a national statistics office, a government
  ministry, a central bank, the legal text itself) are preferred, but a
  reliable academic, institutional, or secondary source is fine when it's
  genuinely the best one available, as long as `source.note` says so
  plainly (see `CHE`'s payment-method-share source, a university payment
  study, because no equivalent central-bank breakdown was found). A
  `note` that says "estimate", "approximate", or cites Wikipedia is
  **not** a violation of this rule — it's the disclosure the rule asks
  for, as long as it names roughly where the figure comes from. Don't
  confuse this with the next rule (no source at all); the two are
  different situations. What *is* a real problem is a `publisher` that
  doesn't match its `url` (e.g. `publisher` names a statistics office
  but `url` is actually a Wikipedia page) — that's misleading
  provenance, and the fix is correcting the `publisher`/`url` pair, not
  removing the disclosed estimate.
  `paymentCulture` and `communicationStyle` are the deliberate exception —
  they're modeled as qualitative/customary, not statistical, so no
  `sourceId` is required (cite one informally in prose if you have a good
  one, but don't force a field to exist just to satisfy this rule).
  `businessRhythm.sourceIds[]` is similar but narrower: most
  `businessRhythm` content is customary description and doesn't need one,
  but when a region's law genuinely differs from the rest of the country
  (a federal country's canton/state having its own trading-hours law, say)
  and `notes`/`restDays`/etc. state that as a specific legal fact, cite it
  there — see `CHE`'s `CH-ZH`/`CH-GE`/`CH-TI` for the pattern.
- **Write `note` (and YAML comments) in plain language, not schema jargon.**
  A `note` should read clearly to someone who has never seen this schema —
  don't write "paymentMethodShares — card payments as 56%...", write "the
  share of non-cash payments made by card (56%)". This applies to field
  names generally (`ethnicGroups`, `legalConstraints`, `businessRhythm`,
  ...) but especially to `domain` (`official`/`locallySpoken`/`foreign`) —
  compounds like "foreign-domain shares" or "official-domain status" read
  as made-up terminology to a reader who doesn't already know that field.
  Say what it actually means instead: "the share who speak it as a foreign
  language", "the country's sole official language".
- **A field you deliberately leave out needs a comment saying why.**
  Not every field applies to every place (not every country has an official
  religion census, not every region has a distinct traditional costume).
  Schema makes almost everything optional for exactly this reason. But
  "deliberately omitted, no source exists" and "just haven't gotten to it
  yet" look identical without a comment — see `data/countries/FRA/country.yaml`
  or `data/countries/PYF/distinct-regions/whole.yaml` for the pattern.
- **`official`-domain `speakersShare` is always `1.0`**, never split across
  co-official languages — it's a legal-status flag, not a population
  measurement. Real usage goes in a separate `locallySpoken` row for the
  same `languageCode`.
- **`name.local[]` means "locally used", and *where* it's local differs
  between `country.yaml` and a region file.** At country level, it's one
  entry per `languageUsage[]` row with `domain: official` — a country with
  4 official languages (e.g. `CHE`: deu/fra/ita/roh) gets 4 entries. At
  region level, it's only the language(s) actually used/official **in that
  specific region**, which for a federal country's subdivisions is very
  often a strict subset of the country's full list — don't just copy the
  country's official-language list onto every region. E.g. `CHE`'s
  German-speaking `CH-ZH` has one entry (`deu`), not all four, even though
  Switzerland has 4 official languages nationally; a genuinely multilingual
  region (e.g. a trilingual canton) would legitimately have more than one.
  The one region-level exception is the `WHOLE` fallback — since it
  represents the whole country generically rather than one specific region,
  it gets the full country-level list, same as `country.yaml` (see `CHE`'s
  `WHOLE` for all 4). And "local" isn't "official-only" either: `PYF`
  `WHOLE` has both `fra` (official) and `tah` (not official, but genuinely
  locally spoken) — a language only needs to be locally used, not legally
  official, to belong here.
- **Every `distinct-regions[]` entry's `code` must match the `code` field
  inside the file it points to**, and no two entries in the same
  `distinct-regions[]` may share a `code`.
- **When `hasSubdivisions: false`, `distinct-regions[]` must contain
  *exactly* `WHOLE` — nothing else.** A country with no real subdivisions
  doesn't get to also list a non-`WHOLE` region alongside it.
- **A non-`WHOLE` region's `code`, and every one of its `adminUnitCodes`,
  must start with that country's own `alpha2` prefix** (`FR-*` for `FRA`,
  never a code that belongs to a different country's ISO 3166-2
  namespace) — easy to get wrong when copying one country's region file as
  a starting point for another's. `adminUnitCodes` also can't repeat
  across two different regions in the same country: `resolve_region()`
  (see `usage_examples/python/get_data_by_ip.py`) returns whichever region
  it finds the match in first, so a duplicate would make the result depend
  on YAML ordering rather than being well-defined.
- **`seasonCalendar` months must partition the year exactly** (each of 1-12
  in exactly one season, no gaps, no overlaps) whenever a region uses any
  season other than `allYear`.
- **Language codes are ISO 639-3** (`lit`, `fra`, not `lt`, `fr`) everywhere,
  because many languages have no two-letter code and ISO 639-3 covers all
  of them. A
  `data/languages/<code>.yaml` file's internal `code` field must match its
  own filename — the code is both the file's identifier and its content.
- **`governanceType`/`hasSubdivisions`/`iso3166_2_prefix` must agree.**
  `federal`/`unitary-large` requires `hasSubdivisions: true` and
  `iso3166_2_prefix` equal to `alpha2`; `unitary-small`/`dependent-territory`
  requires `hasSubdivisions: false` and `iso3166_2_prefix: null`. See
  DESIGN.md's "Core design decisions" for why.

## Free-text fields `scripts/validate.py` can't check

`landmarks[]`, `animals.popular[]`/`animals.unique[]`, `culturalTraits[]`,
`traditionalDishes[]`, `traditionalClothing[]`, `entertainment[]`,
`industries[]`, `sports[]` and `prideOf[]` carry no `sourceId` and never
will — they're modeled as qualitative/descriptive, same as `paymentCulture`
and `communicationStyle`. That means the schema has no way to catch a wrong
entry here the way it catches a bad `languageCode` or an unsourced
`ethnicGroups.percent`: these fields are exactly as easy to fabricate as
any other content, and nothing will stop you from doing it by accident.

The same "don't guess" standard that applies to sourced statistics applies
here too, just without the enforcement backstop:

- **Every landmark you name has to be real, and has to actually belong to
  the specific country/region file you're putting it in** — not a
  plausible-sounding name, not a real landmark filed under the wrong
  province/prefecture/division. If you're not already certain a place is
  real and located where you're about to put it, look it up before writing
  it down. Real mistakes this has produced in past PRs: a wholly invented
  "Taunggyi Oil Field" for Myanmar's Shan State (Taunggyi is the state
  capital, not an oil town); a garbled "Afulu" in place of Tainan's real
  Anping Yacht Marina; Seoul-region's Songdo International Business
  District (actually in Incheon) filed under Gyeonggi Province; the Amami
  rabbit (endemic to Kagoshima Prefecture) listed as Okinawa wildlife; the
  Shwedagon Pagoda (in Yangon) described as being "of Mandalay."
- Same standard for `animals`, `traditionalDishes` and the rest: a species,
  dish or custom you name should be one you can point to a real source
  for, even though the field itself carries no `sourceId`.
- **Only put actual animals in `animals[]`.** Past PRs have filed a tree
  (the sugar maple), a plant (blue agave), a mass noun ("the region's mines
  attract a busy, mobile workforce"), and an Indigenous people (the
  Karankawa) under `animals` — all wrong, however true the underlying fact
  is elsewhere. If it isn't a species, it belongs under `industries`,
  `culturalTraits`, or wherever else actually fits. Also don't collapse
  several real animals into one garbled entry under a fake taxon name (a
  past PR wrote "Arctic (genus)" to cover muskox, Arctic char and narwhal
  at once) — give each one its own real entry.
- **If a region's administrative boundaries changed recently, write to the
  current boundary, not the old one.** A past PR filed Raja Ampat, the
  Baliem Valley, the Grasberg mine and Asmat culture all under `ID-PA`
  (Indonesia's Papua province) — true before Papua was split into five
  provinces in July 2022, false after. Check what a region's ISO 3166-2
  code covers *today* before writing content for it, especially for
  provinces you know have been reorganized recently.
- If you're not sure something belongs in a specific curated region rather
  than the country generically, put it in the `WHOLE` file instead of
  guessing a region for it.

### Mistakes reviews keep finding

Reviewers add to this list whenever the same mistake shows up in more than
one PR. Read it before you open one.

- **"Endemic" and "found here" are claims about a range, not a name.**
  Check where the species actually lives today. Examples: Preuss's guenon
  (Cross River State only) copied into five other Nigerian states; the
  Micronesian megapode listed for Pohnpei (it lives on Palau and the
  Marianas); Siberian cranes at Keoladeo (none since 2002); West African
  giraffe in Kano (extinct in Nigeria since 1998).
- **A source used for a per-state or per-province number must break the
  number down by state or province.** A national report cited for 35
  different state religion splits supported none of them. If no source has
  the subdivision figure, say it is an estimate and why, or leave it out.
- **Check that the source says what you cite it for, and that the URL
  opens.** Generated or "custom report" URLs, homepages and hosts that don't
  resolve have all been caught. The same URL cited for two different sets of
  numbers is a sign one of them is wrong.
- **Language codes:** look the code up, don't guess it. `kan` is Kannada,
  not Kanuri (`kau`); `kal` is Greenlandic, not Kalabari. A `name.local`
  value must be the place's name in that language, not the language's name
  (Chhattisgarhi for "Chhattisgarh" is छत्तीसगढ़, not छत्तीसगढ़ी).
- **A negative claim needs a source too.** "X is not official here" or
  "this lead does not hold" was wrong more than once (Haryana's Punjabi
  status). Cite what disproves a claim, the same as what proves one.
- **Check current events.** Renamed cities (Port Blair is Sri Vijaya
  Puram), earthquake or war damage (Antakya 2023, Aleppo 2023), relegated or
  dissolved clubs, closed or collapsed landmarks, festivals that moved.
- **Date a fact that expires.** If a claim holds only for a season or a
  year (visitor caps, opening months, closures, a club's division), say so
  in the text: "as of the 2025-26 season", "closed for restoration as of
  2026". An undated rule that has expired is a defect; a dated one tells
  the next reader what to re-check.
- **Don't fill a gap with something plausible.** Invented places ("Amir
  Chaman" gardens, "Gidan Rufai", "Nagsagga Rock Formation") are worse than
  a shorter list. If you can't source an entry, leave it out.
- **Federal countries get one region file per first-level unit,** never a
  group of several states in one file (DESIGN.md's coverage floor).
- **YAML details that break validation:** an emptied list must be written
  `[]`, not left as a bare key; a double quote inside a double-quoted
  string must be escaped or replaced with a single quote.

## Naming conventions

- `.py` files and any directory that is (or could become) a Python package
  → `snake_case` — this isn't a style preference, `import my-module` is a
  syntax error, so this is the one place the convention isn't optional.
- Everything else (data/output/doc directories) → `kebab-case`.

## Commit identity

Use your own name and email (normal `git config user.name`/`user.email`,
or whatever GitHub attributes your PR to) — there's no special convention
to follow here. You may notice some commits in the history authored by
Baboratory's in-universe staff characters; that's the maintainers' own
house style for their own commits, not something expected of contributors.

## Code and text quality

```
pip install -e ".[dev]"
pre-commit install    # runs everything below automatically on every commit
```

- **`black`** — Python formatting, no bikeshedding about style.
- **`ruff`** — Python linting (unused imports, obvious bugs, import order).
- **`mypy`** — type checking. Every function here has type hints; mypy
  catches the class of bug type hints are for (it once caught a function
  declared to return nothing being fed into `sys.exit()`, which happens to
  work but wasn't the intent).
- **`codespell`** — catches typos in code, comments, and docs. Configured
  (`pyproject.toml`'s `[tool.codespell]`) with an ignore-list for real
  proper nouns and non-English words it doesn't recognize (French place
  names, German legal-citation terms, etc.) rather than skipping whole
  files.
- **`yamllint`** — structural YAML style (indentation, trailing whitespace,
  duplicate keys) as a complement to `scripts/validate.py`'s schema
  checking — the two catch different things.
- **`scripts/validate.py`** — the actual data/schema rules (sourcing,
  WHOLE regions, season calendars — see above). Runs as a pre-commit hook
  too, scoped to `data/`/`schema/` changes.

**None of these detect "AI-generated code."** That's not a property a
linter can check — formatting and type-checking tools enforce
*consistency*, not authorship. What actually reads as generated (and what
these tools don't catch) is a writing-discipline problem, not a tooling
one:

- Comments explain *why*, not *what* — if removing a comment wouldn't
  confuse a future reader, it shouldn't be there. This applies to YAML
  omission-comments too: state the reason, not a restatement of the field
  name.
- No template docstrings (`Args:` / `Returns:` / `Raises:` blocks) on
  functions simple enough not to need them — a one-line summary is enough
  when the type hints already say what goes in and out.
- Don't explain something the code already makes obvious; don't hedge or
  over-qualify claims in comments or commit messages.

There's no lint rule for "sounds natural" — this is something to read for,
not something CI enforces.
