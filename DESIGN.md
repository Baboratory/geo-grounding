# Design rationale

The deep-dive companion to [README.md](README.md): why the schema and tooling work the way they do, the edge cases that shaped each decision, and the cross-file rules `scripts/validate.py` enforces that JSON Schema alone can't express. README.md covers *what's here and how to use it*; this file covers *why it's built this way* — useful when you're adding a country/region yourself, extending the schema, or want to understand a design decision well enough to reuse or challenge it (including as context for an AI agent working on this dataset).

## If documents disagree, who's authoritative?

Wording drifts out of sync sometimes; when it does, this is the order to trust, most authoritative first:

1. `schema/*.schema.json` — the structural contract. If data validates against it, the shape is correct, full stop.
2. `scripts/validate.py` — the cross-file/semantic rules a JSON Schema can't express (source-reference resolution, the `WHOLE` invariant, season-calendar coverage, the `governanceType` invariant, etc.).
3. This file — the intended data model and the reasoning behind it, including cases the schema/validator can't enforce.
4. `CONTRIBUTING.md` — the contributor workflow built on top of 1-3.
5. `README.md` — a user-facing summary; if it ever describes the model differently from this file, this file wins.
6. `llms.txt` — pure navigation for an AI agent orienting itself, not an independent source of rules.

[`AUDITING.md`](AUDITING.md) sits alongside this list rather than in it —
it's a guide for *checking* already-merged data against rules 1-4, not a
source of rules itself. If an audit finding can't be traced to one of the
four above, it isn't a rule violation.

Not worth repeating this list elsewhere — one clear place beats a stale copy in five files.

## Core design decisions

