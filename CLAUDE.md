# NRGAnalytics — Qlik Sense load scripts

**Working rules.** No project knowledge in assistant memory — the user works across several
machines, so everything durable lives in this repo's `.md` files and must be pushed; memory does not
travel. "push" means update the affected docs first, then commit and push — never ship code with
docs describing the old behaviour; but do not push unprompted.

Qlik Cloud (tenant `elvare.de.qlikcloud.com`) load scripts for Electro Market / NRG analytics.
Data source: 1C exports QVDs with **Russian** table/field names; scripts rename fields to **Georgian**.
The `_*.txt` files are the 1C-side query definitions (reference only, not executed here).

## File layout

Scripts are grouped per app by filename prefix: `SD` (executive model), `Sales`, `Stock`,
`Debitors`, `Cashflow`, `Credits`, `Accounting`, `Statement`. Within a prefix:

- `00xx` mappings, `01xx` catalogs, `02xx` facts/registers, `03xx` bridges, `04xx` calendar
- The master file (e.g. `SD.qvs`) `$(include)`s the others **from `lib://Holding:DataFiles`**
- `…24.qvs` suffix = wrapped in `if(not IsPartialReload())` → runs only on the **daily full
  reload** (partials every 30 min skip it; its tables persist in memory). SD-app QVD sources
  (variables set app-side, not in these files): `vPrefix='SD' vSpace='Electro Market'
  vSpacePrefix='EM'` ← 30-min batch `_SD.txt`; `vPrefix24='ELV' vSpace24='Holding'
  vSpacePrefix24='HLD'` ← daily batch `_ElvareAnalytics.txt`.

**Deployment: editing locally does nothing until the changed `.qvs` files are uploaded to the
Holding space DataFiles and the app is reloaded.** A confusing test result often means the
deployed copy is stale — always confirm upload state before debugging "impossible" behavior.

**Push = deploy.** `.github/workflows/sync-to-qlik.yml` runs `upload_files_to_qlik.py` on every
push to main (plus nightly 00:00 UTC + manual): uploads **only `*.qvs`** files and **deletes**
any cloud `*.qvs` absent from the repo. Never push scripts that depend on QVDs/columns the
extraction hasn't produced yet — the nightly full reload will run them and can break the whole app.

## SD data model (the important one)

Single association chain — a new table may attach at exactly ONE point or you create a
circular reference (Qlik silently "loosely couples" a table → charts show 0):

```
Sales fact ──┐
Debitors ────┼─[ორგანიზაცია_კონტრაგენტი_პერიოდი_ნაშთია]── BridgeTableOrgDate
P&L fact ────┘        (org|contractor|date|ნაშთია|direction)      │
                                    [კონტრაგენტის_ჯგუფი_პერიოდი_ნაშთია]
                                                                  │
   СправочникКонтрагентыИерархия ──[%lnk_კონტრაგენტის ჯგუფი]── BridgeTableContrDate
   СправочникКонтрагентыОбратная  ──[%lnk_… ჯგუფი_დაგეგმვის პერიოდი]──┤
        └── segment plan tables                            [DateForConnect]
                                                                  │
   royalty fact + royalty budget ──[DateForConnect]────────── SDCalendar
```

- `%lnk_*` fields are hidden key fields; display fields are suffixed per fact
  (`… (გაყიდვები)`, `… (ანგარიშსწორებები მყიდველებთან)`) precisely so they do NOT associate.
- The bridges in `SD 0301` **rebuild the composite keys from component fields** by resident-
  scanning the facts. Any change to a key (e.g. adding the direction segment) must be made
  identically in every build site: sales fact, plan rows, debitors (×2 blocks), both bridge scans.
- `[მიმართულება]` (global direction dimension, filters sales + plans + debitors + P&L) lives on
  `BridgeTableOrgDate`. Since 2026-07-31 it is a `dual()`: text unchanged, numeric part = the
  display rank (საცალო 1, კორპორატიული 2, დისტრიბუცია 3, ლოგისტიკა 4, ადმინისტრაცია 5,
  მიმართულების გარეშე 6; unknown 9) via `MapНаправлениеСорт` inline in `SD 0301` — charts on
  Auto sort follow that order. ALL THREE bridge write sites must go through the map (first load
  wins the dual); set-analysis/selections still match the text.
  Since 2026-10 ლოგისტიკა/ადმინისტრაცია are also values of the 1C enum
  `НаправленияПокупателей`, so contracts (→ sales, debitors) may carry them too, not only P&L.
