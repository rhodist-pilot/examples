---
name: PanelArrow
repository: rhodist-pilot/ant-design
source: components/steps/PanelArrow.tsx
framework: React
written or installed: written
owner: none
score: 80.53
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# PanelArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PanelArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PanelArrow"]{1.0000, 1.0000, 0.7500, 0.2143, 0.8000, 0.5000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title PanelArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PanelArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIcon: [0.49, 0.44]
    AcademicCapIcon · heroicons/react: [0.42, 0.55]
    AcademicCapIcon · heroicons/react: [0.42, 0.55]
    AdjustmentsIcon · heroicons/react: [0.42, 0.55]
    AdjustmentsIcon · heroicons/react: [0.42, 0.55]
    AnnotationIcon · heroicons/react: [0.42, 0.55]
    AnnotationIcon · heroicons/react: [0.42, 0.55]
    ArchiveIcon: [0.42, 0.55]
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

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
