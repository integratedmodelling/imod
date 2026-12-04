# Land cover: predicate hierarchy and independent dimensions

**Review draft.** IMOD base: `6f71b71`. The companion patch changes only
`src/land.kwv`. It keeps all published names, the LAND binding, and the shared
codelists. It contains no change to the mediation algorithm.

## 1. Put necessary implications in the hierarchy

A parent has a practical meaning in LAND: a candidate bearing a more specific
positive qualification can meet a target's broader requirement on the same
bearer and support. This is directional. Two siblings sharing a parent need not
satisfy each other. A hierarchy edge must therefore hold for every occurrence
of its child as defined, not just for typical examples.

In the draft:

- `Destination` covers the use a managed site serves. Commercial and public
  service uses remain under `ServiceUse`; residential fabric and industrial
  use are separate destinations. Road, rail, water, and air transport refine
  transportation. Sport and leisure share a parent without treating all sport
  as leisure. Rotational paddy rice refines arable cultivation.
- Cultivation water regime, mowing, greenhouse cultivation, stand establishment
  and managed agroforestry leave the destination hierarchy. An irrigation
  network can be present without operating. Retained extraction, disposal and
  salt-production facilities get a site-character family rather than asserting
  current function. Planting a stand does not imply agriculture. Reserve
  `GrazingUse` for livestock production; conservation grazing alone can be a
  management finding. Construction belongs with cover trajectories, and urban
  green space describes the site rather than specifying its use.
- Surface water regime, flood susceptibility and soil saturation are separate.
  Permanent inundation and recurrent inundation are siblings, not progressive
  degrees of the same state. Site position, substrate origin and diagnostic
  biotic cover have their own families. A burn scar is evidence of a past
  event, not of its cause or the subsequent recovery trajectory.
- The four named tree classes now have both genuine parents. For example,
  `EvergreenBroadleafTree` is a `BroadleavedTree` and an `EvergreenTree`.
  Keeping the morphological nesting and adding a named `is` edge admits both
  comparisons. It does not assert that every broadleaved tree is evergreen or
  that tree taxa alone determine the state of their canopy at all scales.
- The linear and tidal channel operators explicitly share one unary water
  argument. This is a safe argument-preserving refinement. I did not declare
  analogous signatures for mosaics, ordered phases or unrelated dominant and
  areal coverages: their slots, extent or aggregation cannot be presumed to
  agree. A generic dominant-cover predicate still asserts no universal
  percentage or ground-layer dominance.

## 2. Make explicit what the rule is comparing

| Dimension | What the predicate or measurement is about | What belongs outside it |
| --- | --- | --- |
| Material or growth form | A named component of the patch: exposed rock, impervious surface, shrub, tree, water | Cover proportion, pattern, use or genesis inferred from the name |
| Arrangement | Component roles and arrangement on a common footprint; horizontal, vertical or temporal | Area threshold, window length or data resolution silently inherited from the operator |
| Destination | Use served by a patch in the period under review | How it was established, who manages it, and current physical cover |
| Management and establishment | Water delivery, mowing, planting, protection or designed mixture; specify whether the finding concerns a component or the site | A universal gradient ordering intensity, origin or current ecological condition |
| Origin, nativeness and condition | Establishment of a particular component; native status relative to a region; departure from a stated reference | A single 'naturalness' property inferred from any one of these |
| Setting, substrate and water | Landscape or tidal position, substrate genesis, saturation, observed hydroperiod, or susceptibility to inundation | Treating saltwater, wet ground and waterlogged soil as substitutes |
| Change and persistence | A documented transition, persistent state or disturbance evidence on common support | Causal or recovery conclusions from a snapshot alone |
| Measurement | A typed numerator and denominator, aggregation, bearer, time support and a declared unit | A threshold, an asserted measurement conversion, or addition of overlapping areas |

The draft groups the proportional qualities into **patch area fractions**
and **shares of the tree-covered area**. The parent supplies the common
`describes land:CoverPatch` grounding; the concrete quantities keep direct
unit metadata for LAND validation. This is a meaningful browsing and
grounding hierarchy, not a way to compare all quantities in the family.
LAND currently aligns numeric clauses by the same observable, participant,
unit and support. For example, 40% of tree crowns is not 40% of the patch,
and a tree crown and an impervious footprint can overlap in projection.

The next useful quantitative revision is to type the numerator before adding
thresholds or renaming observables:

1. **Physical footprint**: distinguish sealed ground below crowns, projected
   tree/shrub/vegetation unions, exposed mineral ground, and surface water.
   State explicitly whether the numerator is a projected union, a parcel
   footprint, or a contemporaneous open-water extent. The complement of one
   is not generally any of the others.
2. **Crop occupation**: preserve the UN.ICC qualifier on the *cultivated
   parcel area*, including the intended inter-row space. Keep harvested area,
   crown footprint and cropland use outside that numerator. Apply this
   pattern to arable, rotational and permanent-crop occupation only where
   there is an appropriate crop grouping and clear treatment of fallow.
   Pasture occupation is not automatically an ICC crop subset.
3. **Crown composition**: keep broadleaf/conifer and evergreen/deciduous as
   intersecting properties, both over tree-covered area. Do not equate
   conifer with evergreen or count an evergreen broadleaved crown twice in
   any one total. Treat dominance and height as separate quantities.
4. **Duration and scale**: define water present and frozen water over the
   same reference window before using any containment relationship. Neither
   waterbody duration nor time since fire is a calendar extent. Reserve
   patch grain, units for actual outputs, and temporal sampling for rule
   support and model context rather than inventing additional ontology
   tiers for mapping conventions.

The three ICC-qualified expressions are retained verbatim apart from placement
and formatting. Before using them as mutually exclusive landscape classes,
check the legend's crop exclusions: the FAO ICC 1.1 group 3 (fruit and nuts)
**includes** the child 3.03 (grapes); olives are 4.04.02. If the intended
CORINE 222 numerator excludes vineyards, the generic group 3 qualification
cannot express that exclusion by itself. Use a reviewed orchard/fruit-and-nut
subset or a catalogue-level exclusion, and test 221, 222, 223 and their use
in 242 with one shared parcel support. The shape and purpose of the cover
are not supplied by an ICC crop code. For regional crop-harvest value, resolve
the individual crop identities below `agriculture:CropType` first and
aggregate observed harvest and valuation using the same scope. A crop code
or planted area does not establish a harvest, and overlapping parcels must
not be counted twice.
[FAO ICC 1.1, Annex 4](https://www.fao.org/4/i4913e/i4913e.pdf#page=177).

## 3. Revise the inheritance contract without conflating it with `is`

Today the grammar passes `inherits` to the Reasoner as inherited predicates.
The Reasoner compiles an identity, attribute, realm or role as a trait
restriction (for example `hasAttribute some X`). The restriction is not a
named `is` edge and does not create an asserted-parent distance. That is why
replacing the stale `landcover:` references by `land:` and uncommenting
`inherits NaturalVegetation` would not produce the intended LAND comparison.
An identity may be a valid trait filler under the current contract; the
problem is what the relation means. See the [language adapter](https://github.com/integratedmodelling/klab-services/blob/6aab808ed3ab21a26dc47afc8a858751fb1f7ddf/klab.core.services/src/main/java/org/integratedmodelling/klab/runtime/language/LanguageAdapter.java#L2003-L2005),
[Reasoner declaration path](https://github.com/integratedmodelling/klab-services/blob/6aab808ed3ab21a26dc47afc8a858751fb1f7ddf/klab.services.reasoner/src/main/java/org/integratedmodelling/klab/services/reasoner/ReasonerService.java#L5546-L5623)
and [OWL trait restrictions](https://github.com/integratedmodelling/klab-services/blob/6aab808ed3ab21a26dc47afc8a858751fb1f7ddf/klab.services.reasoner/src/main/java/org/integratedmodelling/klab/services/reasoner/owl/OWL.java#L2040-L2065).

**Recommendation:** give `inherits` an explicit, typed facet form while
retaining the existing shorthand for backwards compatibility. Avoid reusing
it to spell multiple superclass inheritance; named `is` already does that.
The new form should state **what** trait is inherited, **by which bearer**,
and **on what support**. Example semantics, not proposed final grammar:

```text
source: a vegetation component classified as self-established
inherits: EstablishmentOrigin.SelfEstablished
on: the same vegetation component (named participant)
support: the same establishment episode or justified reference window
```

A plain `inherits <predicate>` can continue to mean the existing trait on
the declaring bearer. The extended form can export a typed fact for a
specific adopted participant, such as the water slot of a separately
validated channel signature or the cover component of a patch rule. Require:

- An explicit trait type and explicit recipient; reuse the source bearer
  only when the declaration is applicable to it. Argument transfer requires
  a stable role and, where needed, an approved support transformation.
- Positive proof, type checking and cycle checking. Preserve which clause
  licensed the inference. Do not propagate across sibling components,
  different time windows or different footprints without a justified rule.
- Separation of universal traits from conditional, catalogue-specific
  implications. The latter stay in the rule and must identify their
  supporting evidence. Missing a fact is not evidence that it is absent.
- For mediation, compare an inherited fact with a target fact only after
  matching dimension, recipient and support. Use named asserted distances
  within each proven dimension. Do not add a synthetic superclass edge or
  make known disjointness out of a gap. A negative trait needs an explicit
  negation contract; absence of a narrower predicate cannot prove absence
  of the broader one. Numeric bounds still require a matching quantity
  and support.

### Naturalness is the test case, not a shortcut

`NaturalVegetation is NaturalCover` is a same-component definition in this
draft. It does not classify the entire patch or say that it is unmanaged.
`WetlandHerb` moves directly under `Herb`: wetland association alone does
not entail a natural origin. I left the proposed `NaturalHerb` and
`NaturalShrub` cross-parents inactive. Audit WorldCover 20, 30 and 90, which
reuse these terms in growth-form rules; distinguish them from CORINE 321,
which explicitly adds low human influence, and CORINE 411, which needs
wetland character. IGBP 14's mosaic already names `NaturalVegetation` as
one component rather than characterizing the whole mosaic.

The first candidate facets are *self-established versus planted*, *current
intervention*, *native status in a region*, and *condition against a stated
reference*. A native plantation, a self-established introduced shrub, and a
semi-natural mown meadow show why none can stand in for the others. If a
future catalogue requires natural herbs in a wetland, say so independently
for the vegetation component. A surface water finding cannot supply that
origin, nor can one natural component qualify its neighbours.

**A source counterexample: CORINE 322.** The current shared rule requires
`ClimaxScrub`. Copernicus explicitly includes a non-climax lowland moor
maintained by grazing or shrub cutting. Keep the dwarf-shrub arrangement and
treat the climax state as typical, or add a source-grounded maintained-heath
alternative if more diagnostic evidence is needed. This is a rule revision,
not an inheritance edge. An isolated rule-evaluation fixture produced:

| Synthetic case, with composition established independently | Current 322 | Trial 322 with climax advisory | Current 324 |
| --- | --- | --- | --- |
| Mature dwarf-shrub heath | True | True | False |
| Managed non-climax dwarf-shrub moor | False | True | False |
| Young afforestation in woody transition | False | False | True |

The fixture checks the disputed clause, not independent mapping accuracy or a
complete reconstruction of the source legend. In particular, the trial
must not make every grazed site a 322. No rule override was changed.
[Shared 322 definition](https://github.com/integratedmodelling/klab.configuration.v1/blob/de15e1a00ce9cbeb5f15aee50df566280410400c/authorities/klab.authority.land/imod/LAND/codelists.json#L1585-L1610)
and [Copernicus lowland-moor example](https://land.copernicus.eu/en/technical-library/clc-illustrated-nomenclature-guidelines/%40%40download/file#page=84).

The commented `is changed land:LandCover` on `CoverChangeEpisode` is a
separate question about the semantics of change and an event's bearer. A
typed cover facet should not turn an event into a land-cover identity. Keep
that line inactive pending an explicit event-to-covered-patch contract.

## 4. Review and activation

Apply the patch on a review branch, rather than alongside the redeployment
already under way. Check the sample implications in both directions. The
first acceptance matrix should include: CLC 111 versus IGBP 13 (existing
control), the four IGBP tree forms versus broader form/phenology, the two
irrigation findings without one implying the other, WorldCover 20/30/90
versus the source-grounded variants, and a CORINE 221/222/223 parcel test.
Report changed direction and explanation per cell, not just the count of
non-unknown cells. Then exercise the full accepted IMOD with LAND and UN.ICC.

The exact draft parsed with the k.LAB worldview grammar. The local
declaration-backed LAND replay loaded all 72 pinned repository rules; its
aggregate pair counts matched the previous baseline in all three cross-
catalogue comparisons. This is not a claim that every individual score or
verdict was unchanged. Separately, a real private Reasoner compiled a
**projection** of the draft and passed 25 positive and 11 negative hierarchy
and distance checks, plus five retained deniability checks. That projection used a minimal root/Earth anchor and
removed the LAND binding and the three ICC qualifiers so it could run without
external providers. It exercises named hierarchy and inherited quantity
grounding, not full IMOD admission or external authority resolution. A
separate Reasoner probe also showed that an inherited trait is returned as a
trait but has no named parent distance. Neither the draft nor the proposed
language extension was published.
