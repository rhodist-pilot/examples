---
name: DialogDemoCustom
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/dialog-demo-custom.svelte
framework: Svelte
written or installed: written
owner: none
score: 59
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DialogDemoCustom

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogDemoCustom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogDemoCustom"]{1.0000, 0.5556, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: open, children, buttonText, contentProps, title, description. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot), description (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 3.1 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dialog.Close"] --> c["DialogDemoCustom"]
  p1["Dialog.Content"] --> c
  p2["Dialog.Description"] --> c
  p3["Dialog.Overlay"] --> c
  p4["Dialog.Portal"] --> c
  p5["Dialog.Root"] --> c
  p6["Dialog.Title"] --> c
  p7["Dialog.Trigger"] --> c
  p8["X"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DialogDemoCustom
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogDemoCustom: [0.93, 0.50] radius: 8, color: #1a7f37
    CustomColorsExample: [0.18, 0.23]
    FiveSegmentTypesExample: [0.18, 0.23]
    Item: [0.18, 0.51]
    PriceLevelExample: [0.18, 0.23]
    SizesExample: [0.18, 0.27]
    ThreeSegmentTypesExample: [0.18, 0.23]
    Callout: [0.16, 0.51]
    Menu: [0.16, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CustomColorsExample](../rhodist-pilot-spark-android/spark-catalog-customcolorsexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [FiveSegmentTypesExample](../rhodist-pilot-spark-android/spark-catalog-fivesegmenttypesexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [Item](docs-docs-src-lib-components-examples-command-raycast-item-item.md) | docs | Svelte | 59.4 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [PriceLevelExample](../rhodist-pilot-spark-android/spark-catalog-pricelevelexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [SizesExample](../rhodist-pilot-spark-android/spark-catalog-sizesexample.md) | spark-catalog | Jetpack Compose | 45.1 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [ThreeSegmentTypesExample](../rhodist-pilot-spark-android/spark-catalog-threesegmenttypesexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [Callout](docs-callout.md) | docs | Svelte | 59.6 | Both can show content, and have text and room for content. | Only Callout can appear only sometimes. Not found in either: what it is for. |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can show content, and have text and room for content. | Only Menu can appear only sometimes. Not found in either: what it is for. |
