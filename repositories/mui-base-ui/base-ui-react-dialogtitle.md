---
name: DialogTitle
repository: mui/base-ui
source: dialog/title/DialogTitle.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.25
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - AccordionHeader · @base-ui/react
  - AccordionHeader · @radix-ui/react-accordion
  - AlertDialog.Title
  - AlertDialogTitle
  - Dialog.Title
  - DialogTitle · @radix-ui/react-dialog
  - Drawer.Title
  - PopoverTitle
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DialogTitle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogTitle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["DialogTitle"]{1.0000, 0.8000, 0.4286, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `DialogTitle.mjs:15`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `DialogTitle.mjs:16`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `DialogTitle.mjs:17`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["DialogTitle"] --> u0["AlertDialog.Title"]
  c --> u1["Dialog.Title"]
  c --> u2["Drawer.Title"]
```

**Components built on DialogTitle**

- [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md)
- [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md)
- [Drawer.Title](../rhodist-pilot-spark-web/spark-ui-components-drawer-title.md)

## Similarity

```mermaid
quadrantChart
    title DialogTitle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogTitle · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionHeader · base-ui/react: [0.75, 0.53]
    AccordionHeader · radix-ui/react-accordion: [0.75, 0.38]
    AlertDialog.Title: [0.75, 0.41]
    AlertDialogTitle: [0.75, 0.38]
    Dialog.Title: [0.75, 0.41]
    DialogTitle · radix-ui/react-dialog: [0.75, 0.40]
    Drawer.Title: [0.75, 0.41]
    PopoverTitle: [0.75, 0.53]
```

The most similar is AccordionHeader · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionHeader · @base-ui/react](base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both are headings. Both have a heading that can show content. | — |
| [AccordionHeader · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.9 | Both are headings. Both have a heading that can show content. | — |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [AlertDialogTitle](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are headings. Both have a heading that can show content. | — |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [DialogTitle · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtitle.md) | @radix-ui/react-dialog | React | 74.2 | Both are headings. Both have a heading that can show content. | — |
| [Drawer.Title](../rhodist-pilot-spark-web/spark-ui-components-drawer-title.md) | @spark-ui/components | React | 74.6 | Both are headings. Both have a heading that can show content. | — |
| [PopoverTitle](base-ui-react-popovertitle.md) | @base-ui/react | React | 82.3 | Both are headings. Both have a heading that can show content. | — |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
