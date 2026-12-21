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
rhodist version: source-42e1f44fabbe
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

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 17 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 79. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 374 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `SliderThumb.mjs:58`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SliderThumb.mjs:60`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SliderThumb.mjs:75`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, aria-describedby, aria-label, aria-labelledby, id. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 11.5 KB of code from outside its repository, most of it from @floating-ui/utils, use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 34554 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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
    Button: [0.19, 0.68]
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
| [Button](base-ui-react-button.md) | @base-ui/react | React | 87.0 | Both can be pressed and show content. | Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
