---
name: LayoutWithLinksAndInlineContent
repository: compose/foundation
source: commonMain/androidx/compose/foundation/text/BasicText.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 68.08
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - few todos
  - input documentation
  - locale aware formatting
  - no dead code
  - simple functions
  - small files
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# LayoutWithLinksAndInlineContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LayoutWithLinksAndInlineContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["LayoutWithLinksAndInlineContent"]{1.0000, 0.8750, 0.0000, 0.5714, 0.5375, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, text, onTextLayout, hasInlineContent, inlineContent, style, overflow, softWrap, maxLines, minLines, fontFamilyResolver, selectionController, color, onShowTranslation, autoSize. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Code Quality

- **Unused code.** The component contains 8 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 1275 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["BackgroundTextMeasurement"] --> c["LayoutWithLinksAndInlineContent"]
  p1["LinksComposables"] --> c
```

## Similarity

```mermaid
quadrantChart
    title LayoutWithLinksAndInlineContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LayoutWithLinksAndInlineContent: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.43]
    A · naive-ui: [0.03, 0.57]
    A11yAccordion: [0.03, 0.36]
    A11yAlertDialog: [0.03, 0.36]
    A11yAvatar: [0.03, 0.31]
    A11yBadge: [0.03, 0.36]
    A11yBreadcrumb: [0.03, 0.36]
    A11yButton: [0.03, 0.36]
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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
