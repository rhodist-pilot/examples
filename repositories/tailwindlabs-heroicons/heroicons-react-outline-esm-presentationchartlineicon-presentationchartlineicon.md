---
component: tailwindlabs/heroicons#outline/esm/PresentationChartLineIcon.js:PresentationChartLineIcon
name: PresentationChartLineIcon
repository: tailwindlabs/heroicons
origin: installed
owner: null
ownerSource: null
version: 1.0.6
score: 71.91
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/heroicons#solid/esm/AcademicCapIcon.js:AcademicCapIcon
  - tailwindlabs/heroicons#outline/esm/AdjustmentsIcon.js:AdjustmentsIcon
  - tailwindlabs/heroicons#solid/esm/AdjustmentsIcon.js:AdjustmentsIcon
  - tailwindlabs/heroicons#outline/esm/AnnotationIcon.js:AnnotationIcon
  - tailwindlabs/heroicons#solid/esm/AnnotationIcon.js:AnnotationIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8d3b4d0cc77d
---

# PresentationChartLineIcon

[← all components](../../README.md) · 71.9 · react · tailwindlabs/heroicons

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PresentationChartLineIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["PresentationChartLineIcon"]{1.000, 1.000, 1.000, 0.000, 0.000, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 4 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg      aria-hidden="true"
└─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to at least 6 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [AcademicCapIcon](heroicons-react-solid-esm-academiccapicon-academiccapicon.md) | identical |
| [AdjustmentsIcon](heroicons-react-outline-esm-adjustmentsicon-adjustmentsicon.md) | identical |
| [AdjustmentsIcon](heroicons-react-solid-esm-adjustmentsicon-adjustmentsicon.md) | identical |
| [AnnotationIcon](heroicons-react-outline-esm-annotationicon-annotationicon.md) | identical |
| [AnnotationIcon](heroicons-react-solid-esm-annotationicon-annotationicon.md) | identical |
| [ArchiveIcon](heroicons-react-outline-esm-archiveicon-archiveicon.md) | identical |

## How it compares

```mermaid
quadrantChart
    title PresentationChartLineIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PresentationChartLineIcon +40 identical: [0.93, 0.50] radius: 8, color: #1a7f37
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 40 | [AcademicCapIcon](heroicons-react-solid-esm-academiccapicon-academiccapicon.md), [AdjustmentsIcon · @heroicons/react](heroicons-react-outline-esm-adjustmentsicon-adjustmentsicon.md), [AdjustmentsIcon · @heroicons/react](heroicons-react-solid-esm-adjustmentsicon-adjustmentsicon.md), [AnnotationIcon · @heroicons/react](heroicons-react-outline-esm-annotationicon-annotationicon.md), [AnnotationIcon · @heroicons/react](heroicons-react-solid-esm-annotationicon-annotationicon.md), [ArchiveIcon](heroicons-react-outline-esm-archiveicon-archiveicon.md) and 34 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 40. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `outline/esm/PresentationChartLineIcon.js`
- Read on 2026-12-02
- Fingerprint `8d3b4d0cc77d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
