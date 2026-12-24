# P&L by direction — design record (SD 0206)

Status: live since 2026-07-24; fixed fractional splits + `[ანგარიშის კოდი (P&L)]` added
2026-07-28 (`330d2ce`); **retail split into 3 stores + single-wave allocation DEPLOYED and
verified 2026-07-31** (`31ef5f3`; same day: displayed departments blanked outside retail,
`5065640`, and `[მიმართულება]` made a sort-ranked dual in `SD 0301`, `63f70b5`). The old
`საცალო` sheet column has been deleted — the *Deployment order* section below is historical.
**Match-key departments normalised 2026-08-03** — the sheet was re-authored with mapped
(normalised) department names, so the key, the `საწყისი` field and the display now all carry the
normalised name; see *Name matching*. **Same day, all deployed and user-verified working**:
`vPLEnd` hides the previous month until the 6th (until the 10th 2026-08-07…09-02, until the **5th** since 2026-09-03); the
**budget** went live (see *Budget*);
deletion-marked articles excluded from rank/hierarchy/budget leaf map (extraction re-run done).
**Budget article map made leaf-priority 2026-08-04** — a plan row on a group-only article name
now resolves to that group node instead of landing unmatched (see *Budget*).
**Budget `PLDate` `Floor()`ed 2026-08-05** (`85525b5`, user-verified: survives partials) — bare
`Date#` text-dual dates poisoned the composite key/`DateForConnect` for future months, which
vanished on every partial reload; same commit `Add`-prefixed `SD 0401`'s non-bridge
`AllDatesSD` blocks (plain LOADs are skipped on partials).
**Department → location rollup 2026-08-07** — new `MapЛокацияПодразделенияПЛ` (Qlik Matching
Location tab; **from 1C `СтруктурныеЕдиницы.Локация` since 2026-10-01, pushed, awaiting verification**) applied ON TOP of name normalisation, but ONLY on the displayed unit and the
retail COGS baskets (fact and budget); the match key and the `საწყისი` field stay on the
pre-location normalised name, so sheet matching is untouched. See *Location rollup*.
**Displayed departments un-killed outside საცალო, same day (2026-08-07)** — non-store buckets,
`'მიმართულების გარეშე'` and non-retail sales-injected rows now show the **incurring**
department as a LABEL, through the SAME chain as retail (normalisation + location, year-gated);
allocation, keys, baskets and the `საწყისი` field itself are untouched. See *Department on
allocated rows* / *Departments*.
**Store gate removed, same day (2026-08-07)** — `vPLRetailStores` is gone. Matching-sheet
columns auto-load (`LOAD *`) and the header is parsed at the first hyphen:
`მიმართულება - განყოფილება` → that bucket; hyphen-free → direction only; direction part
validated against the direction list (since 2026-10-05 the 1C enum `НаправленияПокупателей`;
`SET vPLMatchingDirections` before), others ignored. The COGS basis covers EVERY
retail location (was: 3 ELV stores only; ELE etc. retail COGS re-enters the basis, so
direction totals shift). Renaming or adding a საცალო location needs no script edit: the
location (1C attribute `Локация` since 2026-10-01; the Location tab before) + matching column header. See *Assembly* / *Matching sheet semantics* /
*COGS basis*.
**All-bucket sheet + even dynamic fallback, same day (2026-08-07, last push)** — the live
sheet now names a location in EVERY column (ლოგისტიკა/ადმინისტრაცია included) and locations
were renamed to short names (ბათუმი, აგლაძე, ალექსეევკა, ლილო, ელიავა, ალექსეევკა
(ადმინისტრაცია); Location tab gained an `ELV_ადმინისტრაცია` row). The COGS basis is
(direction, location) for დისტრიბუცია/კორპორატიული/საცალო alike; a dynamic month where no
marked bucket has COGS splits **evenly (1/N)** across the marked buckets instead of falling
to `'მიმართულების გარეშე'`; dynamic money on ლოგ/ადმ buckets takes the AS_IS variant groups.
See *Assembly* / *COGS basis*.
**Project-sales department 2026-09-17, deployed and user-verified** (`c3180a8`) — its sales are
`კორპორატიული` already on the sales fact (document-level override, `docs/direction-plans.md`),
so P&L inherits the direction; P&L itself only excludes project COGS from the share basis.
Budget applies both rules. **Widened 2026-09-30, pushed, awaiting full reload + verification:** two project departments
(ELV + ELE) plus a project warehouse, and the P&L sales department comes from the same
`SD 0002` map as the direction. See *Project-sales department*.
Script: `SD 0206. Reg. PL Directions 24.qvs` (daily/24 only).
Source 1C analyst query the register+journal logic reimplements: [pl.txt](pl.txt).
Extraction queries: `_ElvareAnalytics.txt` (ДоходыИРасходы register, ВидыСчетовPL catalog
incl. Порядок, ПодразделенияЗатратДоходовСчетов, НаправленияДеятельности, ВидСчетаPL column
on the management chart of accounts).

## Fact

