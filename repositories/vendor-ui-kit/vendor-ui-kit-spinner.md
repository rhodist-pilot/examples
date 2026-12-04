---
component: vendor/ui-kit#src/Spinner.tsx:Spinner
name: Spinner
repository: vendor/ui-kit
origin: installed
owner: ui@vendor.example
ownerSource: manifest
version: 1.4.2
score: 70.72
dimensions:
  accessibility: 0.6667
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - labels-from-page
  - semantic-elements
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/skeleton/Image.tsx:Skeleton.Image
  - ant-design/ant-design#components/steps/PanelArrow.tsx:PanelArrow
  - wobsoriano/svelte-sonner#dist/icons/ErrorIcon.svelte:ErrorIcon
  - wobsoriano/svelte-sonner#dist/icons/InfoIcon.svelte:InfoIcon
  - wobsoriano/svelte-sonner#dist/icons/SuccessIcon.svelte:SuccessIcon
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 1b06b0cc4973
---

# Spinner

[← all components](../../README.md) · 70.7 · react · vendor/ui-kit

**Author:** <ui@vendor.example> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Spinner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Spinner"]{0.667, 1.000, 0.800, 0.286, 0.000, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 6 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span          role="progressbar"  ·  aria-label="(dynamic)"  ·  2 styles, 2 hardcoded
└─ svg        aria-hidden="true"
   └─ circle
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **span** — 2 hardcoded style values that could come from design tokens.
- (~) **circle** — Rhodist could not tell what kind of element \<circle> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Spinner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Spinner: [0.93, 0.50] radius: 8, color: #1a7f37
    Skeleton.Image: [0.82, 0.70]
    PanelArrow: [0.57, 0.90]
    ErrorIcon +2 tied: [0.39, 0.51]
    CloseIcon +1 tied: [0.39, 0.45]
    WaSpinner: [0.28, 0.45]
    AcademicCapIcon +31 tied: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [Skeleton.Image](../ant-design-ant-design/antd-skeleton-image.md) |
| 0.26 | 1 | [PanelArrow](../ant-design-ant-design/antd-panelarrow.md) |
| 0.27 | 3 | [ErrorIcon](../wobsoriano-svelte-sonner/svelte-sonner-erroricon.md), [InfoIcon](../wobsoriano-svelte-sonner/svelte-sonner-infoicon.md), [SuccessIcon](../wobsoriano-svelte-sonner/svelte-sonner-successicon.md) |
| 0.27 | 2 | [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md), [WarningIcon](../wobsoriano-svelte-sonner/svelte-sonner-warningicon.md) |
| 0.27 | 1 | [WaSpinner](../shoelace-style-webawesome/awesome-me-webawesome-waspinner.md) |
| 0.28 | 32 | [AcademicCapIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-academiccapicon-academiccapicon.md), [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-adjustmentsicon-adjustmentsicon.md), [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-adjustmentsicon-adjustmentsicon.md), [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-annotationicon-annotationicon.md), [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-annotationicon-annotationicon.md), [ArchiveIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-archiveicon-archiveicon.md) and 26 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 32. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Spinner.tsx`
- Read on 2026-12-04
- Fingerprint `1b06b0cc4973`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
