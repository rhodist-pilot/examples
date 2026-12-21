---
name: NumberFieldScrubArea
repository: mui/base-ui
source: number-field/scrub-area/NumberFieldScrubArea.mjs
framework: React
written or installed: installed
author: MUI Team
score: 89.26
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NumberFieldScrubArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NumberFieldScrubArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NumberFieldScrubArea"]{1.0000, 1.0000, 0.8667, 1.0000, 0.8572, 0.6667, 1.0000, 0.4167, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 40. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `NumberFieldScrubArea.mjs:34`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldScrubArea.mjs:35`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldScrubArea.mjs:39`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldScrubArea.mjs:273`: Catch parameter 'error' is caught but never used.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 24356 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NumberFieldScrubAreaContext.Provider"] --> c["NumberFieldScrubArea"]
```

## Similarity

```mermaid
quadrantChart
    title NumberFieldScrubArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NumberFieldScrubArea: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.19, 0.35]
    AlertDialog.Cancel: [0.19, 0.35]
    AlertDialogAction: [0.19, 0.23]
    AlertDialogCancel: [0.19, 0.23]
    AlertDialogTest: [0.19, 0.28]
    Banner: [0.19, 0.06]
    BaseAction: [0.19, 0.30]
    Button: [0.19, 0.46]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
