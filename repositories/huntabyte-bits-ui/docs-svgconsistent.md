---
component: huntabyte/bits-ui#docs/src/lib/components/homepage/svg-consistent.svelte:SvgConsistent
name: SvgConsistent
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 60.35
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.8925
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
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - small-files
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/homepage/svg-accessible.svelte:SvgAccessible
  - huntabyte/bits-ui#docs/src/lib/components/homepage/svg-accessible-dark.svelte:SvgAccessibleDark
  - huntabyte/bits-ui#docs/src/lib/components/homepage/svg-customizable.svelte:SvgCustomizable
  - ant-design/ant-design#components/result/noFound.tsx:NoFound
  - ant-design/ant-design#components/result/serverError.tsx:ServerError
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: dc431a055548
---

# SvgConsistent

[← all components](../../README.md) · 60.4 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SvgConsistent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SvgConsistent"]{1.000, 0.500, 0.000, 0.000, 1.000, 0.892, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 89% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 36% | The component is small enough to read in one sitting. | The component is 687 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 116365 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 39458 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What it renders

166 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ rect
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ rect
├─ rect
├─ rect
├─ rect
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ g
│  ├─ path
│  ├─ path
│  ├─ path
│  ├─ path
│  ├─ path
│  ├─ path
│  ├─ path
│  └─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ line
├─ rect
├─ rect
├─ rect
├─ rect
├─ path
├─ path
├─ rect
├─ rect
├─ rect
├─ rect
├─ path
├─ path
├─ g
│  ├─ rect
│  ├─ rect
│  ├─ g
│  │  ├─ rect
│  │  └─ rect
│  ├─ path
│  └─ path
├─ rect
├─ rect
├─ rect
├─ path
├─ path
├─ path
├─ g
│  └─ g
│     └─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
├─ path
└─ defs
   ├─ filter
   │  ├─ feFlood
   │  ├─ feColorMatrix
   │  ├─ feOffset
   │  ├─ feComposite
   │  ├─ feColorMatrix
   │  ├─ feBlend
   │  └─ feBlend
   ├─ radialGradient
   │  ├─ stop
   │  └─ stop
   ├─ radialGradient
   │  ├─ stop
   │  └─ stop
   └─ clipPath
      └─ rect
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **line** — Rhodist could not tell what kind of element \<line> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **defs** — Rhodist could not tell what kind of element \<defs> is.
- (~) **filter** — Rhodist could not tell what kind of element \<filter> is.
- (~) **feFlood** — Rhodist could not tell what kind of element \<feFlood> is.
- (~) **feColorMatrix** — Rhodist could not tell what kind of element \<feColorMatrix> is.
- (~) **feOffset** — Rhodist could not tell what kind of element \<feOffset> is.
- (~) **feComposite** — Rhodist could not tell what kind of element \<feComposite> is.
- (~) **feColorMatrix** — Rhodist could not tell what kind of element \<feColorMatrix> is.
- (~) **feBlend** — Rhodist could not tell what kind of element \<feBlend> is.
- (~) **feBlend** — Rhodist could not tell what kind of element \<feBlend> is.
- (~) **radialGradient** — Rhodist could not tell what kind of element \<radialGradient> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (~) **radialGradient** — Rhodist could not tell what kind of element \<radialGradient> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (~) **clipPath** — Rhodist could not tell what kind of element \<clipPath> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SvgConsistent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SvgConsistent: [0.93, 0.50] radius: 8, color: #1a7f37
    SvgAccessible +2 tied: [0.82, 0.52]
    NoFound +2 tied: [0.65, 0.90]
    Slack: [0.28, 0.55]
    Empty: [0.22, 0.78]
    Docs +1 tied: [0.15, 0.55]
    Simple: [0.11, 0.78]
    Projects +1 tied: [0.10, 0.55]
    MobileMenuIcon: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 3 | [SvgAccessible](docs-svgaccessible.md), [SvgAccessibleDark](docs-svgaccessibledark.md), [SvgCustomizable](docs-svgcustomizable.md) |
| 0.05 | 3 | [NoFound](../ant-design-ant-design/antd-nofound.md), [ServerError](../ant-design-ant-design/antd-servererror.md), [Unauthorized](../ant-design-ant-design/antd-unauthorized.md) |
| 0.13 | 1 | [Slack](docs-slack.md) |
| 0.14 | 1 | [Empty](../ant-design-ant-design/antd-components-empty-empty-empty.md) |
| 0.16 | 2 | [Docs](docs-docs.md), [Figma](docs-figma.md) |
| 0.17 | 1 | [Simple](../ant-design-ant-design/antd-simple.md) |
| 0.17 | 2 | [Projects](docs-components-examples-command-vercel-icons-projects-da4b53fe-projects.md), [Teams](docs-teams.md) |
| 0.17 | 1 | [MobileMenuIcon](docs-mobilemenuicon.md) |
| 0.18 | 2 | [AssignToMe](docs-assigntome.md), [ChangePriority](docs-changepriority.md) |
| 0.19 | 1 | [Logo](docs-docs-src-lib-components-icons-logo-logo.md) |
| 0.19 | 5 | [ChangeStatus](docs-changestatus.md), [Contact](docs-contact.md), [Copy](docs-copy.md), [Plus](docs-plus.md), [Youtube](docs-youtube.md) |
| 0.20 | 18 | [AssignTo](docs-assignto.md), [Avatar](docs-avatar.md), [Badge](docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](docs-changelabels.md), [Container](docs-container.md) and 12 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 18. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/homepage/svg-consistent.svelte`
- Read on 2026-12-02
- Fingerprint `dc431a055548`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
