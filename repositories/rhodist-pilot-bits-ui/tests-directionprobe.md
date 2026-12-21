---
name: DirectionProbe
repository: rhodist-pilot/bits-ui
source: tests/src/tests/utilities/bits-config/direction-probe.svelte
framework: Svelte
written or installed: written
owner: none
score: 72.18
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DirectionProbe

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DirectionProbe
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["DirectionProbe"]{1.0000, 0.7500, 0.0000, 0.7000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["DirectionProbe"] --> u0["BitsConfigDirectionTest"]
```

**Components built on DirectionProbe**

- [BitsConfigDirectionTest](tests-bitsconfigdirectiontest.md)

## Similarity

```mermaid
quadrantChart
    title DirectionProbe
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DirectionProbe: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.66, 0.52]
    AlertDialogDescription: [0.66, 0.52]
    AvatarFallback: [0.66, 0.78]
    CardTexts · spark-catalog: [0.66, 0.35]
    CardTexts · spark-catalog: [0.66, 0.35]
    CardTexts · spark-catalog: [0.66, 0.35]
    Dialog.Description: [0.66, 0.52]
    DialogDescription: [0.66, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 89.2 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [Dialog.Description](../rhodist-pilot-spark-web/spark-ui-components-dialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [DialogDescription](../mui-base-ui/base-ui-react-dialogdescription.md) | @base-ui/react | React | 79.2 | Both are text. Both have text that can show content. | — |
