---
name: CloseIcon
repository: wobsoriano/svelte-sonner
source: dist/icons/CloseIcon.svelte
framework: Svelte
written or installed: installed
author: sorianorobertc@gmail.com
score: 76.88
findings:
  - component description
  - composed content
  - element access
  - style overrides
very similar components: none
component version: 1.2.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CloseIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CloseIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["CloseIcon"]{1.0000, 1.0000, 0.5000, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["CloseIcon"] --> u0["Toaster"]
```

**Components built on CloseIcon**

- [Toaster](svelte-sonner-toaster.md)

## Similarity

```mermaid
quadrantChart
    title CloseIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CloseIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    AcademicCapIcon · heroicons/react: [0.49, 0.61]
    AcademicCapIcon · heroicons/react: [0.49, 0.61]
    AdjustmentsIcon · heroicons/react: [0.49, 0.61]
    AdjustmentsIcon · heroicons/react: [0.49, 0.61]
    AnnotationIcon · heroicons/react: [0.49, 0.61]
    AnnotationIcon · heroicons/react: [0.49, 0.61]
    ArchiveIcon · heroicons/react: [0.49, 0.61]
    ArchiveIcon · heroicons/react: [0.49, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-adjustmentsicon-adjustmentsicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-adjustmentsicon-adjustmentsicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-annotationicon-annotationicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-annotationicon-annotationicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [ArchiveIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-archiveicon-archiveicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [ArchiveIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-archiveicon-archiveicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