`РегистрНакопленияДоходыИРасходы` — standalone fact keyed
`orgGUID | 'PL' | date | 0 | direction` (`[ორგანიზაცია_კონტრაგენტი_პერიოდი_ნაშთია]`,
contractor segment is the literal `'PL'`). Grain: org × day × bucket (direction + location —
the sheet column's dept part; hyphen-free columns give an empty bucket department) × article
× account.
Measures: `[შემოსავალი (P&L)]`, `[ხარჯი (P&L)]`, `[თანხა (P&L)]` (= revenue − expense).
Audit attributes: `[ანგარიშის დასახელება (P&L)]` + `[ანგარიშის კოდი (P&L)]` (empty code = GUID
not in the chart of accounts), `[მუხლი (P&L)]` (**`Null`** = account has no ВидСчетаPL — test with
`IsNull()`, not `Len(Trim(…)) = 0`; the match key still uses `''` there so the key does not change),
`[დამატჩებულია (P&L)]` (`'არა'` = key absent from the sheet), `[წილები დაბალანსებულია (P&L)]`
(`'არა'` = fractional weights don't total 100%), and
`[სტრუქტურული ერთეული (P&L, საწყისი)]` (the raw department — what the sheet must contain).
Those separate the distinct "unmatched" causes, which otherwise look identical.
Its bridge block in `SD 0301` is deliberately UNguarded — it re-scans the persisted fact on
every partial reload and rebuilds identical keys, so fact-side changes need no bridge edits
as long as the key recipe is preserved.

**Data window**: lower bound
`vPLStart = RangeMax(YearStart(YearStart(vNow)-1), MakeDate(2026,1,1))` — current + previous year,
but never earlier than 2026. Both conditions stay: 2026-01-01 in 2026, 2027-01-01 in 2028, so the
window never exceeds two years. Upper bound `vPLEnd`, exclusive — since 2026-08-03, threshold
moved from the 6th to the 10th on 2026-08-07 and to the 5th on 2026-09-03 (`Day < 5`):
`MonthStart(reload date)` from the **5th** of the month onward, `MonthStart` of the *previous*
month on days 1–4. The current month is still
being closed in 1C, and the previous month's closing itself runs into the first days of the new
month, so the previous month appears in the fact only from the 5th; before that the last month
is two months back.
All four entry points cut at both bounds: register pass, both journal passes, and the
sales-injection staging (which previously had no lower bound at all).

Same formula as the calendar's `[Year SD (ბოლო 2 წელი, 2026+)]`, so the filter and the data window
agree by construction.

**Budget rows are exempt from the window** — the budget (see *Budget* section below) deliberately
covers future months of the current year; neither `vPLStart` nor `vPLEnd` applies to it.

`vPLStart` is deliberately a **separate variable** from `vPLDeptFrom` (the department cut-off).
Same date today, expected to diverge — do not collapse them.

The COGS-share table derives from `ПродажиДляПЛ`, which carries the same window — so shares
exist for exactly the months the fact can reference.

## Assembly (single-wave allocation into final buckets, 2026-07-31)

Allocation targets are **buckets** = (direction, department). A sheet column header is parsed
at its **first hyphen**: `მიმართულება - განყოფილება` → bucket (direction, department);
a hyphen-free header → bucket (direction, ''). The direction part must be a value of the 1C
enum `НаправленияПокупателей` (`MapНаправлениеМатчингПЛ`, built in `SD 0206` from the 30-min
enum QVD; since 2026-10 the enum holds all five: საცალო, დისტრიბუცია, კორპორატიული, ლოგისტიკა,
ადმინისტრაცია) — any other column is ignored. In the
live sheet EVERY column carries a location — `საცალო - ბათუმი`, `დისტრიბუცია - ალექსეევკა`,
`ლოგისტიკა - ალექსეევკა (ადმინისტრაცია)` etc. — so a bucket is always (direction, location);
there is no privileged store list. The two-layer "direction first, then departments within it
by COGS" composition is **gone**.

The three sheet-driven parts read the same staging (`ПЛСтейджинг2`), guarded by key-marker maps
(`MapКлючФиксПЛ` / `MapКлючДинамПЛ` / `MapКлючМатчПЛ`). A **mixed row** (numbers +
`დინამიურად`) deliberately flows through BOTH (a) and (b) — the shares are complementary and
sum to 1:

1. **(a) Fixed part** — every numeric cell becomes one row per its bucket, amount ×
   `[_ფიქს წილი (P&L)]` (`ФиксДолиПЛ`, joined on the match key). No month/COGS dependency —
   a 100% cell is just the single-cell case. Weight semantics: absolute on mixed rows with
   sum < 100%, normalized by the row's own sum otherwise.
2. **(b) Dynamic part** — `დინამიურად`-marked buckets only (`ДинамНаправленияПЛ` keeps WHICH
   column held the mark — the old marker map discarded that): amount × remainder
   (`MapДинамОстатокПЛ`: 1 − numeric sum; 1 on number-free rows) × the bucket's monthly COGS
   share renormalized over the marked subset (`ДинамДолиНормПЛ`, joined on key + month).
   A month where no marked bucket has a share splits **EVENLY (1/N)** across the marked
   buckets (the `…Ровно` fan blocks) — this is also the only way ლოგისტიკა/ადმინისტრაცია
   buckets, which never have a COGS basis, receive dynamic money. Dynamic rows landing on
   ლოგ/ადმ buckets take the `LOG_AS_IS`/`ADM_AS_IS` variant group like fixed allocations, so
   the redistribution variants re-spread them too.
3. **(c) Unmatched key** — no sheet row at all: exploded over the month's FULL basis —
   (direction, location) cells (`ДолиСебестоимости`) — flagged `[დამატჩებულია (P&L)] = 'არა'`;
   a month with no basis stays whole on `'მიმართულების გარეშე'`.
4. **Sales injection (revenue + COGS)** — unchanged mechanics: register/journal rows on the
   directions' revenue/COGS accounts are excluded (per account|registrar pairs that actually
   occur in the sales fact) and replaced by rows built from the sales fact, direction per
   document; internal/non-core/direction-less sales fall back to `'ლოგისტიკა'` (project-sales
   rows arrive already `'კორპორატიული'` from the sales fact — see *Project-sales department*). Their real
   department is displayed on **every** direction since 2026-08-07, one chain for all
   (normalised + location-mapped, year-gated; 2026-07-31…08-07 it was blank outside retail);
   the raw field keeps the real department always, and the injection grain is unchanged
   (still grouped by the real department GUID).
5. **Journal side** (within a–c above): Управленческий ledger rows not covered by the
   register, via anti-join on registrar + the three filter branches from pl.txt
   (income/expense types on Операция; account-group codes 6–9 on ВводНачальныхОстатков;
   loan-interest codes 6–9 on ПриходнаяНакладная); credit side enters with flipped sign.

**Department on allocated rows = the bucket's location** (the sheet column's dept part), on
every direction. Rows with no bucket department — hyphen-free columns,
`'მიმართულების გარეშე'`, no-basis months — show the **incurring** department instead,
through the same display chain (normalised + location-mapped, gated by `vPLDeptFrom`); in the
script that fallback is simply the staging display field, so there is exactly ONE display
recipe.
⚠ The incurring-department fallback is a **label, not an allocation**: every piece of such a
source row carries the same department. Per-direction totals are unaffected by display
either way. The pre-location `ELV_…` unit names survive only in
`[სტრუქტურული ერთეული (P&L, საწყისი)]` (normalised since 2026-08-03) — the display shows
short location names.

**COGS basis** (`ДолиСебестоимости`): month × (direction, location) share of
`[თვითღირებულება (გაყიდვები)]`, same exclusions as `შიდა_და_არაძითადები_ფილტრი`.
დისტრიბუცია, კორპორატიული and საცალო are ALL bucketed by the location-mapped department name
— every (direction, location) cell with COGS gets a basket; rows whose location resolves
empty are dropped. The project-sales departments (`MapПроектноеПодразделение`, `SD 0002`) are
excluded from the basis entirely — so the `კორპორატიული - პროექტები` bucket never has a basis. ლოგისტიკა/ადმინისტრაცია have no basis (the sales-fact 'ლოგისტიკა'
direction is an internal/non-core fallback, deliberately excluded) — their buckets receive
dynamic money only via the even split. A (direction, location) cell can receive unmatched-key
spread even without a sheet column of its own.

## Internal / non-core filtering (2026-07-28)

Sales sheets filter with `[Internal (კონტრაგენტები)]={'არა'}, [არ არის ძირითადი (ნომენკლატურა)]={'არა'}`.
The P&L fact now carries its own equivalents so P&L measures can be filtered the same way
instead of the exclusion being hardcoded:

| Row origin | `[Internal (P&L)]` | `[არ არის ძირითადი (P&L)]` |
|---|---|---|
| sales injection (revenue + COGS) | real value from the sales fact; grain extended by both | real value from the sales fact |
| register / journal (fixed part, dynamic part, unmatched) | account-derived — see below (was `'არა'` until 2026-07-29) | `'არა'` — such rows are never non-core, so the standard filter keeps them |
| allocation-variant copies | carried through from the source row | carried through from the source row |

