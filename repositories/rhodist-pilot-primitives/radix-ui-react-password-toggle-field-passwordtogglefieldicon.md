---
name: PasswordToggleFieldIcon
repository: rhodist-pilot/primitives
source: packages/react/password-toggle-field/src/password-toggle-field.tsx
framework: React
written or installed: written
owner: none
score: 69.23
findings:
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - translatable text
  - usage examples
  - visual regression baseline
very similar components: none
component version: 0.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PasswordToggleFieldIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PasswordToggleFieldIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PasswordToggleFieldIcon"]{1.0000, 1.0000, 0.7222, 0.1429, 0.7000, 0.5715, 0.7867, 1.0000, 0.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: visible, hidden, \_\_scopePasswordToggleField, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 9 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: visible (slot), hidden (slot). _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 408 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `password-toggle-field.tsx:255`: Parameter 'onFocus' is declared but never used. Unused parameters should start with a '\_'.
  - `password-toggle-field.tsx:260`: Parameter 'tabIndex' is declared but never used. Unused parameters should start with a '\_'.
  - `password-toggle-field.tsx:459`: Parameter 'children' is declared but never used. Unused parameters should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["Primitive.svg"] --> c["PasswordToggleFieldIcon"]
```

## Similarity

```mermaid
quadrantChart
    title PasswordToggleFieldIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PasswordToggleFieldIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIcon: [0.49, 0.63]
    AcademicCapIcon · heroicons/react: [0.41, 0.74]
    AcademicCapIcon · heroicons/react: [0.41, 0.74]
    AdjustmentsIcon · heroicons/react: [0.41, 0.74]
    AdjustmentsIcon · heroicons/react: [0.41, 0.74]
    AnnotationIcon · heroicons/react: [0.41, 0.74]
    AnnotationIcon · heroicons/react: [0.41, 0.74]
    ArchiveIcon: [0.41, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only CloseIcon has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only AcademicCapIcon · @heroicons/react has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
| [AcademicCapIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-academiccapicon-academiccapicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only AcademicCapIcon · @heroicons/react has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
| [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-adjustmentsicon-adjustmentsicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only AdjustmentsIcon · @heroicons/react has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
| [AdjustmentsIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-adjustmentsicon-adjustmentsicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only AdjustmentsIcon · @heroicons/react has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
| [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-annotationicon-annotationicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only AnnotationIcon · @heroicons/react has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
| [AnnotationIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-annotationicon-annotationicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only AnnotationIcon · @heroicons/react has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
| [ArchiveIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-archiveicon-archiveicon.md) | @heroicons/react | React | 83.7 | Both have an icon that can be hidden. | Only this one has an icon that can show content. Only ArchiveIcon has an icon that can draw a picture. Not found in either: what it is for and what it is made of. |