- **Which organisations SD loads** (2026-10-05): every fact (`SD 0201` ×2, `0202`, `0203` ×2,
  `0204`, `0206` ×3) filters `ApplyMap('MapОрганизацияПродаж',[ორგანიზაცია],'არა') = 'კი'` —
  the 1C flag `Организации.ОрганизацияПродаж` (QVD column `[გაყიდვების ორგანიზაცია]`, map in
  `SD 0002`, read from the 30-min org QVD; GUIDs are the same in the daily QVDs). Adding an org =
  flag in 1C. Before: an inline 3-GUID `match()` list (elvare, electric, elcom) copied 9 times.
  Other apps (`Accounting 0202` …) still carry their own hard-coded lists.
- **Org-level direction override** (2026-08-06): electric sells corporate only, so every electric
  row is forced to `კორპორატიული` regardless of contract — `MapПереопределениеНаправленияОрганизации`
  (`SD 0002`; since 2026-10-01 built from the 1C flag `Организации.Проекты` instead of electric's
  hard-coded GUID `80C6382C…`: every org flagged in 1C is forced corporate; org QVD key column is
  `[Ссылка]`, untranslated) wrapped around the old expression as the ApplyMap default, at six sites:
  `SD 0201` sales (display field + key) and `SD 0202` debitors (display field + key, both blocks).
  Display field and key segment must move TOGETHER or the bridge stops matching. Plan rows are
  exempt (org = `'გეგმა'`); `SD 0301` and `SD 0206` inherit it from the fact fields. Knock-on in
  P&L: the internal/non-main → `ლოგისტიკა` guard still applies on top, and electric's COGS moves
  into the `კორპორატიული` share basket → direction totals shift. A mapping table, not a `SET`
  list: `SET` strips quotes from a single `'literal'` but not from a comma list, so a one-element
  list expands unquoted inside `match()` and reads as a field name. See `docs/direction-plans.md`.
- **Document-level override: project sales** (2026-09-17; widened 2026-09-30): an invoice is
  "project" when ANY of: order's `СтруктурнаяЕдиницаПродажи` or invoice `Подразделение` is in
  `MapПроектноеПодразделение` — GUID-keyed, built from the 1C catalog: structural units of type
  `'განყოფილება'` with flag `СтруктурныеЕдиницы.Проекты` (QVD column `[პროექტები]`), deletion-
  marked included (2026-10-01; was an inline name list) — or the
  invoice warehouse is in `MapПроектныйСклад` — GUID-keyed: structural units flagged
  `Проекты` whose type is NOT the department type (2026-10-01; was an inline name list of
  `ELVARE - პროექტები (ალექსეევკა)`, `ELVARE - პროექტები (აგლაძე)`); a project warehouse's sale
  counts as a sale of the department in its 1C attribute `СтруктурныеЕдиницы.ПроектноеПодразделение`
  (QVD `[საპროექტო განყოფილება]`, 2026-10-05; was the hard-coded GUID of `ELV_საპროექტო გაყიდვები`).
  A flagged warehouse with that attribute EMPTY is not project at all. Both maps live in
  `SD 0002` (30-min `_SD.txt` batch — partials need them). Project invoice → `კორპორატიული` via `MapПереопределениеНаправленияДокумента`,
  nested INSIDE the org override at both `SD 0201` sites; the SAME computation also yields
  `MapПроектнаяПродажаПодразделение` (invoice → project unit GUID), which is the P&L sales
  department → location `პროექტები`. One definition for both — do not re-derive it in P&L.
  Sales only: debitors keep the contract direction (payments have no department → balances
  would skew). From 2026 `[ლოკაცია (გაყიდვები)]` follows the sales department, so project sales show the
  project department's location there too (see the location bullet below).