**Country list — full ISO 3166-1 (249 entries), not just the 195 sovereign states.**
Dependent territories (French Polynesia `PYF`, Puerto Rico `PRI`, Greenland `GRL`, etc.) get their own alpha-3/alpha-2 code and flag, distinct from their parent state — matching how a "pick your country" menu should actually work (see the `PYF` example — separate from `FRA`, even though it's politically part of France).

**Region-splitting rule (the `governanceType` field):**
| governanceType | Regions | Example |
|---|---|---|
| `federal` | **Every** first-level unit — each state/land/province/republic/territory gets its own region file (real ISO 3166-2). No selection, no grouping. | US, Germany, Switzerland, Canada, Brazil, India, Australia |
| `unitary-large` | Cultural regions (real ISO 3166-2), selected by the coverage triggers below | France, Italy, Poland, Spain, Japan, China, UK, Ukraine |
| `unitary-small` | None — a single synthetic region | Lithuania, Estonia, Georgia, Uruguay |
| `dependent-territory` | None — a single synthetic region | all 54 non-sovereign ISO 3166-1 entries (no exceptions) |

A country is classified "unitary-large" when it meets at least 2 of 3 criteria: population >20-25M, officially recognized regional/minority languages, or a widely recognized cultural-historical regional identity.

This is a real invariant, not just a convention some countries happen to follow: `federal`/`unitary-large` always means `hasSubdivisions: true` and `iso3166_2_prefix` equal to `alpha2`; `unitary-small`/`dependent-territory` always means `hasSubdivisions: false` and `iso3166_2_prefix: null`. `scripts/validate.py` checks all four fields agree with each other on every country file.

**Every country always has a `distinct-regions[]` array with exactly one `code: WHOLE` entry** — even countries with real, curated regions (e.g. `FRA` has `FR-BRE`, `FR-PAC` **and** `WHOLE`). The `WHOLE` file holds generic, national/symbolic-level content (not tied to a specific region) and is used as the fallback when the admin unit found by IP geolocation isn't one of the curated ones (e.g. a visitor from Île-de-France, before an `FR-IDF` file exists) — so the site always has something to show, instead of misassigning the visitor to an arbitrary curated region. This way every region-level field (climate, landmarks, cuisine, sports, religion, clothing, entertainment) is always read from the same path — the consumer (the site) never needs separate logic for "does this country have regions or not." For a `federal` country, `WHOLE` is a fallback for data that isn't finished yet, not a substitute for a state: the target is one file per federal unit, and a visitor from a real state should never be answered with "you're from the country" once that state's file exists. For a `unitary-large` country the list is genuinely selective — only the regions that diverge (see below) — e.g. `FRA` currently has 2 of ~18 real French regions filled in (plus `WHOLE`).

**`iso3166_2_prefix`** — equal to `alpha2` when `hasSubdivisions: true` (because ISO 3166-2 subdivision codes are built from alpha-2, not alpha-3, e.g. `FR-BRE`, not `FRA-BRE`), otherwise `null`.

### Which subdivisions must be curated (the coverage floor)

The rule depends on `governanceType`, and the two cases are different in
kind, not in degree.

**`federal` — every first-level unit, no exceptions, no test.** A federal
state, province, land, canton, republic, union territory or federal
district is legally its own entity: it has its own legislature or
administration, its own laws on things this dataset models (trading hours,
sales tax, holidays, official language), and — the reason this project
exists — its people identify with it. Someone from Kerala says they are
from Kerala; someone from Texas, from Texas; someone from Tatarstan, from
Tatarstan. An AI that answers them with the national `WHOLE` file is telling
them "you're not from your state, you're from the country", which is
exactly the failure this dataset is meant to prevent. So:

- Every first-level ISO 3166-2 unit of a federal country gets its **own**
  `distinct-regions[]` entry and region file. One unit, one file.
- No selection test applies. Do not ask whether a state "diverges enough";
  being a federal unit is the divergence.
- No grouping. A file that covers several states through a multi-code
  `adminUnitCodes[]` list (e.g. `NGA`'s `NG-N` covering eleven northern
  states) is a coverage gap for each of those states, not coverage.
- The only exception is the sibling-entry case below (a unit that already
  has its own separate country entry, like `US-PR` → `PRI`).

This is stated this bluntly because an earlier version of this section
applied the trigger test below to federal countries too, and it produced
exactly the wrong behavior: Indian union territories and Russian oblasts
were judged "non-diverging" and left out, and a union territory that had
been curated (`IN-CH`, Chandigarh) was removed again during an audit because
"it fires no trigger". That was wrong twice over — the unit is a federal
unit, and a federal unit legislates in its own right, so even the old
trigger 3 should have fired for it. If you find yourself reasoning about
whether a federal unit "needs" a file, stop: it does.

**`unitary-large` — selected by divergence.** A unitary country's regions
are administrative subdivisions of one legal system, and many of them do not
differ in anything a consumer would act on. For these, which regions get
curated is decided by a test, not by a quota, and the test has a floor as
well as a ceiling.

**Floor (unitary-large only) — a first-level subdivision MUST be curated if
any of these is true of it** (each one is a documented fact you can look
up, not a judgment call):

| # | Trigger | Why it forces a region file | Fields it lands in |
|---|---|---|---|
| 1 | It has an **official, co-official, or statutorily recognized regional language** the country as a whole does not have | An AI addressing this user has a different language available to it than the country default | `name.local`, `languageUsage`, `communicationStyle` |
| 2 | Its **plurality religion differs from the country's** plurality religion | Different holidays, rest days, dress norms, food restrictions | `religions`, `businessRhythm`, `traditionalClothing`, `traditionalDishes` |
| 3 | It **legislates in its own right** on something this dataset models (trading hours, consumer protection, sales tax rate, data protection, official language) | The legally correct answer differs from the national one | `businessRhythm.sourceIds`, and the country-level `legalConstraints` entry must say so |
| 4 | It is in a **different time zone** from the country's primary zone | Scheduling, delivery windows, "open now" | `timezones` |
| 5 | Its **Köppen main class differs** from the country's dominant class | Seasonal content is wrong otherwise — a `seasonCalendar` built for the capital misfires here | `climates`, `seasonCalendar`, all seasonal lists |

For a unitary-large country, a subdivision that triggers none of these does
**not** need its own file — `WHOLE` genuinely covers it. That is the
ceiling. (It never applies to a federal unit — see above.)

**The two halves are equally binding.** For a unitary-large country,
curating a non-diverging subdivision is a defect, and leaving out a
diverging one is *also* a defect of the same severity. Before any floor
existed the guidance only pointed one way ("would rather under-split"), and
every large country converged on 3-6 curated regions regardless of how many
of its subdivisions actually diverged: `CHN` had 4 of 34 while curating none
of its five autonomous regions — precisely the units that diverge in
language, script, and religion; `GBR` had 3 of 4, the missing one being
Northern Ireland, the only one with its own legal system (trigger 3). (For
federal countries the same era left `RUS` at 4 of 83 and `IND` at 6 of 36 —
which the federal rule above now makes impossible to repeat.)

**Selection starts from the full list, never from a shortlist.** For a
unitary-large country the procedure is: enumerate every first-level
subdivision → test each one against the five triggers → curate the ones
that fire. It is not "pick the capital, the biggest city, and the largest
economies," which produces a plausible-looking set that systematically
misses exactly the places that diverge most.

**Exception: a unit already covered as its own country entry.** A handful
of first-level ISO 3166-2 subdivisions are dependent territories that this
dataset already gives a full, separate `data/countries/<ALPHA3>/` entry —
per the "full ISO 3166-1 coverage, dependent territories included as their
own entries" rule at the top of this file. `CHN`'s `CN-HK` and `CN-MO`
(Hong Kong, Macao — already `HKG`, `MAC`) and `CN-TW` (Taiwan — already
`TWN`); `FRA`'s twelve overseas collectivities (`FR-971`/`972`/`973`/`974`/
`976`, `FR-BL`/`MF`/`NC`/`PF`/`PM`/`TF`/`WF` — already `GLP`/`MTQ`/`GUF`/
`REU`/`MYT`/`BLM`/`MAF`/`NCL`/`PYF`/`SPM`/`ATF`/`WLF`); `USA`'s six outlying
areas (`US-AS`/`GU`/`MP`/`PR`/`UM`/`VI` — already `ASM`/`GUM`/`MNP`/`PRI`/
`UMI`/`VIR`). These do not get a *second* file as a region of their parent —
that would duplicate, not add, content — and they are not an open gap in
the parent's coverage either: they are covered, just as a sibling country
entry rather than a `distinct-regions[]` file. `scripts/region_coverage.py`
knows this list and reports them as covered, not missing; `regionCoverage.
totalUnits` still counts them (it is the real ISO total), but `gapReason`
should not name them as outstanding work. This is a closed, verified list,
not a pattern to extend by guessing — a subdivision only belongs on it if
a `data/countries/<ALPHA3>/` entry for it genuinely already exists.

