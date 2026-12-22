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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open, children, buttonText, contentProps, title, description. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: title (slot), description (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 3.1 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