⚠ **The names deliberately differ from the sales-side fields.** `[Internal (კონტრაგენტები)]`
lives on `BridgeTableOrgDate` (`SD 0301`) and `[არ არის ძირითადი (ნომენკლატურა)]` on the items
dimension (`SD 0102`). Reusing either name on the P&L fact would give it a second shared field
with a table it already associates to → synthetic key / circular reference (the single-
attachment-point rule in CLAUDE.md). Hence `(P&L)`-suffixed twins, per the per-fact suffix
convention. Consequence: P&L measures need their **own** modifier, e.g.
`{<[Internal (P&L)]={'არა'}, [არ არის ძირითადი (P&L)]={'არა'}>}` — the sales variable
`შიდა_და_არაძითადები_ფილტრი` will not reach P&L rows.

**The COGS-share basis stays script-filtered** (`ДолиСебестоимостиPre`, internal + non-core
excluded). Shares are a script-time aggregate that must sum to 1 so every allocated row is
distributed in full; making them respond to selections would change the P&L expense total
whenever a contractor or item filter moved. The basis already matches the filter users apply,
so a filtered P&L and its allocation weights agree.

Note the direction rule sends internal / non-core / direction-less sales to `'ლოგისტიკა'`, so
filtering both flags to `'არა'` shrinks ლოგისტიკა — that is the intended parity with sales,
not a bug.

### electric arrives already `კორპორატიული` (2026-08-06)

The org-level override lives on the sales fact in `SD 0201` (design record:
`docs/direction-plans.md`), upstream of every rule here, so `SD 0206` was not touched. Intended
consequences:

- the internal / non-core / direction-less → `'ლოგისტიკა'` fallback still runs **on top** of the
  override — those electric rows go to ლოგისტიკა, not კორპორატიული;
- electric's COGS now joins the `კორპორატიული` bucket of the 5-bucket monthly basis, so the
  dynamic shares and **all direction totals move**. Judge only after a full reload;
- `[მიმართულება (P&L, საწყისი)]` carries the overridden value — it is raw relative to the P&L
  direction rule, not to 1C.

### Project-sales department (2026-09-17)

The **direction** part is not a P&L rule: it is a document-level override on the sales fact
(`MapПереопределениеНаправленияДокумента`, `SD 0002`, applied in `SD 0201` — design record in
`docs/direction-plans.md`). P&L reads `[მიმართულება (გაყიდვები)]` already overridden, exactly
like electric, so:

- the internal / non-core / direction-less → `'ლოგისტიკა'` fallback still runs **on top**;
- `[მიმართულება (P&L, საწყისი)]` already shows `კორპორატიული` for project sales;
- sales sheets, the global `[მიმართულება]` and P&L agree. Debitors keep the contract direction.

The **department** of a project invoice also comes from `SD 0002`: the same computation that
builds the direction override yields `MapПроектнаяПродажаПодразделение` (invoice → project
department GUID; conditions order unit → invoice department → project warehouse, see
`docs/direction-plans.md`). `ПродажиДляПЛ` takes it first and falls back to the invoice's
`Подразделение` (`MapДокументПодразделениеПЛ`, daily extraction via `SD 0004`). Both project
departments carry the 1C location `პროექტები`, so every project sale —
including one recognised only by its warehouse — shows `პროექტები` in
`[სტრუქტურული ერთეული (P&L)]`. (Until 2026-09-30 P&L re-derived the rule itself from the daily
extraction; one definition now, so direction and department cannot disagree.)

What stays P&L-specific is the **COGS basis**: rows whose resolved department (see
*Sales-sourced rows*) is in `MapПроектноеПодразделение` (GUIDs of units flagged `Проекты` in
1C, `SD 0002`) are excluded in
`ДолиСебестоимостиPre`, so they drop out of all three consumers at once: dynamic
(`დინამიურად`) shares, unmatched-key spread and the LOG/ADM allocation-variant wave. The project
rows themselves stay in the P&L; they just do not pull allocated overhead. Consequence: the
`კორპორატიული - პროექტები` bucket has no basis — it receives money through fixed percentages, or
through the even (1/N) split in a month where no marked bucket has COGS; a `დინამიურად` mark next
to buckets that do have COGS gives it 0 (accepted by the user 2026-09-30).

Budget has no sales fact upstream, so it applies both rules itself (see *Budget*):
project-department sales-article rows get `'კორპორატიული'` and are excluded from
`ДолиСебестоимостиБюджет`; there the unit is looked up in `MapПроектноеПодразделениеПЛ`
(`SD 0004`: the 1C-flagged project units, re-keyed by their **normalised** name),
since budget units are normalised names. Budget has no warehouse — only the department
condition applies.
Expect direction totals and dynamic shares to move on the first full reload.

### `[Internal EEE (P&L)]` (2026-07-29)

A **second, narrower** internal flag, populated the same way per row origin (real value on
sales-injected rows, `'არა'` on register/journal/fractional, carried through allocation copies)
but resolved differently:

- the broad flag comes from the contractor's 1C **additional attribute**;
- `[Internal EEE (P&L)]` is `'კი'` only when the contractor carries the 1C flag
  `Контрагенты.ВнутреннийКонтрагентЭлектромаркета` (QVD `[ელექტრომარკეტის შიდა კონტრაგენტი]`) —
  the group's own companies appearing as counterparties.

The flag is mapped once, `MapСправочникКонтрагентыВнутреннийЭМ` in `SD 0002` (30-min contractor
QVD); a fourth company is a flag in 1C. (Until 2026-10-05: a code list `SET vPLInternalEEE`
— `G_-000931`, `G_-010539`, `G_-002484` — matched through a contractor-code map.)

A contractor that is internal by the broad flag but **not** EEE-flagged is `'არა'` on
sales-injected rows — on that side the two flags are independent, not nested.

**Non-sales rows resolve both flags from the account (2026-07-29).** Register and journal rows
have no counterparty, so neither flag can key off a contractor. Both are instead `'კი'` when the
posting's account — **or any of its ancestors** — carries the 1C flag
`Управленческий.ВнутреннийСчетЭлектромаркета` (QVD `[ელექტრომარკეტის შიდა ანგარიში]`, daily
`_ElvareAnalytics.txt` only; since 2026-10-05 — before, a code list `SET vPLInternalEEEAccounts`):

- `Hierarchy()` over the chart of accounts builds each account's root-to-node path of *GUIDs*;
- the path is exploded one row per ancestor and each ancestor checked against the flagged-account
  map (`MapСчетаEEEФлагПЛ`);
- so flagging a group account covers its whole subtree, while flagging a leaf covers only it.

The parent column on that catalog is `[ექვემდებარება ანგარიშს]` (same one `Accounting 0101`
uses) — not the `Родитель`/`ჯგუფში` names other catalogs use.

