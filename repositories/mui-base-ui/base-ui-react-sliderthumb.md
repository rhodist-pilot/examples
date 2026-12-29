---
name: SliderThumb
repository: mui/base-ui
source: slider/thumb/SliderThumb.mjs
framework: React
written or installed: installed
author: MUI Team
score: 76.09
findings:
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - locale aware formatting
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SliderThumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderThumb
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SliderThumb"]{1.0000, 0.7119, 0.8413, 0.8572, 0.6461, 1.0000, 0.0000, 0.0556, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 17 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 79 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 374 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SliderThumb.mjs:58`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SliderThumb.mjs:60`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SliderThumb.mjs:75`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Input documentation.** Undocumented inputs: children, aria-describedby, aria-label, aria-labelledby, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 11.5 KB of code from outside its repository, mostly from @floating-ui/utils, use-sync-external-store. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 34.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SliderThumb"] --> u0["Slider.Thumb"]
```

**Components built on SliderThumb**

- [Slider.Thumb](../rhodist-pilot-spark-web/spark-ui-components-slider-thumb.md)

## Similarity

```mermaid
quadrantChart
    title SliderThumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderThumb: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.19, 0.57]
    AlertDialog.Cancel: [0.19, 0.57]
    AlertDialogAction: [0.19, 0.45]
    AlertDialogCancel: [0.19, 0.45]
    AlertDialogTest: [0.19, 0.50]
    Banner: [0.19, 0.28]
    BaseAction: [0.19, 0.52]
    Button: [0.19, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogTest](../rhodist-pilot-bits-ui/tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both can be pressed and show content. | Only AlertDialogTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both can be pressed and show content. | Not found in either: what it is for. |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both can be pressed and show content. | Only BaseAction has room for content in a button. Not found in this one: what it is for. |
| [Button](base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both can be pressed and show content. | Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
