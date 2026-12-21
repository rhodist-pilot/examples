---
name: Item
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/examples/command/raycast/item.svelte
framework: Svelte
written or installed: written
owner: none
score: 59.44
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Item"]{1.0000, 0.7222, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.1667, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, isCommand, onSelect, keywords, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Command.Item"] --> c["Item"]
  c --> u0["RaycastCommand"]
```

**Components built on Item**

- [RaycastCommand](docs-raycastcommand.md)

## Similarity

```mermaid
quadrantChart
    title Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Item: [0.93, 0.50] radius: 8, color: #1a7f37
    CustomColorsExample: [0.18, 0.23]
    DialogDemoCustom: [0.18, 0.49]
    FiveSegmentTypesExample: [0.18, 0.23]
    PriceLevelExample: [0.18, 0.23]
    SizesExample: [0.18, 0.26]
    ThreeSegmentTypesExample: [0.18, 0.23]
    Callout: [0.16, 0.50]
    Menu: [0.16, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CustomColorsExample](../rhodist-pilot-spark-android/spark-catalog-customcolorsexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [DialogDemoCustom](docs-dialogdemocustom.md) | docs | Svelte | 59.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [FiveSegmentTypesExample](../rhodist-pilot-spark-android/spark-catalog-fivesegmenttypesexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [PriceLevelExample](../rhodist-pilot-spark-android/spark-catalog-pricelevelexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [SizesExample](../rhodist-pilot-spark-android/spark-catalog-sizesexample.md) | spark-catalog | Jetpack Compose | 45.1 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [ThreeSegmentTypesExample](../rhodist-pilot-spark-android/spark-catalog-threesegmenttypesexample.md) | spark-catalog | Jetpack Compose | 43.0 | Both can show content, and have text and room for content. | Not found in either: what it is for. |
| [Callout](docs-callout.md) | docs | Svelte | 59.6 | Both can show content, and have text and room for content. | Only Callout can appear only sometimes. Not found in either: what it is for. |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can show content, and have text and room for content. | Only Menu can appear only sometimes. Not found in either: what it is for. |