Two consequences to keep in mind:

- **On non-sales rows the two flags are identical**, sharing one map and one account flag. They
  diverge only on sales-injected rows. If the broad flag should ever cover more accounts than the
  EEE flag, it needs its own 1C flag and a second map.
- **The two sides are asymmetric by construction** — sales keyed on contractor, non-sales on
  account. A transaction with an EEE company can therefore be flagged on the sales side and not
  on the register side if its account is not flagged in 1C.

⚠ Silent failure: if the QVD column is missing or renamed, every account reads `'არა'` with no
error. Verify by listing `[ანგარიშის კოდი (P&L)]` where the flag is `'კი'` against the accounts
flagged in 1C (the old list: 6150, 8110/19, 7231, 7240, 6170, 7420/10, 7420/11, 8110/18, 8110/15,
8110/17, 8413, 7450/9, 7450/12, 8314, 8192, 5310, 5400).

⚠ Both injection `Group By` lists carry the field. They aggregate, so adding a flag to the select
list without adding it to the grouping fails the reload outright — the same trap applies to any
future per-row attribute on the sales injection.

⚠ Failure mode if the QVD column name or the code format is wrong: `ApplyMap` returns empty and
every row silently reads `'არა'`. Visible as "no `'კი'` bucket at all", not as an error.

## Departments (2026-07-29)

The department is half the matching key, so how it is resolved decides what matches.

### Name matching — shared with the Statement app

`SD 0004` builds `MapСоответствиеНаименованийПодразделенийПЛ` (NAME → NAME) from
`РегистрСведений.СоответствияЗначений`, filtered to type `'EEE განყოფილების ჩანაცვლება'` —
the same register and the same filter the Statement app uses (`Statement 0002`). Applied as
`ApplyMap(map, name, name)`, so an unmatched name passes through unchanged.

⚠ The type filter is not optional: without it every matching type in that register leaks into the
department map. It was once commented out in Statement and had to be re-enabled (`786ad1e`).

⚠ **The old "key raw / display normalised" asymmetry was INVERTED on 2026-08-03.** The Google
Sheet's `[სტრუქტურული ერთეული]` column was re-authored with **normalised** names, so
`ПЛСтейджинг2` now resolves the final unit GUID to its normalised name **once** — a middle
preceding load producing the helper `[_ერთეული სახელი (P&L)]` — and uses it in all three places:
`[_MatchKey (P&L)]`, the display field, and `[სტრუქტურული ერთეული (P&L, საწყისი)]`. The two
sales-injection `საწყისი` sites normalise the same way. The helper never reaches the fact (the
three branch outputs list fields explicitly).

Consequences:

- a **raw** (pre-mapping) name in the sheet is now the mismatch case — that row silently stops
  matching and its fact rows fall through to the dynamic COGS split, with `დამატჩებულია = 'არა'`
  as the only visible symptom;
- names CAN now be copied out of the P&L pivot (or the unmatched report) straight into the sheet;
- two raw departments remapped onto one canonical name merge into ONE match key — the sheet needs
  a single row for them.

One-time invariant break at this deploy: `Sum([თანხა (P&L)])` per `[_MatchKey (P&L)]` and the
`[დამატჩებულია (P&L)]='არა'` list are unchanged **only for departments the mapping register does
not remap**; remapped keys rename/merge once, and their rows — which had been falling through as
unmatched since the sheet was re-authored — match their sheet rows again.

### Location rollup (2026-08-07)

`MapЛокацияПодразделенияПЛ` — a second NAME→NAME layer, loaded in `SD 0206` next to the override
maps. **Source since 2026-10-01: 1C**, not the sheet: department name (`[დასახელება]` of a
structural unit of department type) → its attribute `Локация` → the `Локация` catalog name
(`MapЛокацияНаименование`, shared map in `SD 0002`). Departments without a location are left out of the map and pass
through unchanged; the location must be set on the normalisation TARGET unit, because the key is
the normalised name. (Until then: *Qlik Matching / Location tab*, gid `2024957535`, no longer
read.) Intended content, as in the old tab: distribution/chain-store units collapse into the three ELV branch locations,
both project-sales units (ELV and ELE) map to `პროექტები`, ELE branches map to themselves, any name without a location passes through unchanged
(two-argument `ApplyMap`, no default needed).

Applied **on top of** the normalisation map, but only at:

- the displayed unit `[სტრუქტურული ერთეული (P&L)]` — everywhere, one chain for retail and
  non-retail alike (register/journal staging carries the helper `[_ერთეული ლოკაცია (P&L)]`
  next to `[_ერთეული სახელი (P&L)]`; the allocation branches fall back to the staging display
  field; sales injections apply the chain inline; budget rows use
  `[_ერთეული ლოკაცია (ბიუჯეტი)]`);
- the COGS-share baskets — fact (`ДолиСебестоимости`) and budget
  (`ДолиСебестоимостиБюджет`), all commercial directions — see *COGS basis*.

**NOT applied** to `[_MatchKey (P&L)]` (fact or budget) or to
`[სტრუქტურული ერთეული (P&L, საწყისი)]` — both keep the pre-location normalised name, so the PL
Directions tab keeps matching by the `საწყისი`-level name and needed no re-authoring. Reverse
implication: a unit's sheet row still keys on the original normalised name even though the
pivot now displays its location.

### Sales-sourced rows

Previously `Null()`. Now resolved in the `ПродажиДляПЛ` staging by the same rule 1C uses in
`РасшифровкаБухгалтерии`:

```
Период >= 2026-01-01
  ? (project invoice (SD 0002: order unit / invoice department / warehouse)
       ? its project department
       : document's Подразделение)
  : empty
```

Cut-off: `vPLDeptFrom` at the top of `SD 0206`; the project rule and its department/warehouse
lists live in `SD 0002` (shared with the sales-fact direction override).

### The 2026 cut-off applies to every source, but only to the displayed field

`[სტრუქტურული ერთეული (P&L)]` is empty before 2026-01-01 for **all** sources — register, journal
and sales alike. (2026-07-31…08-07 sales-injected rows additionally blanked it outside საცალო;
since 2026-08-07 it shows on every direction, location-level everywhere.)

`[_MatchKey (P&L)]` is **not** gated: it carries the (since 2026-08-03 normalised) department
regardless of year. That is deliberate — gating the key would change which sheet row a pre-2026
line matches and therefore move money between directions. The cut-off is a presentation rule,
not an allocation rule.

The gate sits at the three display-field sites only (`ПЛСтейджинг2` and the two injection
blocks); normalisation itself is ungated and nothing upstream is year-dependent, so the
normalised value exists for every year on every source. Bucket departments written by allocation
are ungated (see *Department on allocated rows*).

### Two department fields on the fact

| Field | Normalised? | Location-mapped? | Year-gated? | Use |
|---|---|---|---|---|
| `[სტრუქტურული ერთეული (P&L)]` | yes | **yes — since 2026-08-07** | yes — blank before 2026 | display |
| `[სტრუქტურული ერთეული (P&L, საწყისი)]` | **yes — since 2026-08-03** | **no** | **no** | what the Google Sheet needs |