- **Two unrelated location sources** — do not confuse them:
  - `[ლოკაცია (მარაგები)]` (`SD 0203`, daily/24): the stock unit's 1C attribute
    `СтруктурныеЕдиницы.Локация` → `Локация` catalog name via `MapСтруктурнаяЕдиницаЛокация`
    (`SD 0002`, GUID-keyed; 2026-10-01 — before: the sheet below);
    default `'ლოკაციის გარეშე'`. Only the balances block carries it; the movements block
    (`Concatenate`) never had a location field. Stays warehouse-based by design.
  - `[ლოკაცია (გაყიდვები)]` (`SD 0201`, 2026-10-01): 1C `Локация` of a structural unit
    via `MapСтруктурнаяЕдиницаЛокация`, the unit chosen by sale date:
    before `vSalesLocationDeptFrom` (2026-01-01, `SD 0002`) — the invoice WAREHOUSE; from it — the
    SALES DEPARTMENT (`MapДокументПодразделениеПродажи`: the project department of a project
    invoice, else the invoice `Подразделение`). No name normalisation here (its register is only in
    the daily batch, `SD 0201` runs on partials), so departments need `Локация` set on themselves,
    not only on normalisation targets. Only `РасходнаяНакладная` documents resolve. Unresolved (no
    `Локация`, or not an invoice) → the location flagged `Локация.Администрация` in 1C (QVD
    `[ადმინისტრაცია]`, `MapЛокацияАдминистрация` in `SD 0002`, first flagged wins; none flagged →
    `'ლოკაციის გარეშე'`). Since 2026-10-05; before, the literal `'ალექსეევკა (ადმინისტრაცია)'`.
  - Sales app `[ლოკაცია (საწყობი)]` (`Sales 0105`): the warehouse's own 1C `Локация` via
    `MapЛокацияНаименование` (`Sales 0002`; `_Sales.txt` extracts both the attribute and the catalog).
  - Neither Google location tab (*Qlik Settings → ლოკაციები*, *Qlik Matching → PL Location
    Matching*) is read by any script any more (pushed 2026-10-01; the tabs can be deleted once a full reload
    and the Sales app reload have run clean).
  - ⚠ The `СправочникЛокация` QVD has UNtranslated columns `[Ссылка]` / `[Наименование]` (like
    `СправочникОрганизации`'s `[Ссылка]`), unlike most catalogs' `[მინიშნება]` / `[დასახელება]`.
    Custom attributes on both ARE translated (`[ადმინისტრაცია]`, `[პროექტები]`,
    `[გაყიდვების ორგანიზაცია]`).
  - P&L department location: DEPARTMENT name (normalised) → location via
    `MapЛокацияПодразделенияПЛ` (`SD 0206`; since 2026-10-01 from 1C: department attribute
    `СтруктурныеЕдиницы.Локация` → catalog `Локация` name — the *Qlik Matching* Location tab is no
    longer read). Lives inside
    `[სტრუქტურული ერთეული (P&L)]`, not in a field of its own — see `docs/pl-by-direction.md`,
    *Location rollup*. Project warehouse `ELVARE - პროექტები (ალექსეევკა)`
    (→ `ალექსეევკა (პროექტები)` in the first map) and P&L location `პროექტები` (second map) are different values.
- P&L fact (`SD 0206. Reg. PL Directions 24.qvs`, daily/24): standalone fact keyed
  `orgGUID|'PL'|date|0|direction`; adds directions ლოგისტიკა/ადმინისტრაცია. Its bridge block in
  `SD 0301` is deliberately UNguarded (must re-scan the persisted fact on every partial reload).
  Data window: starts at `vPLStart` = `RangeMax(YearStart(YearStart(vNow)-1), MakeDate(2026,1,1))`
  — rolling two years but never before 2026, same formula as the calendar's
  `[Year SD (ბოლო 2 წელი, 2026+)]` so filter and window agree. Upper bound `vPLEnd`
  (2026-08-03; threshold 6→10 on 2026-08-07, →5 on 2026-09-03): the previous month becomes visible
  only from the **5th** of the current month — on days 1–4 the last month present is two months back; the
  current month is always excluded.
  Budget rows are exempt from the window (they cover future months).
  **Project-sales departments** in P&L: direction arrives overridden from the sales fact (see
  above; internal/non-core → ლოგისტიკა still wins); P&L additionally excludes their COGS from the
  basis (dynamic, unmatched and LOG/ADM variant shares alike — one exclusion in
  `ДолиСебестоимостиPre`), so the `კორპორატიული - პროექტები` bucket has NO basis (fixed % or
  the even split only — accepted by the user). Budget has no upstream and no warehouse, so it
  applies both rules itself by department, through `MapПроектноеПодразделениеПЛ` (`SD 0004`:
  the 1C-flagged project units re-keyed by their normalised name).
  Allocation variants: group field + allocated overhead copies + 12-row link table
  on `[გადანაწილების ვარიანტი]`; app variable `vPLVariant` holds the LABEL and every P&L
  measure needs the quoted modifier `{'$(vPLVariant)'}` or it double-counts. Articles carry
  1C `რიგითობა` order as the numeric part of `dual()` values → charts sort on plain Auto.
  Allocation is a **single wave into final buckets** (2026-07-31): the sheet's target columns
  load automatically (`LOAD *`; the first 2 columns are Crosstable qualifiers — position fixed)
  and the header parses at its FIRST hyphen: `მიმართულება - განყოფილება` (e.g.
  `საცალო - ELV_ბათუმის ფილიალი`) → that bucket; hyphen-free → direction only. The direction
  part must be a value of the 1C enum `НаправленияПокупателей` (`MapНаправлениеМатчингПЛ`,
  2026-10-05; was `SET vPLMatchingDirections`), else the column is ignored;
  the department part must byte-match the location name or its dynamic share is silently 0.
  Renaming/adding a საცალო location is sheet-only — no script edit.
  Three parts guarded by key-marker maps: numeric cells → fixed part (joined on the match key,
  month-independent); `დინამიურად` marks → dynamic part over the MARKED buckets only,
  renormalized (a real marks table remembers which column held the mark); a month where no
  marked bucket has COGS splits EVENLY (1/N) over the marked buckets (the `…Ровно` fan
  blocks — also the only way ლოგ/ადმ buckets, which have no basis, receive dynamic money;
  such rows take the AS_IS variant groups); key absent → the month's full COGS basis,
  flagged. Mixed rows are supported: numbers are absolute, the remainder splits dynamically —
  a mixed key flows through BOTH the fixed and dynamic parts by design (complementary
  shares); everything else must stay mutually exclusive, and widening a guard double counts
  silently. Fractions need joined weight tables, not a map: `ApplyMap` returns one value per
  key. The COGS basis is (direction, location) for დისტრიბუცია/კორპორატიული/საცალო alike
  (empty location dropped); ლოგისტიკა/ადმინისტრაცია have no basis.
  P&L carries its own `[Internal (P&L)]` / `[არ არის ძირითადი (P&L)]` (real values on
  sales-injected rows, `'არა'` on register/journal rows) — **the sales-side names could not be
  reused**: they live on `BridgeTableOrgDate` / the items dimension, so putting them on the fact
  would add a second shared field with an already-associated table → synthetic key. P&L measures
  therefore need their own modifier, not `$(შიდა_და_არაძითადები_ფილტრი)`. A second, narrower
  flag `[Internal EEE (P&L)]` keys off the 1C contractor flag
  `Контрагенты.ВнутреннийКонтрагентЭлектромаркета` (QVD `[ელექტრომარკეტის შიდა კონტრაგენტი]`,
  `MapСправочникКонтрагентыВнутреннийЭМ` in `SD 0002`) instead of the additional attribute.
  On **non-sales rows there is no contractor**, so BOTH
  flags come from the posting's account instead: `'კი'` when the account or any ancestor carries
  the 1C flag `Управленческий.ВнутреннийСчетЭлектромаркета` (QVD `[ელექტრომარკეტის შიდა ანგარიში]`,
  daily batch only; real `Hierarchy()` walk over GUIDs; the CoA parent column is
  `[ექვემდებარება ანგარიშს]`). Both flags since 2026-10-05; before, code lists
  `SET vPLInternalEEE` / `SET vPLInternalEEEAccounts`. They are therefore identical on non-sales rows and diverge only
  on sales rows. Any new per-row attribute on the sales injection must also go into BOTH
  injection `Group By` lists; they aggregate, so a select-list-only addition fails the reload.
  Departments: names are normalised through the SAME 1C register the Statement app uses
  (`СоответствияЗначений`, type `'EEE განყოფილების ჩანაცვლება'`). Since 2026-08-03 normalisation
  applies EVERYWHERE — `[_MatchKey (P&L)]`, the `საწყისი` field and the display alike — because
  the Google Sheet's unit column now holds NORMALISED names (the earlier rule was the opposite:
  key raw / display normalised; a raw name left in the sheet now silently matches nothing). The
  2026 cut-off (`vPLDeptFrom`) applies ONLY to the displayed field, for every source — the
  match key carries the (normalised) department regardless of year, because gating it would move
  money between directions. Sales rows never touch the match key at all, so their department is
  display-only. Since 2026-08-07 a SECOND layer, `MapЛокацияПодразделенияПЛ` (department name →
  its 1C `Локация` name, pass-through for units without one; the Qlik Matching Location tab until
  2026-10-01), sits on top of
  normalisation — but ONLY on the displayed unit and the retail COGS baskets (fact + budget);
  the match key and the `საწყისი` field stay on the PRE-location normalised name, so the
  matching sheet keys did not change.
  **Buckets = (direction, location); no second fan-out layer inside a direction** (the
  2026-07-30 "departments within the direction by COGS" scheme is gone). DISPLAY department:
  bucket rows show the bucket's location (the column's dept part); bucket-less rows
  (hyphen-free columns, 'მიმართულების გარეშე', no-basis months) and sales rows show the
  incurring department through the same chain (normalisation + location rollup, year-gated)
  — a LABEL: such a source row's pieces all carry the same department; per-direction totals
  don't move either way. The `საწყისი` field keeps the incurring department always
  (normalised, never location-mapped) — it is the only place pre-location `ELV_…` names
  survive.
  Dynamic months with no basis in the marked buckets stay whole on 'მიმართულების გარეშე'
  (NOT re-routed to ლოგისტიკა — that fallback is sales-injection-only); variant copies in
  no-share months keep the source direction and department at share 1.
  `[სტრუქტურული ერთეული (P&L, საწყისი)]` is never reassigned: incurred vs attributed stay separate,
  and it is what the Google Sheet is keyed on (normalised since 2026-08-03).
  Full design: `docs/pl-by-direction.md`; original 1C query: `docs/pl.txt`.