### Coverage is declared, never implied

Every country with `hasSubdivisions: true` carries a `regionCoverage` block
stating which subdivision tier it is curated at, how many units exist at
that tier, and — when not all required units are covered — which are still
missing.

```yaml
regionCoverage:
  tier: first-level          # first-level | second-level
  totalUnits: 26
  status: partial            # complete | partial
  gapReason: "4 of 26 cantons curated (CH-ZH, CH-GE, CH-TI, CH-GR). CHE is
    federal, so all 26 are required; the other 22 are queued. Tracked in
    TODO.md."
```

`tier` records which ISO 3166-2 level the country is curated at. Almost
always `first-level`; `second-level` is for countries where the meaningful
unit sits one level down — `UGA` curates districts (`UG-102` Kampala)
because Uganda's four first-level entries are broad statistical regions.
Declaring it keeps the count comparable to what is actually curated, and
turns the choice of tier into something a reviewer can see and question
rather than something inferred from the codes.

What `status: complete` means depends on `governanceType`:

- **federal** — every first-level unit has its own `distinct-regions[]`
  entry (sibling-entry units excepted). `scripts/validate.py` enforces this
  mechanically: a federal country cannot declare `complete` while its entry
  count plus its sibling-covered units falls short of `totalUnits`.
- **unitary-large** — every subdivision that fires a trigger has a file (not
  that every subdivision has one). Only an audit can confirm this.