Since 2026-08-03 both fields are normalised. Since 2026-08-07 the display field always carries
the **location-level** name — bucket rows show the bucket's location, bucket-less rows show
the incurring department through the same normalisation + location chain (see *Location
rollup* and *Department on allocated rows*) — while `საწყისი` stays pre-location, ungated,
and is never overwritten by the allocation bucket (the name is historical — it meant "raw"
while the key was raw). Pair `საწყისი` with `[მუხლი (P&L)]` and you have exactly the
`article|unit` the sheet expects — which is what an "unmatched departments and articles"
sheet should show.

⚠ The project department and warehouse names in `SD 0002` are literals — renaming one in 1C
silently disables that condition.

The new staging field is in **both** injection `Group By` lists; they aggregate, so a select-list
addition alone fails the reload.

### Register/journal rows — unchanged

`ApplyMap('MapПодразделенияЗатратДоходовСчетовПЛ', org|account, [_ერთეული (P&L)])` in
`ПЛСтейджинг2` keeps the account register as the **override** and the row's own department as the fallback, so an
empty row department already picks up the account register. Deliberately not inverted.

### Extraction dependency

None of this works until `_ElvareAnalytics.txt` is re-extracted. It gained
`РасходнаяНакладная.Подразделение`, `РасходнаяНакладная.Заказ`,
`ЗаказПокупателя.СтруктурнаяЕдиницаПродажи`, and two new queries
(`РегистрСведений.СоответствияЗначений`, `Перечисление.ТипыСоответствия`).

Note the order reference on the invoice is `Заказ` (→ `[შეკვეთა]`), **not** `ЗаказПокупателя` —
that is the name of the order document itself, not of the attribute pointing at it.

### Verification invariant (historical — the 2026-07-29 change; superseded 2026-08-03)

**Superseded 2026-08-03:** the key is now normalised by design; the one-time invariant break and
the current checks live under *Name matching* above. For the 2026-07-29 change itself the rule
was: `[_MatchKey (P&L)]` is **byte-identical** before and after, so:

- `Sum([თანხა (P&L)])` per direction must be **unchanged**;
- the `[დამატჩებულია (P&L)] = 'არა'` list must be **unchanged**.

Anything that moves means the key was normalised or year-gated somewhere it should not have been.
The only visible differences should be department *labels*: normalised on 2026+ rows of every
source, blank on everything before 2026, and present on 2026+ sales rows where there were
previously blanks.

Column names, confirmed 2026-07-29:

| QVD column | 1C attribute | Document |
|---|---|---|
| `[განყოფილება]` | `Подразделение` | `РасходнаяНакладная` |
| `[შეკვეთა]` | `Заказ` | `РасходнаяНакладная` |
| `[განყოფილება]` | `СтруктурнаяЕдиницаПродажи` | `ЗаказПокупателя` |

Note the first and third share the column name `[განყოფილება]` while being different attributes on
different documents. They live in separate QVDs so there is no collision, but they are easy to
confuse when editing.

⚠ Still assumed: that `ДокументРасходнаяНакладная` is month-partitioned in the ELV batch (loaded as
`-*.qvd`). That one fails loudly if wrong. A wrong *column* name would instead make `ApplyMap`
return empty **with no error** — verify by finding a populated department, not by the absence of a
failure.

## Matching sheet semantics (2026-07-31)

Google Sheet, PL Directions tab. The first two columns MUST be `მუხლი` | `სტრუქტურული ერთეული`
(Crosstable qualifiers — position matters); every further column loads automatically (`LOAD *`)
and its header is parsed at the **first hyphen**: `მიმართულება - განყოფილება` (e.g.
`საცალო - ELV_ბათუმის ფილიალი`) → that direction + that department; hyphen-free →
direction only. The direction part must be a value of the 1C enum `НаправленияПокупателей`;
anything else (`სულ`, strays) is ignored. Direction names contain no hyphen, so the first
hyphen is always the separator; the department part may contain hyphens. Adding or renaming a
column needs NO script change.
`[მუხლი]` is the account's **ВидСчетаPL name**, not the account name.
`[სტრუქტურული ერთეული]` holds **normalised** department names since 2026-08-03 (the sheet was
re-authored; the match key is normalised to agree) — a raw pre-mapping name in this column no
longer matches anything.

⚠ The department part of a საცალო header must byte-match the location name (it doubles as the
COGS-basis join key and is written into `[სტრუქტურული ერთეული (P&L)]` verbatim) — a mismatch
makes that column's dynamic share silently 0 (fixed weights still work but land on a
department name that exists nowhere else). A misspelled DIRECTION part makes the whole column
silently ignored.

Cell semantics per row (key = `მუხლი|ერთეული`):

| Row content | Result |
|---|---|
| numbers only | each cell's bucket gets weight ÷ row sum (60/40 works; a lone `50%` gets 100%); sum ≠ 100% flagged `[წილები დაბალანსებულია (P&L)] = 'არა'` |
| `დინამიურად` only | whole amount split by monthly COGS shares **among the marked columns only** (renormalized over the marked subset); a month with no COGS in any marked bucket splits **evenly (1/N)** among them |
| numbers + `დინამიურად` (mixed) | numbers are **absolute** percentages; the remainder (1 − sum) is split by COGS among the marked columns (even split on no-COGS months). Sum ≥ 100% → numbers normalized, dynamic part 0, flagged `'არა'` |
| no row for the key | split over the month's full basis ((direction, location) cells with COGS), flagged `[დამატჩებულია (P&L)] = 'არა'` |

- Percent-formatted cells arrive as numbers (`100%` → 1) — confirmed in production.
- For **unmatched keys** a month with no basis at all stays whole on `'მიმართულების გარეშე'`
  — it is **not** re-routed to ლოგისტიკა; that fallback exists only in the sales-injection
  direction rule. (For `დინამიურად` rows the even split means `'მიმართულების გარეშე'` no
  longer occurs.)
- `დინამიურად` under ლოგისტიკა/ადმინისტრაცია buckets: no COGS basis ever, so they receive
  dynamic money only in even-split months; such rows join the AS_IS variant groups.
- `[სულ]` is decorative — it is never loaded, so a row that reads 100% across in the spreadsheet
  is no guarantee Qlik honoured it. The flag field is the real check.

Behaviour changes vs the pre-2026-07-31 scheme, worth knowing when editing the sheet:

- a **lone numeric weight ≠ 1** (e.g. a single `60%`) used to fall through to the dynamic branch
  silently; it now allocates 100% to its column, flagged `'არა'`;
- a **mixed row** used to ignore its numbers and go fully dynamic; the numbers now count;
- `1` in two columns still splits evenly (2-weight row), flagged unbalanced (sum = 2).