- P&L budget (გეგმა, 2026-08-03, end of `SD 0206`): flat budget tabs, one per year, gid list in a `FOR Each` (`Budget` 2026 =
  `139208043`, `Budget 2027` = `139208044`; same layout, months must not overlap) (`მუხლი` | `სტრუქტურული
  ერთეული` | `მიმართულება` | month columns, three fixed columns FIRST) → amounts land ONLY in
  `[ბიუჯეტი (P&L)]` (report sign, other measures null → existing measures untouched); pseudo-org
  `'ბიუჯეტი'` (holding level), contractor `'PL'` (SA covered, bridge picks group by contractor),
  `[წყარო (P&L)]='ბიუჯეტი'`, NOT windowed. Every row allocates through the SAME matching sheet
  and marker maps as register/journal rows — except the two sales articles
  (`SET vPLBudgetSalesArticles`) **with a filled direction** (საცალო/დისტრიბუცია/კორპორატიული):
  those bypass matching, and the budgeted COGS article builds the plan's own month × 5-bucket
  basis for dynamic/unmatched splits AND a separate LOG/ADM variant wave (the actuals wave
  excludes `[წყარო (P&L)]='ბიუჯეტი'`). A sales-article row with an EMPTY direction is NOT sales
  data — it routes through matching and stays out of the basis. Article names resolve to GUIDs
  via the **leaf-priority**, deletion-mark-filtered map `MapМухлиИдПЛ` (2026-08-04; leaves load
  first, mapping keeps the first occurrence, so a duplicate name resolves to the leaf and a
  group-only name resolves to the group node — plans on non-leaf articles show like fact
  postings there); unresolved rows keep their money (unmatched flag, article Null).
  Deletion-marked catalog elements are also excluded from the rank and the hierarchy dimension,
  but the GUID→name map stays UNfiltered (old postings keep their article names). A `-` cell
  in the tab counts as empty (2026-08-04): text columns → `''`, amounts → dropped like 0.
  Sheet EDITS reach the app only at the next FULL reload (the tab is 24-gated).
  ⚠ Budget `PLDate` is `Floor()`ed — NEVER remove it (2026-08-05): a bare `Date#` dual's text
  becomes the symbol for future-month dates (they exist nowhere else in `PLDate`) and poisons
  the composite key + `DateForConnect`; symptom was future-month plan rows vanishing after
  every 30-min partial while surviving full reloads.
  New fact field `[მიმართულება (P&L, საწყისი)]`: raw pre-rule direction, sales rows only
  (actuals injection + budget sales; both injection `Group By` lists now include it).
  Full design: `docs/pl-by-direction.md`, *Budget* section.
