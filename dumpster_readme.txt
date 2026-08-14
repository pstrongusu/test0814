WHAT THIS IS
============
This directory is a HydroNotes field notebook: the authoritative record of
hydrological fieldwork — visits to sites, readings, equipment history, and
the people who did the work.

THE JSON FILES ARE THE RECORD. Everything else (any database, any index, any
app) is rebuildable from them and disposable. If you have only this
directory, you have everything.

HOW TO READ IT WITHOUT ANY SOFTWARE
===================================
- Files are plain JSON; any text editor opens them.
- Most records carry a "notebook_line": a one-sentence, human-readable
  summary of what the record testifies. Start there.
- NOTHING IS EVER DELETED OR OVERWRITTEN. A record with "superseded_by" is
  history — its replacement is elsewhere in the same directory, and the pair
  IS the change record (diff them to see what was corrected, in context).
  A record with "voided" was struck out, and says why.
- Timestamps come in pairs: when the thing HAPPENED in the world
  ("occurred_at" for instants; "occurred_start"/"occurred_end" for spans,
  always computed from the instants inside) vs when this record was WRITTEN
  ("record_created"). Old facts can be recorded late; they sort to their
  real date.
- Values are stored AS ENTERED, with their unit. Derived values name the
  rule ("policy") that produced them and list the exact inputs they froze.

WHAT THE DIRECTORIES HOLD (this notebook, as found)
===================================================
  acts/  (1 file)
      One file per act of observation (a stage-plate reading, a survey): the prose line at top, the individual measured values ('results') inside, each with its own id so other records can cite exactly one value.
  entries/  (0 files)
      Field notes and observations (the pre-rebuild record shape; being succeeded by acts/).
  equipment/  (0 files)
      The instrument registry: models (kinds of thing, and what they can observe or serve as reference for) and instances (physical units). Identity and declared schema only — state lives in events.
  events/  (2 files)
      One file per event: deployments, recoveries, calibrations, and witnessed attribute values (surveys, config read-backs). Append-only; the equipment's history is derived from these.
  personnel/  (0 files)
      The people. Never deleted; deactivated at most (they were there; history keeps them).
  reference/  (7 files)
      The shared vocabulary: observed properties (what a number IS — gage height, elevation), units (with declared conversions), derived quantities (WSE, discharge), and policies (the versioned rules that produce derived values). Governed lists — pointed at, rarely edited.
  settings/  (0 files)
      Notebook configuration.
  sites/  (1 file)
      The places. A site is also the default 'feature of interest' when a reading doesn't name a finer spot.
  stays/  (1 file)
      One thin file per continuous stay of a thing at a place (a plate deployed at a site, a sonde on the bench). Start/end are NOT stored here — they derive from the events that cite the stay.
  visits/  (1 file)
      One file per site visit: who was there, where, when. The envelope field work happens inside.

THE CONCEPTS YOU CANNOT INFER FROM THE FILES
============================================
(harvested from the software's own module documentation — the
 rules below are the ones the files were written under)

--- The reference vocabulary (reference/) ---
Reference registries — Observed Properties, Units, Derived Quantities.

Rebuild step 1 (per D2 build order). These are REFERENCE data: canonical,
governed, pointed-at — the world-fact vocabulary layer.

Design (census rev 2 + D-general §8, D2):

- OPs are UNIVERSAL, canonical, pointed-at. An OP is what a number IS in the
  world (gage height, elevation, pressure). Anything narrow or clever is a
  POLICY over OPs, never a scoped OP. OPs carry external identifiers
  (`known_as`) — the compose-at-the-world-fact-level interface: our
  op:gage_height maps 1:1 to HydroServer's "Gage height"; "Stage" is the
  common variable_name alias.

- UNITS are INDEPENDENT of OPs (own registry, own conversions); an OP declares
  which units are VALID for it. Values are stored AS-ENTERED with their unit
  (witness doctrine); conversion is DECLARED here and applied at read/derive
  time — canonicalization is a view concern, never a storage mutation.

- DERIVED QUANTITIES (dq) are pure vocabulary: name, the OP produced, prose.
  A dq holds NO policy list — the POLICY declares its ends (produces/consumes)
  and the dq's producing-policy set is DERIVED BY QUERY (storing it here would
  put a stored derivation inside a federated reference object — ruled out).

