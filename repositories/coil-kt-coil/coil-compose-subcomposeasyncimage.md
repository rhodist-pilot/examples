---
name: SubcomposeAsyncImage
repository: coil-kt/coil
source: commonMain/coil3/compose/SingletonSubcomposeAsyncImage.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 83.55
findings:
  - component description
  - few inputs
  - input defaults
  - input documentation
  - input naming
  - locale aware formatting
  - tree shakability
very similar components: none
component version: 3.6.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SubcomposeAsyncImage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SubcomposeAsyncImage
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SubcomposeAsyncImage"]{1.0000, 0.7958, 0.5357, 0.8334, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: transform. _Effort: small._

#### API Design

- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: loading (slot), success (slot), error (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SubcomposeAsyncImage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SubcomposeAsyncImage: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.17]
    A · naive-ui: [0.03, 0.31]
    A11yAccordion: [0.03, 0.10]
    A11yAlertDialog: [0.03, 0.10]
    A11yAvatar: [0.03, 0.05]
    A11yBadge: [0.03, 0.10]
    A11yBreadcrumb: [0.03, 0.10]
    A11yButton: [0.03, 0.10]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A · docs](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | — | Only A · docs has a link that can open somewhere else, show content and go somewhere. Not found in this one: what it is for and what it is made of. |
| [A · naive-ui](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | — | Only A · naive-ui can show content. Not found in this one: what it is for and what it is made of. Not found in A · naive-ui: what it is for. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | — | Only A11yAccordion has a region that can carry a label, and has a button that can control another part and open and close. Not found in this one: what it is for and what it is made of. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | — | Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yAvatar](../rhodist-pilot-spark-web/spark-a11yavatar.md) | spark | React | 56.8 | — | Only A11yAvatar has a status that can carry a label and show content, and has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yBadge](../rhodist-pilot-spark-web/spark-a11ybadge.md) | spark | React | 59.7 | — | Only A11yBadge has a status that can carry a label and show content, and has a button that can announce changes. Not found in this one: what it is for and what it is made of. |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | — | Only A11yBreadcrumb has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | — | Only A11yButton has a button that can announce changes, show that it is busy and be disabled. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