- **P&L presentation form** (`SD 0106. Cat. PL Form 24.qvs`, daily/24): a sheet-driven
  layout (Qlik Matching workbook: `Lines` + `Membership` tabs) rendered through a **link table**
  `PLFormLink` (GUID, line, role, weight) on `[%lnk_მუხლი (P&L)]` — the fact is untouched.
  One article feeds many lines (own group total, EBITDA, EBIT…); `ratio` lines copy the
  referenced lines' rows with roles `N`/`D`; Membership names are 1C catalog NODE names
  matched EXACTLY (a group name binds the group node only, never its children). Role
  `X` anchors EVERY line to EVERY article so section-access reduction cannot delete lines
  whose members have no fact rows — therefore **every form measure needs
  `{<[როლი (P&L ფორმა)]={'S'}>}` (or N/D)**; a bare `Sum()` shows the whole fact on each
  line. Articles Membership does not cover are NOT dropped: Membership rows with
  `მუხლი = *` route them into the named totals and a Lines row of type `unmatched` shows
  them as their own line; such rows carry `[დამატჩებულია (P&L ფორმა)]='არა'` so they stay
  identifiable. Audit island `PLFormAudit` lists unmatched names/targets/leaves. Design and
  the app-side measure: `docs/pl-form.md`.
- Sales plan tables load from Google Sheets via `GetWorksheetV2` (two spreadsheets concatenated).
  Sheet direction names must exactly match `MapПеречислениеНаправленияПокупателей` output.
