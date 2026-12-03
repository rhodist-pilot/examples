---
component: floating-ui/floating-ui#dist/floating-ui.react.mjs:FloatingArrow
name: FloatingArrow
repository: floating-ui/floating-ui
origin: installed
owner: atomiks
ownerSource: manifest
version: 0.26.16
score: 60.1
dimensions:
  accessibility: 1
  api-design: 0.6
  code-quality: 0.4833
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.7
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - xyflow/xyflow#dist/esm/index.js:Background
  - huntabyte/bits-ui#docs/src/lib/components/icons/stackblitz.svelte:Stackblitz
  - tailwindlabs/heroicons#outline/esm/AcademicCapIcon.js:AcademicCapIcon
  - tailwindlabs/heroicons#solid/esm/DatabaseIcon.js:DatabaseIcon
  - tailwindlabs/heroicons#solid/esm/FingerPrintIcon.js:FingerPrintIcon
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 14d7be9271ee
---

# FloatingArrow

[← all components](../../README.md) · 60.1 · react · floating-ui/floating-ui

**Author:** `atomiks` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title FloatingArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FloatingArrow"]{1.000, 1.000, 0.600, 0.000, 0.000, 1.000, 0.483, 1.000, 0.000, 0.700, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 3 of 6 | 48%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 3 of 4 | 70% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: context, width, height, tipRadius, strokeWidth, staticOffset, stroke, d, style. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 160 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 3982 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: context, width, height, tipRadius, strokeWidth, staticOffset, stroke, d, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 77 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 144572 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 19320 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

77 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/floating-ui.react.mjs:50` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/floating-ui.react.mjs:107` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:133` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:159` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:182` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:307` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:490` | `react/exhaustive-deps` | error | Functions returned from `useEffectEvent` must not be included in the dependency array. |
| `dist/floating-ui.react.mjs:576` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:577` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:613` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:614` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:622` | `no-func-assign` | error | '_extends' is a function. |
| `dist/floating-ui.react.mjs:670` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/floating-ui.react.mjs:676` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:682` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/floating-ui.react.mjs:688` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:796` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:839` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:841` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1097` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1111` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1112` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1113` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1119` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1120` | `no-unused-expressions` | error | Expected expression to be used |

52 more, by rule: `no-unused-expressions` ×28, `react/exhaustive-deps` ×21, `no-unassigned-vars` ×1, `no-unused-vars` ×1, `unicorn/no-new-array` ×1.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg          text from computed  ·  aria-hidden="true"
├─ path      when computedStrokeWidth is greater than 0
├─ path
└─ clipPath
   └─ rect
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **clipPath** — Rhodist could not tell what kind of element \<clipPath> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title FloatingArrow
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FloatingArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    Background: [0.82, 0.29]
    Stackblitz: [0.26, 0.72]
    AcademicCapIcon +2 tied: [0.08, 0.90]
    ArchiveIcon +34 tied: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Background](../xyflow-xyflow/xyflow-react-background.md) |
| 0.27 | 1 | [Stackblitz](../huntabyte-bits-ui/docs-stackblitz.md) |
| 0.28 | 3 | [AcademicCapIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-academiccapicon-academiccapicon.md), [DatabaseIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-databaseicon-databaseicon.md), [FingerPrintIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-fingerprinticon-fingerprinticon.md) |
| 0.28 | 35 | [ArchiveIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-archiveicon-archiveicon.md), [BriefcaseIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-briefcaseicon-briefcaseicon.md), [CameraIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-cameraicon-cameraicon.md), [ChartPieIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-chartpieicon-chartpieicon.md), [ChartPieIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-chartpieicon-chartpieicon.md), [ChatAlt2Icon](../tailwindlabs-heroicons/heroicons-react-solid-esm-chatalt2icon-chatalt2icon.md) and 29 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 35. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Other versions in this audit

This page describes version 0.26.16 (installed). The organization also uses these versions of the same component. Each is scored separately and not compared with this one, because they are the same component at different points in time.

| Version | Where | Score |
| :--- | :--- | ---: |
| 0.24.8 | installed from floating-ui/floating-ui | 59.7 |

## Where these numbers came from

- Source: `dist/floating-ui.react.mjs`
- Read on 2026-12-02
- Fingerprint `14d7be9271ee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