- MODEL DECLARATIONS: a model declares `observes: [...]` (the OPs it can
  measure — entries may carry a one-hop `stimulus` note per the isProxyFor
  insight: the PT observes pressure via diaphragm deflection; the LOGGER's
  conversion is the logger's declaration, never the sensor's) and
  `serves_as_reference_for: [...]` (a GENERAL capability: stage plates,
  benchmarks, monuments, staff gauges — the reading dialog resolves against
  the declaration, not against a hardcoded model kind). Declarations are
  bitemporal in intent: they may CHANGE without a new model (you learn later
  the sensor does more); for now they live on the model record (registry =
  identity + schema) and changes are ordinary update_model writes — the
  assertion-event history for declarations arrives with step 2 if needed.

- Registry files live in reference/ (synced; governed-data class: in the
  federation strategy these keep-canonical + central resolution — and the
  conflict scanner covers the dir so any conflict SURFACES).

Seeding is IDEMPOTENT and additive: `seed_minimal` fills what's missing and
never overwrites what exists (a notebook's registry may have accreted).

--- Witnessed attribute values (in events/) ---
Attribute assertions — witnessed values for declared attributes.

Rebuild step 2 (census Part 2: THE BIG ONE). An attribute value is set by a
witnessed act, exactly like an observation — same machinery, different
vocabulary. Subjects are model / instance / stay (the three levels, uniform:
"this CS451 can report P&T, config = 2 numbers" → model; "THIS one is set to
[0,1]" → instance; "the whole thing is 0.85 m below referenceB" → stay).

Rules (census + D2):
- APPEND-ONLY: correction/re-survey = a NEW assertion; history preserved by
  construction. Resolution is as-of over occurred_at (bitemporal: an old
  assertion imported today sorts to its real date — record_created is the
  tiebreak, per the equal-timestamp doctrine).
- SOURCE IS FIRST-CLASS: "declared" (a person set/typed it), "interrogated"
  (read back from the apparatus — the only way to know some facts: program
  hashes, config registers), "surveyed" (BSPE). A VALIDATOR is a comparison
  of latest assertions across sources; disagreement is a FINDING, not an
  error to overwrite.
- Assertions live in the SAME event store as placements/services (one file
  per event, sync-friendly) — instruments.json keeps identity + schema only;
  putting an unbounded append stream inside a wholesale-rewritten registry
  file was ruled out (growth + manufactured sync conflicts + conflating
  registry with history).

Derived values FREEZE the assertion ids they consume (D-general: inputs[]),
so a later re-survey never silently changes history — September readings cite
the new assertion; July's WSE keeps citing July's BSPE.

--- Stays (stays/) — presence, with derived spans ---
Stays — the thin event-container under 'deployment', generalized.

Rebuild step 3 (census Part 3). deployment:stay :: placement:event.
Deployments are stays at sites, which are containers with statio — so ONE
object covers: deployed at a site (site anchor), bench time (container
anchor), mounted on a logger (instance anchor). Field vocabulary stays at
the surface ("deployed at PIW01", "at the bench"); `stay` is model-internal.

The stay is an IDENTITY and an ATTRIBUTE HOME (assertions cite it:
subject_kind="stay"). It stores NO span and NO state:

- SPAN IS DERIVED from the events that cite the stay. Opening kinds
  (deploy/placement) establish begin; recover closes. A DISCOVERED stay
  (found installed, origin unknown) opens with an encounter — which
  establishes EXISTENCE, not begin — so its span start is honestly None
  until a post-hoc opening event (imported paper notes) accretes and
  SHARPENS it, sorted to its real occurred_at. Open-ended stays (monuments —
  never recovered) simply never close.
- THE KNIFE: re-survey/reconfigure does NOT mint a new stay (same
  installation, new assertion in its history). Only LEAVING THE ANCHOR
  does: recover closes this stay; the next deploy mints the next one.
  ("Physical move" was the old wording here and it was too loose, fixed
  2026-08-13 — a debris strike physically moves the plate and correctly
  does NOT close the stay; the thing is still here. See
  test_rebuild_layer.t_debris_strike: the strike lands as a new assertion
  on the SAME stay, source=inferred, occurred_at backdated to the strike,
  and everything derived after it re-derives across that boundary.) What
  ends a stay is CUSTODY, not geometry: CLOSING_TYPES = ("recover",),
  plus the one-open-stay invariant where a deploy elsewhere implicitly
  closes the prior. The author's gloss for the level is exact: "this
  thing while it's HERE, for now."
- Minted BY deploy() — single point of management (D2): the deploy event and
  the stay are created together, cross-linked at write (event carries
  stay_id; stay carries opened_by_event). Neither is ever edited after.

Storage: one file per stay in stays/ (sync-friendly; conflict scanner covers
the dir). The record is deliberately thin — if it starts growing fields,
something that belongs in events or assertions is leaking in.

--- Acts and results (acts/) — the observation record ---
Acts and results — the observation record (D-general, implemented).

Rebuild step 4. TWO records:

- THE RESULT (atom): one value, witnessed or derived, individually addressable
  (result_id) so policies/QC/commentary/analyses can cite ONE value ("base a
  shift on one WSE"; "average 2 of 3"). Raw cites the INSTRUMENT only — the
  stay is DERIVABLE (an unplaced handheld observes fine). Derived cites a
  POLICY VERSION + FROZEN inputs (result_ids + assertion event_ids): derive
  what's context, freeze what's testimony, testimony includes its inputs.
  Atoms carry NO prose — a bare number isn't testimony.

- THE ACT (grouping): today's entry, generalized. One piece of continuous
  work; act_type is a UI face over one grammar (kills shots[]/_readings/
  wse_results). The prose (notebook_line) lives HERE. occurred_start/
  occurred_end are DERIVED from ALL witnessed atoms — results ∪ timed annotations (a notation
  at 10:42 extends the act; never save-time).

Storage: ONE FILE PER ACT (sync-friendly, dumpster-readable); results are
EMBEDDED but individually id'd (identity ≠ file-per-object — a survey's 8
shots need 8 ids, not 8 files). Single-result correction = SUPERSEDE THE ACT
(ratified: atoms aren't what the tech thinks about; the supersession pair IS
the change record, diff-in-context). The only permitted follow-on mutation of
a saved act is gaining `superseded_by` — the events-store convention.

The derivation door (encapsulate-now-hallway-later): calculations are looked
up by versioned policy id from a registry in this module. A shared,
bitemporally-tracked calc library can replace the door's interior without the
record shape noticing.

--- Reading a level-survey act ---
level_survey.py — the multi-shot act (D4).

One act, flat results; THE DERIVATION DAG IS THE SETUP STRUCTURE: HI₂ cites
the backsight taken at the turning point, every elevation cites its HI.
Turns supported (the legacy dialog never did). Units align through the
registry — rods and datums mix freely (all four ft/m combinations exist).

Chain rules (walked in shot order):
  BS onto X   → new setup: HI = elev(X) + BS   (X = the start point first,
                a turning point / monument thereafter — same logic)
  IS/FS onto X → elev(X) = HI − reading
  FS          → ends the setup; the next BS stands on that FS's foi
  re-shot of the start foi → CLOSURE (derived misclose; tolerance is
                DERIVABLE, never stored; no adjustment in v1)
  target 'water_surface' → the elevation is a dq:wse result
                (pol:wse_from_survey — the second WSE producer; HEADLINE IS
                DISPLAY, NEVER CONSUMPTION)

The install keystone: derive_bspe_assertion() — survey's TOSP elevation +
attr:plate_length → a BSPE assertion CITING BOTH (computed, never typed,
auditable to the rod).

READING A LEVEL_SURVEY ACT (for the archaeologist with only this folder):
The act's "results" hold the whole survey. kind:"raw" results are rod
readings as observed (role backsight/intermediate/foresight, each with
foi = what the rod stood on, instrument, uncertainty). kind:"derived"
results are computed, each citing its inputs by result/event id — the
numbers they were made from, frozen at derivation time:
- chain_role "instrument_height": an HI. The FIRST is the opening setup;
  EVERY ONE AFTER IT IS A TURN — its inputs cite the elevation result of
  the point the level turned on (that is the explicit turning-point
  marker; no separate flag exists or is needed).
- derived elevations (dq:elevation) and water surfaces (dq:wse): value =
  HI − rod (+ policy-specific terms). pol:wse_rod_stage@v1 adds the
  correction frozen in "params"; pol:wse_dipstick@v1 subtracts stick
  length (its source event cited in inputs) and adds wetted length, all
  unit-converted.
- chain_role "closure" (dq:closure): re-shot of the start point minus its
  standing elevation — loop quality, never a gate.
Chronology: results carry occurred_at to the minute; within a minute,
file order is collection order. The notebook_line at top is the human
summary: shots, turns, WSE(s), closure in mm.

NOT YET SELF-DESCRIBING (designed; watch this list shrink)
==========================================================
  - same_as / known_as / derived_from (reference reconciliation — designed, not yet in code)
  - commentary (the parallel discussion layer — designed, not yet in code)
  - feature-of-interest refinements as records (foi is cited by string today)
  - the import batch record (designed; imports/ arrives with the first loader)

WHERE THE FULLER STORY LIVES (links may be dead — that is why the
rest of this file exists)
- The application and its documentation: the HydroNotes repository
  (docs/spec/ holds the design rationale, object census, and glossary).
- The design is self-contained in those documents; this notebook remains
  readable without any of them.

(generated 2026-08-13 from the notebook's own contents and the software's module documentation)