- Direction plans are **concatenated into the sales fact** as rows with pseudo-org `'გეგმა'` —
  see `docs/direction-plans.md` for the full design and why every alternative fails.

## Credits app: internal contractors are not loaded

Unlike the other apps, which only FLAG internal contractors and leave the exclusion to measures,
Credits drops their loans at load: both facts (`Credits 0201`, `0202`) have a `Where` on the
contract's contractor via `MapСправочникКонтрагентыДополнительныеРеквизитыInternal`
(`Credits 0002`; contractor additional attribute `Internal (2 ერთჯერადი)`, same definition as
Debitors/Sales/Stock/SD). Loans whose contractor is empty or unmarked stay.

## SECTION ACCESS — the #1 trap

`SD 0101` has `SECTION ACCESS` reducing on `[%lnk_კონტრაგენტი]` (lives only in
`СправочникКонтрагентыИерархия`). On **app open** (not reload) Qlik deletes every row not
transitively associated with the user's allowed values — **rows whose link chain ends in a
null die for everyone, including admins**. Symptom: fields exist, unconditional `Sum()` = 0,
rows counted = 0, yet the reload log shows rows loaded.

Any new data must have an association path to an allowed value. Pattern used for plan rows:
pseudo-group `'PLAN'` — assigned in `SD 0301` OrgBridge, a pseudo-row in the hierarchy table,
and one `'PLAN'` row per user/admin appended to the SA sources in `SD 0101`. Section-access
values must be uppercase; use Latin markers (Georgian has risky case folding there).
Same pattern, second instance: pseudo-group `'PL'` for the P&L fact rows (SD 0206) —
granted in the **ADMIN block only**; to expose P&L to USERs, add the same one-liner in the
`UserDescendants` block of `SD 0101`.

