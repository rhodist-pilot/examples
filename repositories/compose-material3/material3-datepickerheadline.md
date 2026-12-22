---
name: DatePickerHeadline
repository: compose/material3
source: commonMain/androidx/compose/material3/DatePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 90.42
findings:
  - composed content
  - few runtime dependencies
  - few todos
  - loading state handling
  - pluralization
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DatePickerHeadline

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DatePickerHeadline
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DatePickerHeadline"]{1.0000, 1.0000, 1.0000, 1.0000, 0.5477, 0.5750, 1.0000, 0.8889, 0.8000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 13 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 1718 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title DatePickerHeadline
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DatePickerHeadline: [0.93, 0.50] radius: 8, color: #1a7f37
    ClickableText: [0.52, 0.43]
    SparkText: [0.52, 0.08]
    Text · material3: [0.52, 0.27]
    Text · spark-core: [0.52, 0.08]
    TextFieldText: [0.52, 0.44]
    TextLink: [0.52, 0.34]
    FormField.CharactersCount: [0.45, 0.34]
    PriceTag: [0.40, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both are text. Both have text that can set how many lines it shows and show content. | Only this one has text that can announce changes and carry a label. |
| [SparkText](../rhodist-pilot-spark-android/spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both are text. Both have text that can set how many lines it shows and show content. | Only this one has text that can announce changes and carry a label. |
| [Text · material3](material3-text.md) | material3 | Jetpack Compose | 76.5 | Both are text. Both have text that can set how many lines it shows and show content. | Only this one has text that can announce changes and carry a label. |
| [Text · spark-core](../rhodist-pilot-spark-android/spark-core-text.md) | spark-core | Jetpack Compose | 64.9 | Both are text. Both have text that can set how many lines it shows and show content. | Only this one has text that can announce changes and carry a label. |
| [TextFieldText](../rhodist-pilot-spark-android/spark-textfieldtext.md) | spark | Jetpack Compose | 86.5 | Both are text. Both have text that can set how many lines it shows and show content. | Only this one has text that can announce changes and carry a label. |
| [TextLink](../rhodist-pilot-spark-android/spark-textlink.md) | spark | Jetpack Compose | 80.7 | Both are text. Both have text that can set how many lines it shows and show content. | Only this one has text that can announce changes and carry a label. |
| [FormField.CharactersCount](../rhodist-pilot-spark-web/spark-ui-components-formfield-characterscount.md) | @spark-ui/components | React | 80.7 | Both are text. Both have text that can announce changes and show content. | Only this one has text that can set how many lines it shows and carry a label. Only FormField.CharactersCount can appear only sometimes, and has text that can be hidden. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both are text. Both have text that can carry a label and show content. | Only this one has text that can announce changes and set how many lines it shows. Only PriceTag can appear only sometimes. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