`status: partial` requires a `gapReason` — for a federal country, how many
units are still missing; for a unitary-large one, which trigger is unserved.

This exists because the failure it prevents is *silence*. A missing region
produces no error, no empty field, no broken reference — `WHOLE` quietly
answers instead, and the dataset looks finished. Validation, review, and
audit all inspect what is present; none of them can see what was never
written. A declared, validated count is the one thing that makes an absence
visible to a mechanical check and to a reviewer scanning a diff.

**A partial example is not a standard to copy.** `FRA` (2 of 18) and `CHE`
(4 of 26 — and CHE is federal, so all 26 are required) were built as shape
demonstrations while the schema was still being designed. They are correct
illustrations of *structure* and incorrect illustrations of *coverage*;
their `regionCoverage` says so. Copy the file layout from them, never the
region count.

**`climates[]`** — a deliberately free-form list of Köppen codes with a description (`{koppenCode, description}`), not tied to specific months/seasons. That's enough for a general picture of the region (several climate zones can occur in one region, e.g. `FR-PAC` has both Mediterranean and Alpine climate). If a more precise link is needed in the future (e.g. "what's the climate in this specific month"), that will be a separate, stricter field — the current one is left as-is so it doesn't complicate the simple case.

## IP geolocation mapping (`adminUnitCodes`)

Every `distinct-regions[]` entry in `country.yaml` (when `hasSubdivisions: true`) has `adminUnitCodes[]` — a list of ISO 3166-2 codes that the IP geolocation result is matched against to find our curated region. This will usually be the same as the `code` value, but allows multiple codes if the curated region spans more than one official administrative unit.

Practical flow: IP → geolocation DB returns `{countryCode, subdivisionCode}` → `resolve_region(countryCode, subdivisionCode)` (see `usage_examples/python/get_data_by_ip.py`) finds the matching `distinct-region` file. Three possible outcomes (the `matchedBy` field):
- `"adminUnitCode"` — an exact match with a curated region (e.g. `FR` + `BRE` → Brittany).
- `"whole-country"` — a country with no real regions (`hasSubdivisions: false`); `WHOLE` is the only/primary content.
- `"whole-country-fallback"` — the country has real regions, but this specific admin unit isn't documented yet (e.g. Île-de-France, before an `FR-IDF` file exists) — the resolver **does not** return an arbitrary curated region (that would be wrong, e.g. showing Brittany content to a Paris visitor), it uses the generic `WHOLE` file instead. The site may (but doesn't have to) flag this case specifically in the UI (e.g. "showing general France info").

### Supported GeoIP sources

The project is set up to work with geolocation sources that (a) give region/subdivision level for free (not just country) and (b) allow commercial use without an extra paid license for a site's own internal use:

