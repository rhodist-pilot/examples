---
name: Stackblitz
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/icons/stackblitz.svelte
framework: Svelte
written or installed: written
owner: none
score: 66.57
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Stackblitz

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Stackblitz
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["Stackblitz"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Stackblitz"] --> u0["OpenInStackblitz"]
```

**Components built on Stackblitz**

- [OpenInStackblitz](docs-openinstackblitz.md)

## Similarity

```mermaid
quadrantChart
    title Stackblitz
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Stackblitz: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIcon: [0.49, 0.67]
    AcademicCapIcon · heroicons/react: [0.42, 0.79]
    AcademicCapIcon · heroicons/react: [0.42, 0.79]
    AdjustmentsIcon · heroicons/react: [0.42, 0.79]
    AdjustmentsIcon · heroicons/react: [0.42, 0.79]
    AnnotationIcon · heroicons/react: [0.42, 0.79]
    AnnotationIcon · heroicons/react: [0.42, 0.79]
    ArchiveIcon: [0.42, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-adjustmentsicon-adjustmentsicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-adjustmentsicon-adjustmentsicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-annotationicon-annotationicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-annotationicon-annotationicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
| [ArchiveIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-archiveicon-archiveicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden and draw a picture. | Not found in either: what it is for and what it is made of. |
