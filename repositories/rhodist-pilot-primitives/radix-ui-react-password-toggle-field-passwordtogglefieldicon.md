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
rhodist version: source-104857db1256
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

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: visible, hidden, \_\_scopePasswordToggleField, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: visible (slot), hidden (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 408 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
