# Corroboration Kernel — Procedure

**Spec version:** `resolver/0.4-draft`
**Status:** DRAFT / Working Draft
**Last edited:** 2026-10-30

The keywords MUST, MUST NOT, SHOULD, SHOULD NOT, MAY are to be interpreted as in RFC 2119.

This kernel is the reference implementation of the IETF draft [*Multi-Source
Corroboration for AI Agent Discovery*](https://datatracker.ietf.org/doc/draft-chandra-agent-registry-corroboration/) (revision `-02`).
Section numbers below in parentheses cite that draft.

---

## 1. Introduction

Given several **sources** that each answer "what do you have for subject *X*?",
the kernel classifies each source's claim, reduces a present claim to a
comparable **view**, and diffs the views into findings. It is source-, format-,
and layer-agnostic; a consumer supplies a view type and a resolver per source.

## 2. Claim classification

For a source *S* and subject *A*, a resolver MUST resolve exactly one of:

- **`present`** — *S* served a claim, reduced to a view (§3).
- **`absent`** — *S* positively asserts *A* is unknown.
- **`error`** — any other outcome (unreachable, timeout, unparseable, or a claim
  the resolver cannot map to a view).

An `error` claim MUST be excluded from the diff entirely. It is NOT `absent`: **a
source that failed to answer has asserted nothing, and MUST NOT be treated as
claiming the subject is absent.** A resolver MUST NOT raise; a failure is `error`.

## 2a. Why a claim ended as it did

Every claim carries an **outcome** alongside its status. `status` says whether the
source made a claim; `outcome` says how that came about.

It matters most for `error`, which the diff excludes entirely: a timeout, a
persistently unreachable host, an explicit refusal, and a body that could not be
read are different signals about a source, and collapsing them loses the
difference. A pattern of refusals from one source is not the same fact as a
pattern of timeouts.

Values seeded here, bare:

| | |
| --- | --- |
| `timeout` | no answer within the deadline |
| `unreachable` | transport failed |
| `refused` | the source declined to answer |
| `unparseable` | answered; the body could not be read |
| `unverifiable` | answered; the source's own verification failed |

A `present` or `absent` claim MAY use its status as its outcome, which is the
least specific honest answer.

A party introducing another value MUST namespace it with a reverse-DNS or URI
prefix, exactly as for finding kinds (§4c). Bare names are reserved for values
seeded here and by the draft.

**An outcome MUST NOT affect which claims enter the diff.** `status` decides
that. Outcome is provenance; were it to filter, a source could remove itself from
comparison by describing itself.

Only the resolver knows why a resolve ended as it did, so a `Resolver` MAY expose
`resolve_with_outcome`, returning `(status, view, outcome)`. The Corroborator
prefers it when present and otherwise calls `resolve`, keeping the status as the
outcome.

A separate method rather than a third element of `resolve`: widening that return
type to a union type-breaks every consumer that unpacks two values, even though
nothing breaks at runtime. Duck-typing the addition costs those consumers
nothing, and follows the `vantage` precedent.

## 3. The view contract

A `present` claim MUST be reduced to a **view**: an object exposing
`comparable() → Mapping[field_name, str | None]`. The keys are the fields that
participate in the diff; a value of `None` never participates (an unverifiable or
missing field is not a disagreement). The view type is the consumer's choice.

## 3a. Claims and vantage (draft §3)

A **claim** is a source's answer about a subject from one **vantage** at one
instant: `(source, vantage, status, view, observed_at, outcome)`. The unit of the
diff is the claim, so one source observed from several vantages contributes
several claims.

A **vantage** identifies the *observation context* — the conditions under which
the claim was obtained — and NOT the observing instance. Two sweeps of the same
source from two hosts in the same context bear the same vantage.

### 3a.1 Vantage identifiers

A vantage identifier MUST be either `null` (§3a.3) or a string of the form
`class ":" value`, where `class` names the context dimension and `value` names a
point on that dimension. Each component MUST match the regular expression
`[a-z0-9](?:[a-z0-9-]*[a-z0-9])?`.

Identifiers are compared by exact octet equality. An implementation MUST NOT
attempt to parse, order, normalize, or infer containment between values.

Two occupiable classes are defined, each taking its value space from an external
registry — which is what makes shared denotation (§3a.2) a fact rather than an
agreement between sweepers:

- **`region`** — an ISO 3166-1 alpha-2 code, lowercased. `region:de`, `region:us`,
  and the exceptionally reserved `region:eu` are well-formed.
- **`asn`** — `as` followed by the decimal form of a 32-bit Autonomous System
  Number, no leading zeros: `asn:as64500`.

A class outside this set MUST NOT be used unless the deployments comparing
observations have agreed on both its meaning and its value space. Absent that
agreement the §3a.2 obligations cannot be met and the vantage MUST be `null`.

### 3a.2 Requirements on the vocabulary

A vantage vocabulary is only sound if independently-operated sweepers assign the
same identifier to the same context. The following are therefore normative.

- **Shared denotation.** Two claims bearing the same vantage identifier MUST
  denote the same observation context, whichever source or sweeper produced them.
  A sweeper MUST NOT mint a private meaning for a `class` defined elsewhere.
- **Occupiability.** A `class` MUST be *occupiable*: a third party MUST be able to
  construct the context and repeat the observation independently. `region` and
  `asn` are occupiable — a verifier can observe from that region or that network.
  Attributes of the *caller relationship* rather than the observation — caller
  identity, tenant, subscription tier, authorization level — are NOT occupiable
  and MUST NOT be encoded as a vantage. A claim that varies only on a
  non-occupiable attribute cannot be independently checked, and a corroborator
  that accepted one would be reporting the source's own assertion back as
  evidence.
- **Non-overlap.** Within one sweep, the vantages a sweeper uses MUST NOT overlap:
  no observation context may be denoted by two identifiers, and no identifier may
  denote two contexts. A sweeper that cannot guarantee this MUST use `null`
  rather than guess.
- **Cardinality.** A `class` MUST have a small, enumerable value set. A
  high-cardinality dimension partitions observations until nothing is compared
  against anything, which degrades corroboration to silence while appearing to
  function.

### 3a.3 The `null` vantage

`null` means *the sweeper asserts no context* — the observation was made without
controlling for any dimension. It is NOT a distinct context, and it MUST NOT be
compared for equality against a non-`null` identifier as though it named one.

`null` is the correct value for a single-vantage sweeper. It is also the required
value where a sweeper cannot satisfy §3a.2; declining to name a context is always
sound, whereas naming one wrongly is not.

### 3a.4 Absence of variation

A source that does not vary its answers by context and a source whose behaviour is
simply unknown are different states, and today's claim model conflates them: both
appear as a single claim from a single vantage.

An implementation that can distinguish them SHOULD record the distinction, so that
"this source was observed from one vantage only" is not read as "this source does
not vary." How that distinction is carried is out of scope for this version.

## 3b. Bindings and sequence (draft -02)

A registry that resolves a known subject to a target without a DNS discovery
anchor issues that subject-to-target binding as a **renewable lease**, not a
permanent claim: a `sequence` that MUST increase whenever the target, publisher,
ownership state, or authority evidence changes, together with validity bounds
and revocation information. Sequences are comparable only **within one authority
scope** — the sequence space of the issuer that validates the subject — and a
resolver holding several bindings from the same scope MUST reject an older
sequence once it has observed a newer valid one.

The kernel carries this as inert data, exactly as it carries `comparable()`. A
view MAY expose `binding() -> Binding | None`, where a `Binding` is
`(sequence, scope)`: `sequence` a non-negative integer and `scope` a string
naming the sequence space, or `null` for a layer whose sources share one. A
view that does not expose it, returns `null`, or returns a malformed value
(negative, non-integer, raising) has no binding and is neither current nor
superseded by sequence.

Two sources serving the same subject at different sequences in the same scope
are not disagreeing about the subject. One is behind. §4e attributes that
condition to the source that is behind, and withholds its claim from the field
comparison, so that propagation lag or a replayed binding is never reported as
a disagreement with the source that is current.

The agent's own self-description sequence (draft §8) is a different clock from
the registry's binding sequence: the first is set by the subject, the second by
the issuer that bound the subject to a target. A layer that carries both keeps
them in separate scopes.

## 4. The diff (draft §6)

Input is the set of claims for one subject in one sweep. `error` claims
contribute nothing. Per subject:

- **`omission`** — emit iff present on ≥1 source AND absent on ≥1 other (both
  positive claims). Detail: `{present_on, missing_from}` (sorted source lists).
- **`source_equivocation`** (draft §6.3) — for each source, for each field, if
  that source's vantages report more than one distinct non-`None` value, emit
  `{"source": S, "field": <name>, "values": {vantage: value}}`. Such a
  `(source, field)` then contributes **no** agreed value to the cross-source
  comparison below (a source that disagrees with itself cannot corroborate).
- **field divergence** — for each field name, take each non-equivocating
  source's single agreed non-`None` value; emit a finding of `kind = <field
  name>` iff more than one distinct value appears across sources. Detail:
  `{"field": <name>, "values": {source: value}}`.

Field divergence and `source_equivocation` are computed over **current** claims
only (§4e); `omission` is computed over all present claims.

The diff MUST be pure: deterministic, no I/O, no raising. A subject MAY produce
multiple findings.

## 4b. Declared divergence (annotation)

A source MAY publish, in advance, a declaration of which fields it varies and
along which vantage class (§3a). A finding therefore carries two further members:

- **`declared`** — a boolean, default `false`. `true` means a declaration
  covering this variation was published by that source *before* the observation,
  and was verified.
- **`declaration_version`** — the revision of the declaration that was matched,
  or `null`. Recording it is REQUIRED whenever `declared` is `true`: without a
  version, a source retroactively legitimises past divergences by publishing a
  broader declaration today.

Three rules govern them.

- **A declaration annotates a finding; it MUST NOT withdraw one.** The finding
  stands, and the verdict (§5) is computed exactly as if the declaration did not
  exist. A corroborator reports what it observed; deciding what an annotated
  divergence is worth is the consumer's judgement, not the corroborator's.
- **`declared` MUST NOT participate in the fingerprint** (§4a). The fingerprint
  identifies the disagreement, and the disagreement does not change when the
  source publishes or revises a declaration. Were it included, publishing a
  declaration would silently reset first-observation tracking on every finding
  already being followed.
- **The kernel MUST NOT set either member.** It holds no declarations and
  performs no verification; a layer that fetches, verifies and matches them
  supplies the annotation. Absent that layer every finding is undeclared, which
  is the conservative reading.

### 4c. Scope violation

`scope_violation` names a distinct and stronger finding: a source
varied a field **contrary to a declaration it had itself published** — most
plainly, one that positively asserted it does not vary. This is not an
undeclared divergence; it is a published rule, broken.

**The temporal rule is not optional.** This kind MUST NOT be emitted unless the
declaration evaluated can be shown to predate the observation it contradicts.
§4b prevents a source retroactively legitimizing a past divergence by publishing
a broader declaration; the same reasoning applies in the opposite direction, with
a different victim. A narrower declaration published after the fact would
manufacture an accusation about an observation that violated nothing when it was
made. Establishing publication order needs a witnessed history of what a source
published when; a deployment without one MUST NOT emit this kind.

The name is bare because draft §12 reserves un-prefixed kind names for kinds the
draft itself seeds, and draft `-01` seeds this one. A kind introduced by any
other party MUST carry a reverse-DNS or URI prefix. Consumers MUST treat an
unrecognised kind as informational and MUST NOT reject a record for carrying
one.

The kernel never emits this kind, for the same reason it never sets `declared`.
It is named here so that implementations agree on one identifier rather than
minting their own.

## 4e. Supersession

Before the field comparison, the present claims are partitioned by binding scope
(§3b). Within each scope the highest sequence is **current**. A claim whose
sequence is lower is **superseded**:

- emit one **`stale_binding`** finding per `(source, scope)`, with detail
  `{"source": S, "scope": <scope>, "sequence": n, "current_sequence": top,
  "current_on": [sources at top]}`;
- withhold every superseded claim from field divergence and from
  `source_equivocation`. A source that is current from one vantage and
  superseded from another is mid-propagation, not equivocating: it is not serving
  two *current* answers.

A superseded claim is still `present` for `omission` — the subject exists on that
source — and still decisive for the verdict (§5). Claims with no binding are
current in their own right and compared as before; a layer that never stamps a
sequence sees no change in behaviour.

Equal sequences with different values are the disagreement supersession exists
to isolate, and MUST still surface as a field finding.

The verdict rule is unchanged: a `stale_binding` finding is a finding, and the
sweep is `DIVERGENT`. A lagging source inside the staleness window (§4a) is
`suspected`; one still behind after it is `confirmed`, which is the replay and
stale-cache signal of the resolution draft's security considerations. Deciding
what a confirmed stale binding is worth is the consumer's judgement, as for
every other finding (§4b).

The name is bare because draft `-02` seeds it.

## 4d. Finding identity

Confirmation (§4a) asks whether a later finding is the *same disagreement* as an
earlier one. The key is **who disagreed about what**, never **what they said**.

Per kind:

| Kind | Identity |
| --- | --- |
| `omission` | `present_on`, `missing_from` |
| `source_equivocation` | `source`, `field` |
| `scope_violation` | `source`, `field`, `declared_class` |
| `stale_binding` | `source`, `scope` |
| a view field name | `field`, the participating source labels, `cohort` |
| anything else | the whole `detail` |

**Observed values MUST NOT participate.** Values change while the same
disagreement persists, and keying on them makes a source that rotates its answer
produce a stream of unrelated findings, each restarting at `suspected` and never
reaching `confirmed`. That is the staleness abuse of draft §14 made worse: the
pattern does not accumulate under one identity either, so even the count of
short-lived divergences from one source is diluted.

**The cohort MUST participate** where the comparison was scoped. The same sources
can disagree differently in two contexts, and without it one of those
disagreements masks the other.

**A kind this document does not seed MUST key on the whole `detail`.** Its shape
is unknown, so no part of it may be assumed stable — including a `values` member,
which such a kind may use to mean something else entirely.

`confirmation` and the declaration state (§4b) do not participate either.

## 4a. Observation time and confirmation (draft §7)

Every claim carries `observed_at` (epoch seconds). A finding is **`suspected`**
when first observed and **`confirmed`** once re-observed in a later sweep whose
`observed_at` exceeds the first observation by at least a **staleness window**.
The window absorbs legitimate propagation delay; only persistent disagreement is
confirmed. A finding's stable fingerprint MUST exclude `confirmation` so that
first-observation tracking and emit-dedup are unaffected as it is promoted.

## 5. Corroborator

A `Corroborator` takes two or more resolvers, resolves each subject against each
`(source, vantage)`, and applies §4 and §4a. It returns one **sweep result** per
subject: a **verdict** — `AGREE` (≥2 decisive claims, no findings), `DIVERGENT`
(≥1 finding), or `INSUFFICIENT` (fewer than two decisive `present`/`absent`
claims) — plus the claims (with `error` claims preserved for audit) and the
findings. Resolvers are deduped by `(label, vantage)`. It SHOULD deduplicate
emitted findings by a stable fingerprint over `{kind, agent_id, detail}`.

## 6. Conformance

A conforming implementation MUST reproduce, for a fixed set of per-source claim
inputs, the §4 finding set and §5 verdict: agreement → `AGREE`, none; present +
absent → `DIVERGENT`, `omission`; distinct cross-source field values →
`DIVERGENT`, a finding of that field's kind; a source's vantages disagreeing →
`DIVERGENT`, `source_equivocation` (and no spurious cross-source divergence for
that field); a lower sequence in one scope → `DIVERGENT`, `stale_binding`
(and no field divergence charged against the superseded source); equal sequences
with different values → `DIVERGENT`, a finding of that field's kind; unrelated
scopes → not compared by sequence; single/identical value or one-value-beside-`None` → `AGREE`, none;
fewer than two decisive claims → `INSUFFICIENT`; `error`/unreachable → excluded
(never `omission`). The diff is pure and deterministic, so conformance is
mechanical.
