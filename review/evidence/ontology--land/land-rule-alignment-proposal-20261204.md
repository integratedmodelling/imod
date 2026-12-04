# Aligning LAND rules across catalogues

**Recommendation.** Compare catalogue classes through named, versioned LAND
interpretations. Keep the native rule as provenance and as a separate test of
membership. Start with one shared meaning for persistent land snow or ice,
rather than making CORINE 335 and IGBP 15 logically identical by widening
their native thresholds.

## 1. Predicate inheritance on attribution

Yes: if `X inherits Y` is declared in the new sense, attributing **X** to an
observable **O** should also make **Y** effective on that same observable.
The law is directional:

```text
X is asserted on bearer b, at expression slot p, on support s
X entails Y on attribution, and Y is applicable there
⇒ Y is effective on (b, p, s), with a proof linked to the X attribution
```

The role analogy is apt: the existing Reasoner already has an explicit,
context-sensitive closure for role queries. [Role closure](https://github.com/integratedmodelling/klab-services/blob/6aab808ed3ab21a26dc47afc8a858751fb1f7ddf/klab.services.reasoner/src/main/java/org/integratedmodelling/klab/services/reasoner/ReasonerService.java#L6154-L6263).
I would keep predicate propagation as an **effective attribution** operation,
not make bare X a named subclass of bare Y. Nor would I add Y to the authored
expression or change its identity. An expression carrying X can meet a
requirement for Y; carrying Y alone does not meet a requirement for X.

For backwards compatibility I would introduce an explicit form, such as
`inherits Y on attribution` (illustrative syntax). Existing `inherits`
adds a trait restriction to the declaration itself. Interpreting every old
attachment as a transfer to the eventual bearer could add unsupported traits
to legacy expressions. Likewise, do not reuse existing `implies`, whose
runtime semantics can go beyond a same-bearer fact.
[OWL trait compilation](https://github.com/integratedmodelling/klab-services/blob/6aab808ed3ab21a26dc47afc8a858751fb1f7ddf/klab.services.reasoner/src/main/java/org/integratedmodelling/klab/services/reasoner/owl/OWL.java#L2040-L2065).

**First contract**

- Start with unconditional positive identity, attribute and realm predicates.
  Require a compatible declared bearer for both sides. Test transitive closure
  and deduplication; reject unexplained cycles at admission. A future
  descriptive-role extension can reuse role scope checks without creating
  permissions, obligations, events or observations.
- Preserve the exact expression slot and support. In `count of (X Tree)`, Y
  qualifies the tree operand, not the count or the containing patch. A
  qualifier on one parcel or one period does not spread to siblings or other
  periods. Conditional or cross-bearer evidence needs a different, explicit rule.
- Negative, missing, typical, and merely alternative evidence do not fire
  the first version. Explicit X and explicit not-Y on the same support should
  produce an explainable inconsistency, not a silently dropped trait. A later
  Boolean extension can derive what every viable alternative entails.
- Keep asserted and effective predicates separate, keyed to the accepted
  worldview revision. Resolve duplicate explicit/derived Y once: no distance
  bonus or penalty simply for repeating it. LAND should ask for the proof at the
  qualified slot. It should not alter atomic `relate(X,Y)` or the stable
  identifiers of either source entry. The existing named `is` edges still
  handle true same-family taxonomic intersections.

## 2. The alignment model

A source entry should carry three independently inspectable things:

1. **Native rule and source identity**: catalogue, edition, code, published
   revision, mapping support, and the original constraints. These answer
   “is this a valid member of this legend on its native terms?”
2. **Shared interpretation**: a profile ID and revision composed from LAND
   facts, plus a reviewed projection from the source. It states the intended
   common phenomenon, the required facts, how operands and supports line up,
   and any preconditions on the mapping. These answer “what meaning is shared?”
3. **Residual and evidence**: native delineation, selection thresholds,
   exemptions, unavailable facts, and the explanation that says whether the
   projection can be used for this observation. Operational tolerances are
   versioned separately from both rule identity and the native legend.

Expose **Native rules** and **Harmonized meaning** as distinct Crosswalking
views, with the comparison basis printed on each detail. Use **Equivalent**
(distance zero) when both entries reach the same approved profile with valid
preconditions. Show one-way subsumption separately from overlap. If the
native rules disagree, show that as native disagreement, not as evidence
that the shared kind is impossible. Keep native code and provenance when
serializing or exchanging the comparison. A class label alone can identify a
candidate profile, not prove that a particular pixel satisfies its conditions.

A harmonization profile here is a **proposed mapping artifact**, not an
instruction to fill the existing `PatternRule.profiles` array. The reviewed
rules have empty `profiles` arrays, and the current validator treats
configuration-profile obligations separately. Start with a side-by-side,
reviewed projection that can run with today's rule objects; integrate profile
storage only once the semantics prove useful.

### Common facts to normalize

| Facet | Canonical contract | Do not erase |
| --- | --- | --- |
| Material occurrence | A component occurs on a named patch/slot. A **strictly positive** compatible fraction can supply this fact if its numerator measures that material on that support. | Continuous/discontinuous arrangement, prevailing stratum, containment, managed layout, or the presence of a different identified component. |
| Arrangement | Named component roles for horizontal, vertical and temporal patterns; preserve actual order in sequences and strata. | Invented positional matching across different role signatures or the assumption that dominant means a numeric majority. |
| Area and composition | Explicit numerator, denominator, aggregation, window, spatial grain and overlap treatment. Use the same observable only when the measurement contract agrees. | Patch fraction versus crown share; annual maximum versus a single/unspecified fraction; physical impervious material versus what a particular legend includes in its impervious numerator. |
| Time | Distinguish duration of occurrence, duration satisfying a threshold, seasonal-minimum fraction and change evidence. | Coupled fraction-and-duration requirements; do not infer persistent area from minimum aggregate area if snow relocates. |
| Land use, origin and condition | Use the revised land hierarchy; require a typed positive finding at the correct bearer. | Installed vs operating irrigation, peat origin vs peat presence, natural origin vs low human influence, and missing evidence vs an explicit exclusion. |
| Native selection | Keep native boundaries, overlap, exceptions and any precedence or mapping-unit conditions in the residual bundle. | Arbitrary exclusivity between siblings, manufactured hierarchy from a common parent, or a negotiated definition disguised as the source rule. |

**Before comparison**, expand shared named facts, remove only proved
redundancies on identical support, and align argument roles within reviewed
operator contracts. Apply closed coverage to the aligned, declared-complete
facets only. Leave unresolved facts, unmatched support and valid incomplete
evidence open to an Unknown result. Measure direction and distance after
normalization, not from how many times a fact was written.

## 3. First worked equivalence: land snow and ice

Use a common profile such as **Persistent land snow or glacier ice**, on
the same footprint and explicit reference period. Normalize the material
assertion to occurrence; establish persistence with appropriate annual
minimum or multi-season evidence, or an applicable glacier inventory on the
same support. Seasonal threshold duration is evidence to inspect, not a
substitute for the common persistence finding. If a credible inventory
identifies a debris-covered glacier, do not reject the glacier simply
because the reflected-light snow fraction is low.

| Source | Current rule expresses | Retain in the native column |
| --- | --- | --- |
| CLC 335 | Dominant snow/ice, perennial finding and at least 50% perennial snow/ice in the prototype | Source mapping at seasonal minimum; the 50:50 mixed-rock delineation and debris-covered glacier cases. Do not treat 50% as a universal source cutoff. [Copernicus 335](https://land.copernicus.eu/content/corine-land-cover-nomenclature-guidelines/html/index-clc-335.html) |
| IGBP 15 | Areal snow/ice and at least 60% cover for at least ten months | Retain the coupled threshold/duration test on native grid support. The prototype permits accumulated intervals; confirm the processing convention before treating fragmented intervals as source-equivalent. [MCD12Q1.061 guide, Table 3](https://lpdaac.usgs.gov/documents/1409/MCD12_User_Guide_V61.pdf#page=9) |
| WorldCover 70 | Dominant snow/ice and a perennial finding | Source criterion is persistent snow or glaciers; do not invent a numerical fraction or duration. [WorldCover v200 manual, Table 3](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v200/2021/docs/WorldCover_PUM_V2.0.pdf#page=15) |

With the same common evidence, I would mark CLC 335, IGBP 15 and WC 70
**equivalent on the harmonized basis**. Do not equate DominantCover and
ArealCoverage globally, or assert two directions of native implication.
The local fixture fed identical normalized rules into LAND and verified
**0 in both directions** for all three pairs. Before normalization the closed
coverage comparison fails in both directions for CLC 335/IGBP 15 because
their operator contracts do not align; that is not proof of disjoint snow
cover. The fixture also checked the pinned
native prototype rules using synthetic evidence:

| Evidence supplied | Native CLC 335 | Native IGBP 15 | Native WC 70 | Common profile |
| --- | --- | --- | --- | --- |
| 70% year round | Yes | Yes | Yes | Yes |
| 55% year round | Yes | No | Yes | Yes |
| 65% for ten months, then bare | No | Yes | No | No |
| Seasonal minimum and late-year persistence unobserved, with duration unresolved | Unknown | Unknown | Unknown | Unknown |

For the last row, the fixture deliberately withholds adequate duration
observations as well. In a real model one ledger could have enough evidence
while another abstains. Add a debris-covered glacier as an independent
positive for the common profile, plus a seasonal snowbank and out-of-support
comparison as controls. These are logic tests, not map validation.

## 4. What to factor across the 72 rules

The attached register has **one action, one residual decision and one
acceptance check for every rule**: 44 CLC, 17 IGBP and 11 WorldCover. The
published JSON matched all 72 bundled YAML rules at the pinned revisions.
The syntactic audit found **no exact duplicate whole rule** after provenance
was removed, but **nine repeated composition patterns** and **19 reused
exact leaf clauses** (31 repeated occurrences beyond the first). The
duplicate inventory records each reuse and its Boolean context. Those counts
are a review aid, not a claim that the 72 legends have been fully reconciled.

First extract the CLC 311–313 forest gate (height and the cover-or-planted-
density alternatives), the IGBP 1–5 forest envelope, and the IGBP 6/7 shrub
height range. Keep crown morphology and phenology separate in CLC 313 and
IGBP 5; a shared tree structure is insufficient for equivalent mixed forest.
Also factor irrigation and parcel grain out of crop identity; and pull tidal
phase, hydroperiod, saturation and position apart before comparing wetland
or water classes. Built material, sealing, urban use and the various
facility exclusions are separate facts even after the vocabulary is aligned.

Concrete review cases:

- **CLC 222/242:** ICC group 3 includes grapes. A vineyard can supply both the
  grape fraction and the broad fruit fraction unless the target numerator
  is explicitly scoped. The pinned 242 test accepted a single 40% vineyard
  counted under both; the same synthetic patch failed after removing grapes
  from the orchard numerator. Derive a reviewed parcel partition and count
  distinct parcel roles, not labels. Inter-row, mixed and unknown parcel
  area must be handled without double counting. [FAO ICC 1.1](https://www.fao.org/4/i4913e/i4913e.pdf#page=177).
- **IGBP 12/14:** the two prototypes can both pass at exactly 60% cropland
  when their configuration and fine-grain conditions are met. The fixture
  confirmed this. If an output must carry one code, use a documented native
  precedence or report unresolved in its absence; do not invent disjointness.
- **CLC 322:** retain managed lowland moors as positives with the appropriate
  material and arrangement; do not require climax across the whole class.
  Keep young afforestation as a 324 control. [Copernicus example](https://land.copernicus.eu/en/technical-library/clc-illustrated-nomenclature-guidelines/%40%40download/file#page=84).
- **Threshold lookalikes:** WorldCover 60's vegetation evidence is an annual
  maximum, unlike a general area-fraction condition. The reusable material
  is exposed mineral cover; the temporal supports cannot be merged just
  because both fractions appear as 0.10. Likewise, WorldCover 80's presence
  and freezing durations cannot substitute for IGBP 17's permanent-water
  area fraction.

## 5. Calibrate after equivalence and direction are established

1. **Freeze the reviewed crisp relations first.** Prove the snow profile
   equivalence and keep contrast cases that should remain distinct. A
   tolerance cannot fix wrong operand semantics, a missing origin, or an
   unmatched support. Exact equivalence remains symmetric and exact
   subsumption remains directional; calibration cannot redefine either.
2. **Fit uncertainty on matched evidence.** Pin the grid/footprint, period,
   season, measurement operator and source revisions. Compare quantities
   using co-located independent or adjudicated observations rather than
   merely class-label agreement. For snow, use observations around melt
   minimum, durations close to ten months, persistent low fractions, and
   debris-covered glaciers. Separate sensor and sampling error from
   disagreement attributable to native legend design.
3. **Use interval timing before fitting a fuzzy width.** On each supported
   interval, compute bounds for the fraction. Guaranteed threshold time
   counts only intervals whose lower bound passes; possible time counts
   intervals whose upper bound passes, including missing intervals where
   applicable. If ten months falls between those duration bounds, abstain.
   A missing melt-season observation cannot prove a steady annual minimum.
4. **Calibrate only compatible measurement families.** Fit a half-width or
   alpha rule per observable **and support**, not per troublesome class
   pair. Tune with independent held-out regions/seasons and explicit costs
   for false compatibility versus abstention. Report accepted precision,
   false equivalences and directional flips, plus abstention by stratum.
   Do not optimize the fraction of cells that stop saying Unknown. Alpha
   is an operational policy parameter, not a probability unless separately
   calibrated and justified. Report policy, exact relation, operational
   decision and directional fit separately.
5. **Promote a limited reference set.** Start with the three snow classes and
   close controls, then one built, one forest and one parcel family. Only
   after that add more complex mappings and implication rules. Each new
   authority should provide a scoped common profile, a native rule, evidence
   for each reported implication, a source-identity trace, and at least one
   true match, a different-support case, a near miss and a documented
   disagreement. Rerun after changing worldview, codelist or policy revisions.

## Evidence and scope

LAND component `c2aacdf`; published IMOD base `6f71b71`; shared definitions
`de15e1a`. The prototype used the previously delivered land ontology draft
via its source-backed lexical fixture. The count audit preserves original
Boolean structures and tags each repeated leaf by group path; the single
nested duration condition remains part of its scoped duration clause. The
snow and parcel exercises use the real local LAND rule evaluator, with
stipulated evidence. No live Reasoner check, real-data calibration,
repository edit or implementation of the new language contract was performed.