| Source | Cost | How to use | Region field | License |
|---|---|---|---|---|
| **MaxMind GeoLite2 City** | Free | `.mmdb` file, read locally | ISO 3166-2 subdivision code — but bare, missing the country prefix (e.g. `BRE`, not `FR-BRE`; see `adminUnitCodes`'s schema description) | Requires a free account + license key; free for commercial use for a site's own internal purposes, just not for reselling/repackaging the DB itself |
| **DB-IP Lite (City)** | Free | `.mmdb`/CSV, updated monthly | Region **name** only (e.g. "Massachusetts"), not a code — DB-IP's paid "IP to Location" tier adds a `stateprov_code` column; the free Lite tier doesn't have one, in either format | CC BY 4.0 — commercial use allowed, attribution required |
| **IP2Location LITE (DB3)** | Free | CSV/BIN, local | Region **name** only (e.g. "Massachusetts"), same normalization need as DB-IP Lite | Its own LITE license, commercial use allowed |

Deliberately **not included**: `ip-api.com` (free tier is non-commercial use only) and `ipinfo.io` Lite (free, but country-level only — region requires the paid Core plan).

### Fallback when detection fails

`resolve_region()` **never guesses a default country/region** — if it doesn't get a country code at all (GeoIP failed: private/bogon IP, VPN, DB miss) or the code given isn't one of the 249 ISO 3166-1 entries in this dataset, it raises `UnknownLocationError` (a `LookupError` subclass). This is a **deliberate, expected** signal, not a bug — deciding what to show in that case (generic/international content, a default language, etc.) is up to the calling application, not this library.

Recommended layered strategy before hitting `UnknownLocationError`:
1. The primary region/city-level GeoIP DB (one of the three above).
2. If that DB doesn't find the IP, or only returns a country with no region — try the **`GeoLite2-Country`** (not City) database: since it needs less precision, its IP block coverage is broader than the City version. If you're behind Cloudflare, their `CF-IPCountry` HTTP header is an even simpler, zero-dependency option for the same purpose.
3. If even that fails — `resolve_region()` raises `UnknownLocationError`, and the site decides for itself.

Only MaxMind hands back something that's already a code — prefix it with `alpha2` and you have the full ISO 3166-2 value `adminUnitCodes` expects. DB-IP Lite and IP2Location LITE both give a region **name** instead (verified against their actual CSV specs, not just their marketing pages — this is a real difference in implementation cost, not a detail to gloss over): matching that to an ISO 3166-2 code needs a name→code lookup table (e.g. `pycountry`'s subdivision data, or a small hand-built map for the countries this dataset actually curates), not just a string prefix. MaxMind and DB-IP both use the `.mmdb` format (different content schemas though: MaxMind needs the `geoip2` library, DB-IP needs a more generic `.mmdb` reader, e.g. Python's `maxminddb`, not `geoip2`); IP2Location uses its own CSV/BIN format with its own reader library (an `IP2Location` package for the relevant language). `usage_examples/python/get_data_by_ip.py` currently accepts an already-parsed `{countryCode, subdivisionCode}` pair — the actual DB-reading (and, for two of the three sources, name-to-code normalizing) layer isn't wired in yet; we'll add it once you decide which of the three to use first.

## Determining the current season (`seasonCalendar`)

**Seasonal fields** (`entertainment`, `traditionalDishes`, `traditionalClothing`) — `season` is a closed `enum`: `spring` / `summer` / `autumn` / `winter` / `dry` / `wet` / `allYear`. Not just the four seasons, because tropical/equatorial regions (e.g. French Polynesia) split by `dry`/`wet`, while temperate regions split by `spring`/`summer`/`autumn`/`winter`; regions without meaningful seasonality get a single `allYear` entry.

Every region file that uses at least one non-`allYear` season also has `seasonCalendar[]` — a map from each season label to the calendar months (1-12) it covers **specifically in that region**. This makes "what season is it right now?" and "what should we show right now?" directly answerable from the data — see `usage_examples/python/get_data_by_ip.py` (the `current_season()`/`current_content()` functions, or `get_data_by_ip()`, which combines the IP→region lookup and season determination into one call):

```
python3 usage_examples/python/get_data_by_ip.py PF --date 2026-01-15
# {"country": "PYF", "regionCode": "WHOLE", "matchedBy": "whole-country", "season": "wet",
#  "content": {"entertainment": ["Indoor va'a training season"], "traditionalDishes": [...], "traditionalClothing": [...]}}
```

Months are given directly (rather than via a hemisphere flag + a general rule), because that's the only way to correctly handle both the hemisphere flip (French Polynesia's "dry" season runs May-October, which calendar-wise coincides with the Northern Hemisphere's summer/autumn — verified via Tahiti Tourisme) and tropical dry/wet seasons, which don't follow any simple hemisphere rule at all. `scripts/validate.py` checks that a region's `seasonCalendar` months form a complete, non-overlapping partition of the 12 months, and that every season actually used has a calendar entry.

**Same "never guess" rule as `resolve_region()`**: if a region has no `seasonCalendar` (because all its seasonal values are `allYear`, or the calendar just hasn't been filled in yet), `current_season()` raises `NoSeasonCalendarError` rather than guessing a season. `current_content()` in that case simply returns only the `allYear` content (no error) — a missing calendar doesn't mean there's nothing to show, only that there's nothing seasonal to add.

## Language modeling (`languageUsage[]`)

**Language codes — ISO 639-3** (not BCP 47), because many living languages have no two-letter ISO 639-1 code and ISO 639-3 gives every one of them a code. A country's language usage is kept as one flat `languageUsage[]` list: `(languageCode, domain, speakersShare)` rows, where `domain` is `official` / `locallySpoken` / `foreign`. The language's display name and basic phrases (`commonPhrases`) aren't repeated per country — they're kept once, globally, in `data/languages/<code>.yaml`.

**What `speakersShare` means depends on `domain`:**
- `official` — **always `1.0` for every de jure official language**, no matter how many there are (it's a legal status, not a population measure — so it's never split across multiple official languages, e.g. South Africa's 11 official languages each get `1.0`, not `1/11`). It does *not* mean actual usage — that's captured by a separate `locallySpoken` entry for the same language. `scripts/validate.py` enforces this: any `official`-domain row with `speakersShare` other than `1.0` is a hard error, not just a style note — a bug found by external audit shipped a whole batch of dependent territories with population shares on their `official` rows before this check existed.
- `locallySpoken` / `foreign` — the real share of the population (0–1); entries within a domain don't need to sum to 1 (bilingualism, rounding).

E.g. `PYF`: only `fra` has `domain: official` (per Article 57 of the 2004 autonomy statute — French is the sole official language; Tahitian is legally protected as cultural heritage, but is **not** official). Actual usage is shown via separate `locallySpoken` entries for both languages.

`name.local[]` (on both `country.yaml` and a region file) follows the same "official is a legal-status flag" spirit but isn't identical to it: at country level it's **at minimum** one entry per `languageUsage[]` row with `domain: official` — that part is a hard floor, not a maximum, so a file missing one of its own official languages there is a real `[data]` gap. At region level it's only the language(s) actually used/official **in that specific region**, which for a federal country's subdivisions is very often a strict subset of the country's full list (e.g. `CHE`'s German-speaking `CH-ZH` has one entry, not all four national languages) — except the `WHOLE` fallback, which gets the full country-level list since it represents the whole country generically. "Local" also isn't "official-only" **at either level**: `PYF`'s `country.yaml` and its `WHOLE` file both carry `fra` (official) **and** `tah` (not official, but genuinely, verifiably locally spoken) — a country-level entry for a disclosed, real local language beyond the official minimum is a legitimate addition, not a violation to strip out, as long as it's a genuinely-used local language and not guessed. (A past audit flagged this as ambiguous when three dependent territories carried a locally-relevant-but-non-official language — Danish in Greenland and the Faroe Islands, French in Guernsey — at country level; the resolution above is what settled it: keep it, it's the same pattern as `PYF`.) See `CONTRIBUTING.md`'s Hard rules for the enforced version of this.

**Every statistical entry must have a `sourceId` pointing to an authoritative source.** See "Source grounding" below.

## Source grounding (`sources[]` / `sourceId`)

All statistical fields (`ethnicGroups[].percent`, `languageUsage[].speakersShare`, `religions[].percent`) must have a `sourceId` pointing to an entry in that same file's `sources[]` list — the schema requires this (`required`), and `scripts/validate.py` additionally checks that every `sourceId` used actually exists in that file's declared `sources[]` (a cross-reference, similar to `languageCode` → `data/languages/*.yaml`).

Every `sources[]` entry has: `id`, `name` (the specific document/table's title), `publisher` (the authoritative body), `url`, optional `year`/`accessedDate`, and a **required `note`** — stating precisely *what* was taken from this source (e.g. "ethnicGroups percentages; lit locallySpoken share"). `sources[].id` must also be unique within the file — a duplicate would make `sourceId` references ambiguous about which entry they mean.

**When a cited page disappears, cite an archived copy of the same page.** If a source's `url` no longer shows the cited content (taken down, moved without a redirect, or replaced by a notice, as the CIA World Factbook's country pages were when it was discontinued in 2026), point `url` at a web.archive.org snapshot of that same page, taken on or before `accessedDate` (or the nearest earlier one), keep `publisher` as the original body, and add "archived copy" to the `note`. The figure is still that publisher's, and the snapshot lets anyone check it. If no snapshot shows the cited content, the figure needs a new source, or it goes. A dead URL that a snapshot fixes is a `[provenance]` finding (fix the citation, keep the value), not a reason to remove data.

**Sources should be authoritative, not necessarily the single most "official" document that exists.** A primary official source (a national statistics office, a government ministry, a central bank, the law's own text) is preferred, but a reliable academic, institutional, or secondary source is acceptable when it's genuinely the best one available — as long as `source.note` says so plainly. This isn't a loosening of the bar; it's naming what the actual practice already was: `CHE`'s payment-method-share figures come from an academic Swiss Payment Monitor study (no equivalent central-bank breakdown was found), and `LTU`'s foreign-language figures are cited via press coverage of an official statistics release (the office's own page for that table wasn't directly fetchable) — both disclosed exactly this way in their `note`, not presented as something they aren't.

**A `note` containing "estimate", "approximate", "FLAGGED", or a Wikipedia URL is not itself a violation — read it before flagging it as one.** This has tripped up automated review more than once, so it's worth stating bluntly: a disclosed estimate from a real institution (a Eurobarometer survey, the CIA World Factbook, a national statistics office's own composite figure) is the accepted pattern above, not a rule break, *as long as the `note` says plainly that it's an estimate and roughly where it comes from*. Citing Wikipedia specifically is fine on the same terms — nothing in this file, `CONTRIBUTING.md`, the schema, or `scripts/validate.py` singles it out as banned, and plenty of already-accepted country files cite it as a secondary rendering of a real underlying figure. The next rule (no source at all) is a different, narrower case — don't conflate "the best available source says this is approximate" with "no source exists." What *is* a real problem, and should be flagged: a `publisher` field that names one body while the `url` actually points somewhere else entirely (e.g. `publisher: "National Statistics Office"` with a Wikipedia `url`) — that's misleading provenance, not disclosed estimation, and the fix is to correct the `publisher`/`url` pair to match, not to strip the source.

**When no authoritative source exists at all, the field is left out, not guessed.** Checking the example data turned up a few such cases:
- **France (`FRA`) has no `ethnicGroups` or region-level `religions` fields** — a 1978 law and the Constitutional Council prohibit the state from collecting ethnicity/religion statistics (the INSEE census doesn't ask these questions). The reason is written as a YAML comment in the file.
- **French Polynesia (`PYF`) has no `ethnicGroups` or `religions`** — ISPF doesn't publicly publish exact percentages (ethnic composition), and the last census to record religion was in 1971; the ~38%/38% figures circulating online trace back to a researcher interview, not official statistics.
- These gaps are marked with YAML comments right where the field would be expected — so it's clear it's a deliberate omission, not an oversight.

Checking the data also turned up a real error: an earlier version of `PYF` had `tah` marked as `domain: official`, when under Article 57 of the 2004 autonomy statute only French is official — this has been fixed.

### Rule: every deliberately omitted field gets a comment

Every `region.schema.json` field beyond `code`/`name` (as well as `country.schema.json`'s `ethnicGroups`) is **optional** — a deliberate design choice, not sloppiness: not every country/region has a distinctive traditional costume, a unique animal species, or officially recorded religion/ethnicity statistics (see the `FRA`/`PYF` examples above). The schema allows this without errors — the field is simply not written.

**But every case where a field is deliberately left out (not just "haven't gotten to it yet") needs a YAML comment above that spot, explaining why** — see the pattern in `FRA/country.yaml`, `FRA/distinct-regions/*.yaml`, `PYF/country.yaml`, `PYF/distinct-regions/whole.yaml`. This distinguishes "the data doesn't and can't exist" from "the data just hasn't been collected yet" — the latter needs no comment, the field will simply be filled in later.
