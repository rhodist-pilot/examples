---
name: StarUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/StarUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 78.12
findings:
  - color tokens
  - edge case coverage
  - few hardcoded values
  - few inputs
  - input documentation
  - style overrides
  - text overflow handling
  - theme compatibility
  - typed inputs
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# StarUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StarUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["StarUIView"]{0.3920, 0.9436, 0.7338, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: configuration, bounds. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### API Design

- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: isCachingEnabled. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["StarUIView"] --> u0["RatingDisplayUIView"]
```

**Components built on StarUIView**

- [RatingDisplayUIView](spark-ratingdisplayuiview.md)

## Similarity

```mermaid
quadrantChart
    title StarUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StarUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.26]
    A · naive-ui: [0.03, 0.41]
    A11yAccordion: [0.03, 0.19]
    A11yAlertDialog: [0.03, 0.19]
    A11yAvatar: [0.03, 0.15]
    A11yBadge: [0.03, 0.19]
    A11yBreadcrumb: [0.03, 0.19]
    A11yButton: [0.03, 0.19]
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