⚠ **Routing.** Branch guards are the key-marker maps built from `КлючиПЛ`: `MapКлючФиксПЛ`
(has numeric cells), `MapКлючДинамПЛ` (has marks AND a positive remainder), `MapКлючМатчПЛ`
(in the sheet at all — the unmatched branch requires `= 0`). Fixed and dynamic parts of a mixed
key overlap **by design** (complementary shares); everything else must stay mutually exclusive —
widening one guard double counts silently.

⚠ Fractions cannot be done through a mapping table: `ApplyMap` returns one value per key. Hence
the joined weight tables (`ФиксДолиПЛ` on the key; `ДинамДолиНормПЛ` on key + month).

**Deletion-marked articles are filtered since 2026-08-03** (reverses the 2026-07-28 decision —
the catalog turned out to hold deletion-marked duplicates, e.g. `წმინდა მოგება M`-style
leftovers). The extraction now exports `ПометкаУдаления`; `SD 0206` excludes flagged elements
from the **rank** (`МухлиСортПЛ`), the **hierarchy dimension** (`МухлиИерархияПЛ`) and the
**budget name→GUID map** (`MapМухлиИдПЛ` — a deleted duplicate can never capture a
name). The GUID→name map (`MapСправочникВидыСчетовPLПЛ`) is deliberately still UNfiltered, so a
historical posting on a deleted article keeps its article name — it just has no hierarchy row
(levels null, rank falls to the 9999999 default) instead of losing the name entirely.
⚠ Ordering: the script references the QVD column `[ПометкаУдаления]` — re-sync the ELV
zaprosqlik project and re-run the daily extraction BEFORE deploying the script, or the full
reload fails. ⚠ Caveat: if a deletion-marked element is the PARENT of live elements, filtering
it re-roots those children in the hierarchy — 1C-side cleanup (`Замена ссылок`) remains the
real fix for duplicates.

## Department on allocated rows = the bucket (2026-07-31; replaces the 2026-07-30 two-layer scheme)

The 2026-07-30 scheme ("direction first, then departments within it by COGS", two share
flavours, `ДолиДепСтатичноПЛ`/`ДолиДепПоНаправлениюПЛ`) lived for one day and is **gone**.
Allocation lands directly in the final buckets and the department is simply the bucket's:

- every sheet bucket → its column's location (`საცალო - ბათუმი` → ბათუმი, etc.);
- hyphen-free columns and `'მიმართულების გარეშე'` → the incurring-department label (see
  *Department on allocated rows*);
- sales-injected rows show their real department's location on every direction;
- allocation-variant copies take the bucket's location too; a no-share month keeps the
  source direction and department (share 1), so totals hold.

The basis is derived from `ПродажиДляПЛ` rather than the sales fact directly, so the department
is defined exactly once and cannot disagree with what the injected sales rows carry.

⚠ `ПродажиДляПЛ`'s `[_ერთეული (P&L გაყიდვები)]` is a **GUID**, not a name (the project map in
`SD 0002` returns GUIDs for that reason). The share table resolves it to a
**normalised name** immediately, because allocation writes it straight into
`[სტრუქტურული ერთეული (P&L)]`, which holds names everywhere else. Grouping is on the normalised
name too, so two departments remapped onto one count as one for allocation purposes.

⚠ The bucket department is written **ungated** (no 2026 cut-off) — same as the 2026-07-30
behaviour for allocated departments. The cut-off still applies where it always did: the
staging/injection display field for the rows' *own* departments.

**Row count shrinks** vs the 2026-07-30 scheme: the fixed part no longer fans out across a
direction's departments (one row per weighted cell, month-independent), dynamic fans over ≤5
buckets. Note the new fact size on the first reload.

⚠ `[სტრუქტურული ერთეული (P&L, საწყისი)]` is deliberately **not** rewritten — it stays the department
where the cost was incurred (normalised since 2026-08-03) and what the sheet is keyed on. So
"incurred" and "attributed" are two separate visible facts, and the unmatched report keeps working.

⚠ Matching happens **before** allocation, so an allocated row can carry an `(article, department)`
pair that the sheet maps to a *different* direction. Nothing re-matches, so it is not circular, but
anyone reconciling against the sheet must use the `საწყისი` field, not the display one.

## Deployment order (historical — executed 2026-07-31; keep the pattern for future column changes)

The script SELECTs the sheet columns **by name** — a reload against a sheet lacking a listed
column fails outright (and `sync-to-qlik.yml` deploys every push to main immediately, with a
nightly full reload at 00:00 UTC). Any future column change must follow the same sequence:

1. ADD the new columns in the Google Sheet first, keeping the old ones untouched — the deployed
   script only reads columns it names, so every intermediate nightly reload stays green.
2. Push the script change; the next full reload switches over.
3. Verify, then delete the obsolete columns whenever convenient (done for `საცალო` 2026-07-31).

## Allocation variants (გადანაწილების ვარიანტები)

The report supports 4 views: (1) all 5 directions as-is, (2) ლოგისტიკა reallocated onto the
5-bucket COGS basis (დისტრიბუცია, კორპორატიული, and the 3 საცალო stores) by monthly shares,
(3) ადმინისტრაცია reallocated, (4) both.

Implementation — row groups + link table, all inside SD 0206:

- Every fact row carries `[_PL ვარიანტის ჯგუფი]` ∈ COMMON / LOG_AS_IS / ADM_AS_IS /
  LOG_ALLOC / ADM_ALLOC (Latin values on purpose).
- Allocated copies of overhead rows (everything sitting on ლოგისტიკა/ადმინისტრაცია, incl.
  sales-injection fallback rows) are concatenated into the fact: amounts × monthly COGS
  share, direction + composite key rebuilt to the target bucket's direction, the department
  set to the bucket's location (incurring label on bucket-less rows — see *Department on
  allocated rows*), original
  article and attributes preserved, marker `[გადანაწილების წყარო (P&L)]` =
  'ლოგისტიკიდან'/'ადმინისტრაციიდან' ('საკუთარი' on originals). Months with no positive
  shares: one copy stays on the source direction at share 1 — **totals are preserved in
  every variant by construction**.
- A 12-row inline link table (`ВариантыРаспределенияПЛ`) maps `[გადანაწილების ვარიანტი]`
  (dual: Georgian label / number 1–4 for sort) to the group combinations. It attaches to the
  fact at exactly ONE point (the group field) — no circular-reference risk.
- Section access: allocated rows keep contractor `'PL'` → covered by the existing 'PL'
  pseudo-group; no SD 0101 changes.

**App-side contract (critical):**

- Variable `vPLVariant` holds the **label text** (default `ცალ-ცალკე`); radio options are
  the four dual labels.
- Every P&L measure MUST carry the quoted modifier or it double-counts by exactly the
  overhead total (as-is and allocated rows coexist in the data):

  ```
  Sum({<[გადანაწილების ვარიანტი] = {'$(vPLVariant)'}>} [თანხა (P&L)])
  ```

- Quotes are mandatory: set-analysis literals match a dual field's TEXT representation; an
  unquoted number silently matches nothing → empty results.

## Budget (გეგმა) — implemented 2026-08-03