## Debugging rules learned the hard way

- **`exit script` bisecting is only valid at block boundaries** (after `Drop Table …NonDistinct`).
  Stopping between a NonDistinct load and its Drop freezes a model where both twins coexist →
  4 shared fields → synthetic key + circular reference → misleading zeros.
- A plain (no set-analysis) `Sum()` with no selections can NOT be zeroed by associations.
  If it is 0, the rows are physically absent — think section-access reduction or empty source.
- Exec-dashboard period variables (`მიმდინარე_წელი`, `…_დღეის_ჩათვლით`, etc.) are defined
  app-side (not in these scripts) and modify calendar fields `[Year SD]`/`[Date SD]`;
  `შიდა_და_არაძითადები_ფილტრი` = internal-contractors + non-core-items exclusion.
  That variable (and the measure `ჩეკები (შიდა და არაძითადების გარეშე)`) is spelled WITHOUT
  რი (არაძითადები) in the app itself — confirmed by the user 2026-07-30; do not "correct" it,
  a corrected name stops matching the app object.
- **Never retype Georgian/Russian identifiers — always copy-paste.** Cyrillic lookalikes
  (е, а, о, р, ф…) corrupt field names silently and the script still parses.
- Copy-paste discipline is NOT enough: generation itself injects Cyrillic phonetic chars into
  Georgian words (ф→ფ, х→ხ, е→ე, б→ბ, у→უ, л→ლ). **After ANY edit touching Georgian text, run
  a scan for words mixing Georgian (U+10A0–10FF) and Cyrillic (U+0400–04FF)** and fix to zero;
  the only legitimate mixes are Georgian+Latin (`%lnk_*`, `path`, `sort`). Then verify token
  counts of new field names across all build sites.
- **Set-analysis literals match a dual field's TEXT, not its number.** For dual values like
  `[გადანაწილების ვარიანტი]`, `{<F={$(v)}>}` with a numeric variable silently matches nothing
  — use the label in quotes: `{<F={'$(v)'}>}`. Conversely, dual's numeric part is what Auto
  sorting uses — baking a rank into `dual(name, rank)` beats per-chart sort expressions
  (pivot tables apply expression sorting unreliably).
- **`Alt()` is numeric-only** — it returns the first argument with a valid NUMBER, so it
  silently rejects text like 'საცალო'. For text fallbacks use `if(Len(Trim(x))>0, x, y)`.
- **Never put code literals (table names, statements) verbatim in instruction comments** —
  search/replace-based edits and greps match the comment instead of the code.
- **Script comments describe CURRENT behavior only — no change history.** No date stamps
  ("2026-08-07"), no "was X until Y / moved from Z" narration; when a rule changes, REWRITE the
  comment as if it had always been that way. History lives in git and the `docs/*.md` files.
  Keep the *why* (bug explanations, invariants) — drop the *when* and the evolution.
- A field can hold the literal STRING 'მიმართულების გარეშე' (ApplyMap defaults), not null —
  emptiness checks alone don't catch "no direction".
- Partial-reload prefixes (`Replace LOAD` / `Add LOAD`) are used everywhere; keep new
  statements consistent or partial reloads will drop/duplicate data. **Plain (unprefixed)
  LOADs are silently SKIPPED on partials** — that's how the non-bridge `AllDatesSD` blocks in
  `SD 0401` went missing from partial calendars until they got `Add` prefixes (2026-08-05).
