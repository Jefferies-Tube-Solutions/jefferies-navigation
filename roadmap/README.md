# Jefferies Navigation — Roadmap

<!-- Generated projection of roadmap.json; update the master, not this view independently. -->

**JTS Roadmap Standard v1.0 — adoption candidate.** Planning only; no active release.

Modular Home Assistant dashboards with hexagonal controls and responsive floorplans.

[Machine-readable master](roadmap.json) · [Schema](roadmap.schema.json) · [Planning / decision record](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106)

## Release overview

- Current published release: [v2.0.1](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/releases/tag/v2.0.1)
- Next release: No active release; no version allocated.
- Installed runtime: not assessed.

## Milestones

| Milestone | Version | Planning disposition | Source |
| --- | --- | --- | --- |
| Sonos and Light improvements | v1.7.1 | Historical publication reference | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [release_sonos_light](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/releases/tag/v1.7.1) |
| Shared CubePresentation renderer | v1.8.0 | Historical publication reference | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [release_shared_renderer](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/releases/tag/v1.8.0) |
| Generic Charger with Easee adapter | v1.9.0 | Historical publication reference | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [release_generic_charger](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/releases/tag/v1.9.0) |
| Generic Climate and cross-entity navigation | v1.10.0 | Historical publication reference | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [release_generic_climate](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/releases/tag/v1.10.0) |
| Platform consolidation and migration | v2.0.0 | Historical publication reference | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [release_platform_v2](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/releases/tag/v2.0.0) |
| Published baseline · v2.0.1 | v2.0.1 | Historical publication reference | [current_release](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/releases/tag/v2.0.1) · [governance](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) |
| Generic Car | Not allocated | Deferred / not active | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [sequence_update](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106#issuecomment-6364267482) · [car](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/86) |
| Charger Level B and guest UX | Not allocated | Deferred / not active | [sequence_update](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106#issuecomment-6364267482) · [charger](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/126) · [guest](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/129) |
| HACS / Marketplace readiness | Not allocated | Deferred / not active | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [hacs](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/92) |
| Release retention safety | Not allocated | Deferred / not active | [roadmap](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/106) · [retention](https://github.com/Jefferies-Tube-Solutions/jefferies-navigation/issues/83) |

## Scope

### Sonos and Light improvements

Published historical milestone from the owner roadmap; separate acceptance remains in source issues.

- Preserve existing shared renderer, Light graphical baseline, approved history, migration and release records.

### Shared CubePresentation renderer

Published historical milestone from the owner roadmap; separate acceptance remains in source issues.

- Preserve existing shared renderer, Light graphical baseline, approved history, migration and release records.

### Generic Charger with Easee adapter

Published historical milestone from the owner roadmap; separate acceptance remains in source issues.

- Preserve existing shared renderer, Light graphical baseline, approved history, migration and release records.

### Generic Climate and cross-entity navigation

Published historical milestone from the owner roadmap; separate acceptance remains in source issues.

- Preserve existing shared renderer, Light graphical baseline, approved history, migration and release records.

### Platform consolidation and migration

Published historical milestone from the owner roadmap; separate acceptance remains in source issues.

- Preserve existing shared renderer, Light graphical baseline, approved history, migration and release records.

### Published baseline · v2.0.1

Historical published release reference; no current installed-version or acceptance assertion.

- Existing published GitHub release. No new development scope.

### Generic Car

One UI with Tesla Custom and Tesla Fleet adapters; subject to owner reconfirmation.

- Original roadmap proposed v1.11.0; this is a historical planning label, not a new allocation.
- Reuse cross-entity Climate navigation. Verify both integrations on independent cars and obtain owner approval.

### Charger Level B and guest UX

Later Charger detail redesign and explicit guest charging UX.

- Preserve tested Charger behavior; use unified native HA EV Charge Manager when available.
- Prior owner plan referenced v1.12.0+; do not allocate a version or alter current charging controls.

### HACS / Marketplace readiness

Independent packaging and distribution track.

- Preserve existing catalog submission and external approval requirements; do not submit or change repository settings.

### Release retention safety

Historical independent operations track; remain disabled pending explicit approval.

- Audit/dry-run only; no destructive cleanup, changes to retention, refs, tags, branches or commits.

## Governance

Planning only. No active release, dispatch, development, merge, CI, deployment or publication authority. Existing repository acceptance and owner controls remain in effect.

- Do not infer a future release version, actual installation, progress or acceptance from planning data.
- Risk-based targeted validation, evidence reuse and required wider release qualification remain separate. No extra hosted compute or automatic dispatch.
- Previous roadmap issue #106 and all existing work/evidence remain intact. Historical planning sequence is preserved; no current release allocated; obsolete/open issues must be reconciled before activation. Stable merge/publication requires explicit owner approval; real HA acceptance is separate.

No release-plan.json is present because active_release is null. No executable queue, progress or estimated acceptance is derived from this snapshot. Source documents and release history are unchanged.

## Existing sequence (planning only)

```mermaid
flowchart LR
  A["Sonos & Light · v1.7.1"] --> B["Shared renderer · v1.8.0"] --> C["Charger · v1.9.0"] --> D["Climate · v1.10.0"]
  D --> E["Car · not allocated"]
  E -. "historical proposed order" .-> F["Charger Level B / guest UX · not allocated"]
  G["Platform v2.0.0 · published history"] --> H["Current published v2.0.1"]
```

Independent HACS and retention tracks remain separate. Historical issue #106 remains unchanged pending coordinated cutover.