The budget flows through the SAME machinery as actuals, with the budget's own COGS as every
basis. Block sits at the end of `SD 0206`, after the actuals variant wave, before the variant
link table. Supersedes the parked 2026-07-29 design (`pl-budget-parked.md` kept as history).

**Source**: budget workbook (`1VRebtvzdH…`, same one SD 0201/0205 read), one tab per year,
all with the same layout: `Budget` (2026, gid `139208043`) and `Budget 2027` (gid `139208044`).
The gids are a `FOR Each` list in `SD 0206`; every tab is explicitly concatenated into one
staging table, so a new year is one more gid in the list. Qlik rejects `Concatenate` +
`Crosstable` on one statement ("Illegal combination of prefixes"), so each tab is crosstabbed
into a temp table with differently named attribute/data fields (no auto-concatenation) and
then appended by a `Resident` load that names the three fixed columns — a tab with a wrong
header fails the reload instead of vanishing. A month must appear in only one
tab — duplicates are summed. Columns: `მუხლი` | `სტრუქტურული ერთეული` | `მიმართულება` | month columns (header = first day
of month, `YYYY-MM-DD`). Loaded `LOAD *` + `Crosstable(…, 3)` — a new month column needs no
script change, but the three fixed columns must be FIRST and in this order. ⚠ Deployment gate:
the `მიმართულება` column must exist in the tab BEFORE the script is pushed — the staging load
references it by name and the full reload fails without it.

**Semantics**:

- Amounts arrive in report sign (income +, costs −) and land verbatim in `[ბიუჯეტი (P&L)]`;
  `შემოსავალი/ხარჯი/თანხა` stay null on budget rows → no existing measure changes. Empty /
  non-numeric / zero cells are skipped, so the tab can be filled gradually. A `-` cell counts
  as empty (2026-08-04): a bottom preceding load in `БюджетСтейджинг` turns `-` into `''` in
  the three text columns before keys/maps are built; a `-` amount is non-numeric and is
  dropped by the existing `IsNum` filter, exactly like a 0.
  ⚠ Sheet EDITS reach the app only at the next FULL reload — the 30-min partials never
  re-read the tab (`SD 0206` is 24-gated). After pasting new months, trigger a full reload
  before judging the result (2026-08-04: freshly pasted Jul–Dec looked "missing" for exactly
  this reason).