- **A partial `Replace LOAD` only replaces a table with the SAME field set** — the label alone
  is not enough. If a later `Add Concatenate` widens the table with extra fields, the next
  partial leaves the old table in place and creates a twin `Name-N` → `$Syn` + doubled sums.
  The load that builds the table must already carry every concatenated field (`Null() as …`).
  The sales fact (`SD 0201`) does this for the two direction-plan measures; see
  `docs/direction-plans.md`.
- **Only pure-numeric dates may enter key fields** — `Floor()` any `Date#`/`MakeDate` result
  used in a composite key or `DateForConnect`. A `Date#` dual's original text becomes the
  field symbol whenever the number exists nowhere else in that field, and text
  (`'2026-07-01|0'`) never matches the calendar's numeric keys (`'46204|0'`). Cost of
  learning this: future-month budget rows silently dying on every partial reload (2026-08-05,
  see `docs/pl-by-direction.md` *Budget*).
- When "impossible" partial-reload behavior appears, diff the FULL and PARTIAL reload logs:
  per-statement `lines fetched` counts locate the divergence precisely (that's what cornered
  the `Date#` bug), and a trailing `$Syn` line in one log but not the other means the partial
  left a duplicate table (running partials against a just-CHANGED script can orphan tables —
  one full reload heals it).

## App memory limit (5 GB)

The tenant has **Standard capacity 5 GB and no Large app capacity** (Administration → Home →
Capabilities) — an app over 5 GB in memory won't open. Check sizes in the App Analyzer
(*App Metadata Analysis* sheet) or `GET /api/v1/apps/<appId>/data/metadata` (`static_byte_size`,
per-field `byte_size`).

- **Long composite text keys are the usual culprit.** In the Stock app,
  `[ორგანიზაცია_საწყობი_ნომენკლატურა_პერიოდი_ნაშთია]` (org|warehouse|item|date|flag, three GUIDs)
  had ~28.5M distinct ~100-char values = ~2.8 GB of a 5.1 GB app. `Stock.qvs` ends with an
  `AutoNumber` statement on that field, which turns it into integers in all tables at once
  (links unchanged). Build such keys as strings, autonumber them at the end of the master script.
- Use it only in apps **without partial reloads** (Stock has none). In apps with partials (SD),
  persisted tables keep the old numbers while a partial re-numbers new rows — don't assume links
  survive; test a full + partial reload before autonumbering any key there.
- SD (EXECUTIVE DASHBOARD) was ~1.1 GB, deliberately left alone. Its heaviest fields are the
  keys `[ნომენკლატურა_პერიოდი_ნაშთია]` (~174 MB), `[ორგანიზაცია_კონტრაგენტი_პერიოდი_ნაშთია]`
  (~87 MB), `[%lnk_დოკუმენტი_ნომენკლატურა (გაყიდვები)]` (~66 MB). If SD nears ~4 GB, start there:
  replace the concatenation with `Hash128(...)` at every build site (deterministic, so
  partial-reload safe) — not the `AutoNumber` statement.
- Next-heaviest in Stock: the `РегистрНакопления…` tables and `BridgeTableOrgItemDate` (28.5M rows),
  mostly per-day zero-balance rows generated from the calendar.

## Related Qlik apps

- **EXECUTIVE DASHBOARD** — appId `d5fbc0e4-9d85-431b-976d-4004f656e299`, space Electro Market.
  Runs the SD scripts. Master measures: segment-plan family "(ინსტალერები და მომხმარებლები, …)",
  direction-plan family "(მიმართულებები, …)" (16 measures created 2026-07-09).
  Known dead items: `Plan (CYTD)` / `Plan ∆` reference nonexistent `[თანხა (გეგმა)]`.

## Verification checklist after touching plan wiring

1. Upload ALL changed `.qvs` files, full reload, then **close and reopen the app**
   (reduction happens at open).
2. Unconditional `Sum([გაყიდვები მიმართულებებით (გეგმა)])` > 0.
3. Table: dimension `[მიმართულება]` + plan + fact measures — every direction shows both
   (a direction with only one side = spelling mismatch sheet vs enum).
4. Master-calendar month/year selections slice the plan, including future dates.
5. If possible, open once as a USER-role account.
