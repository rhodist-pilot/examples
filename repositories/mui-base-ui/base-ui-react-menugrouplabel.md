---
name: MenuGroupLabel
repository: mui/base-ui
source: menu/group-label/MenuGroupLabel.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.97
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuGroupLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuGroupLabel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuGroupLabel"]{1.0000, 1.0000, 0.8000, 0.4286, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `MenuGroupLabel.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuGroupLabel.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuGroupLabel.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["MenuGroupLabel"] --> u0["Menu.GroupLabel"]
```

**Components built on MenuGroupLabel**

- [Menu.GroupLabel](../rhodist-pilot-spark-web/spark-ui-components-menu-grouplabel.md)

## Similarity

```mermaid
quadrantChart
    title MenuGroupLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuGroupLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Overlay: [0.46, 0.39]
    Avatar.Placeholder: [0.46, 0.50]
    Carousel.Slide: [0.46, 0.50]
    CollapsibleContent: [0.46, 0.45]
    ComboboxArrow: [0.46, 0.54]
    ComboboxBackdrop: [0.46, 0.54]
    ComboboxGroupLabel: [0.46, 0.50]
    Dialog.Overlay: [0.46, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Carousel.Slide](../rhodist-pilot-spark-web/spark-ui-components-carousel-slide.md) | @spark-ui/components | React | 81.0 | Both can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Carousel.Slide: what it is for. |
| [CollapsibleContent](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsiblecontent.md) | @radix-ui/react-collapsible | React | 78.0 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxArrow](base-ui-react-comboboxarrow.md) | @base-ui/react | React | 83.7 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxBackdrop](base-ui-react-comboboxbackdrop.md) | @base-ui/react | React | 83.7 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxGroupLabel](base-ui-react-comboboxgrouplabel.md) | @base-ui/react | React | 81.0 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Dialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-dialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