- **PLDate is `Floor()`ed to a pure number (2026-08-05) — never remove this.** `Date#` alone
  returns a dual whose text (`'2026-07-01'`) becomes the field's symbol for every date that
  exists nowhere else in `PLDate` — i.e. all future months, since register/journal/injection
  stop at `vPLEnd`. That text then lands in the composite bridge key and in `DateForConnect`
  (`'2026-07-01|0'` can never match the calendar's numeric `'46204|0'`). Symptom (Aug 2026):
  future-month budget rows survived every FULL reload but went missing/unlinked after every
  PARTIAL, while months ≤ June (numbers already known from register rows, hence unified to
  numeric form) always survived. Rule of thumb: **only pure-numeric dates may enter key
  fields** — `Floor()` any `Date#`/`MakeDate` result used in a key.
- Pseudo-org `'ბიუჯეტი'` (holding level — selecting a real company hides budget, honest),
  contractor `'PL'` (existing SA grant covers it, ADMIN-only; bridge picks the group by
  contractor → `SD 0301`/`SD 0101` untouched), `[წყარო (P&L)]='ბიუჯეტი'`.
- Every row allocates like a register/journal row: same `[_MatchKey (P&L)]`
  (`Trim(მუხლი)|unit`, unit passed through the normalisation map — pass-through since the tab
  already holds normalised names), same marker maps, same `ФиксДолиПЛ` weights and remainder
  (`ФиксДолиПЛ`/`ДинамНаправленияПЛ` now drop inside the budget block, not after the actuals
  branches). Article name → GUID via the **leaf-priority** `MapМухлиИдПЛ` (2026-08-04;
  previously leaf-only `MapМухлиИдЛистПЛ`): all non-deleted articles load leaves-first and the
  mapping keeps the FIRST occurrence per name, so a name that exists as both group and leaf
  (e.g. რეალიზებული პროდუქციის თვითირებულება, twice in the catalog) resolves to the LEAF —
  exactly the old behaviour — while a name that exists ONLY as a group node now resolves to
  that group's GUID and shows in the hierarchy the same way a fact posting on a group node
  does. Rationale: postings/plans are supposed to sit on leaves but in practice sometimes sit
  on groups; fact tolerated that (GUID comes straight from the posting), budget didn't. Only
  names missing from the non-deleted catalog still land unmatched-flagged — money is kept,
  never silently dropped.
- **Except the two sales articles** (`SET vPLBudgetSalesArticles`: შემოსავალი რეალიზაციიდან,
  რეალიზებული პროდუქციის თვითირებულება — the latter spelled without ღ, as in 1C), and only
  their rows **with a filled `მიმართულება`** (legal values `საცალო`/`დისტრიბუცია`/
  `კორპორატიული`): those are the plan's sales injection — they bypass matching and take the
  column's direction verbatim — except rows of the project-sales department, which become
  `კორპორატიული` and stay out of the basis (see *Project-sales department*). Display
  department inside `საცალო` only.
  **A sales-article row with an EMPTY direction is NOT sales data** (user rule 2026-08-03):
  it flows through the matching sheet like any register/journal row and stays OUT of the COGS
  basis — the actuals parity being that such a posting arrives from the register/journal and
  gets matched, not injected. (A stray `მიმართულების გარეშე` in the column is treated as
  empty.) There is no `ლოგისტიკა` fallback in the plan's sales stream.
- **Basis** `ДолиСебестоимостиБюджет`: month × (direction, location) buckets from the COGS
  article (`SET vPLBudgetCogsArticle`) via `Fabs()` (sign-agnostic). Same bucket rules as
  actuals: დისტრიბუცია/კორპორატიული/საცალო all bucketed by the **location-mapped** unit
  (`[_ერთეული ლოკაცია (ბიუჯეტი)]`; empty dropped; the budget match key and `საწყისი` stay on
  the pre-location name). Feeds `ДинамДолиНормБюджет` (renormalized over marked columns, from
  the still-alive `ДинамНаправленияПЛ`) and `ДолиДляАллокацииБюджет` (the budget's own LOG/ADM
  variant wave). No-basis months: dynamic amounts split **evenly (1/N)** over the marked
  buckets (`БюджетДинамикаРовно` fan — the plan's usual case for future months); unmatched
  amounts stay on `მიმართულების გარეშე`; variant copies stay on the source direction at
  share 1 — totals conserved in every variant.
- The ACTUALS variant wave now carries `and not [წყარო (P&L)] = 'ბიუჯეტი'` — belt-and-braces
  (the budget block also runs after it); without a separate wave the plan would silently be
  spread by actual shares (the parked doc's #1 failure mode).

**`[მიმართულება (P&L, საწყისი)]`** — new fact field (2026-08-03, same commit): the raw,
pre-rule direction, mirror of the department `საწყისი` field. Populated on actuals
sales-injected rows (raw sales-fact direction; both injection `Group By` lists extended → row
count may grow, totals unchanged) and on budget sales rows (the sheet column verbatim); null
on register/journal and allocated-expense rows; carried through variant copies on both waves.

**Measures (app-side contract)**: `Sum({<[გადანაწილების ვარიანტი]={'$(vPLVariant)'}>}
[ბიუჯეტი (P&L)])` — the variant modifier is mandatory exactly like for actuals. Budget rows
carry `'არა'` in Internal/EEE/non-core so the standard filters keep them. Compare at month
granularity or coarser (budget sits on the 1st); selecting a real organization hides budget.

## Article ordering (1C parity)

1C reports sort articles by the catalog's Порядок (`რიგითობა`) at every hierarchy level.
Reproduced by baking the order into the values, not per-chart sort expressions:

- A second `Hierarchy()` pass builds a per-node path of 10-digit zero-padded რიგითობა
  values; ordering by that path yields a global depth-first rank (`МухлиРангПЛ` → mapping).
- `[მუხლი (იერარქია)]` (and therefore all generated level fields) and the fact-side
  `[მუხლი (P&L)]` (via the article-name map) are `dual(name, rank)`, the intent being that plain
  Auto/numeric sorting reproduces 1C order in every object. MatchKey sites keep `Trim()` so
  Google-Sheet matching stays byte-identical.

⚠ **The ordering claim above does not hold — open issue, 2026-07-30.** Ranks read out of the live
app are not depth-first: the level-1 nodes rank as a block (3, 5, 11) and every deeper node follows
much later (52–105), so children do not sit under their parents. Sorting on the dual therefore
looks right at the top level and wrong as soon as the hierarchy is expanded.

Likely cause: a root node's `[_მუხლი sort (P&L)]` is a single `Num()` value — a numeric dual —
while a deeper node's is a concatenated string, and Qlik sorts numerics before text. So the
`Order By` in `МухлиРангПЛ` splits into "all roots, then everything else alphabetically" instead of
one depth-first walk.

Not yet fixed. If it matters, the fix is in `МухлиРангПЛ` — force the path to text for every node
(e.g. build the root's path as a string too) so one comparison rule applies throughout. Building a
form from these ranks is the wrong approach; reconstruct the tree from `[მუხლი path (P&L)]` instead,
which is what the budget-sheet generator ended up doing.
- `[_მუხლი sort (P&L)]` (the padded path) stays on the hierarchy table for verification.
- Caveat: two articles with the same name show as two identical-looking values (different
  ranks). Diagnosing that symptom — two chart rows with the same article text:
  - `=Num([მუხლი (იერარქია)1])` returns the two ranks. **`რიგითობა` is not the rank**:
    `რიგითობა` orders siblings within one parent, the rank is the node's global depth-first
    position, so `რიგითობა`=6 appearing as rank 11 is normal.
  - The rank comes only from `MapМухлиРангПЛ`, keyed on `Ссылка`. A mapping table cannot
    return two values for one key, so **two different numbers can only mean two GUIDs** — no
    other explanation needs checking.
  - **Check the extraction date first.** In the one real occurrence (2026-07-28) the QVD was
    simply stale and a re-extraction resolved it. Rule out that before hunting 1C duplicates.
  - If it is a genuine 1C duplicate: fix with `Замена ссылок` in 1C, not by filtering the
    catalog — dropping the element strands postings that reference its GUID, and they lose
    their article name entirely. A Qlik-side alternative is ranking by trimmed name so
    duplicates share a rank and merge, at the cost of merging same-named distinct articles.
  - `:79` builds the hierarchy node name **untrimmed** while `:58` trims it, so names
    differing only by whitespace look identical here but not there.

## Accounting-style display (app side)

Negative measures red with parentheses: number format `#,##0;(#,##0)` (inheritable via
master measure) + per-column text-color expression `=if(<measure> < 0, '#C00000')` (modern
pivot object).

## Verification checklist

1. Upload changed `.qvs`, full reload, close and REOPEN the app (reduction happens at open).
2. Data model viewer: no `$Syn`; variant link table connects to the fact only; variant field
   4 values, group field 5.
3. Totals invariant: `Sum({<[გადანაწილების ვარიანტი]={'<label>'}>}[თანხა (P&L)])` identical
   across all four labels, and (per label) unchanged vs the previous reload — allocation moves
   money between buckets, never creates or destroys it.
4. Per-key invariant: `Sum([თანხა (P&L)])` per `[_MatchKey (P&L)]` unchanged vs the previous
   reload; the `[დამატჩებულია (P&L)]='არა'` key list unchanged (unless sheet rows were
   added/removed). Direction totals MOVE by design when the basis or sheet changes —
   reconcile deliberately, don't treat as regression.
5. Bucket guard: every sheet bucket shows non-zero allocated amounts in months where it has
   COGS or fixed weights. A bucket at 0 everywhere = its header's dept part doesn't
   byte-match a 1C `Локация` name (silent failure).
6. Display purity: `[სტრუქტურული ერთეული (P&L)]` holds short location names; a long `ELV_…`
   name there = a unit without a 1C `Локация` (pass-through incurring label) — fill the
   attribute in 1C if it matters.
7. Mixed rows: per-key total = the full amount; each numeric column receives exactly its
   percentage; the remainder splits across the marked columns only.
8. Variant 2 → ლოგისტიკა ≈ 0 (residue only in no-COGS months); variant 3 → ადმინისტრაცია 0;
   variant 4 → both. Marker splits საკუთარი vs ლოგისტიკიდან/ადმინისტრაციიდან and the
   allocated part equals variant 1's overhead total.
9. Last month present in P&L = month before the reload date (from the 5th of the month);
   on days 1–4 it is the month before that.
10. Articles appear in 1C order with chart sorting on Auto.
11. Partial reload → allocated rows still in the bridge; direction + calendar still slice.
12. `[წილები დაბალანსებულია (P&L)]='არა'` lists exactly: number-only rows with sum ≠ 100% and
    mixed rows with sum ≥ 100%.
13. Fact row count: expected DOWN vs the 2026-07-30 scheme — note the new number.
14. Project sales (`[სტრუქტურული ერთეული (P&L, საწყისი)]` = `ELV_საპროექტო გაყიდვები` or
    `ELE_საპროექტო გაყიდვები`, sales source): `[მიმართულება (P&L)]` and
    `[მიმართულება (P&L, საწყისი)]` both `კორპორატიული` (unless internal/non-core → ლოგისტიკა);
    `[სტრუქტურული ერთეული (P&L)]` = `პროექტები`; no project COGS in the dynamic/variant shares.
    A sale shipped from `ELVARE - პროექტები (ალექსეევკა)` or `ELVARE - პროექტები (აგლაძე)` with a non-project department also
    lands here (as the department in the warehouse's 1C attribute `ПроектноеПодразделение`,
    today `ELV_საპროექტო გაყიდვები`).
