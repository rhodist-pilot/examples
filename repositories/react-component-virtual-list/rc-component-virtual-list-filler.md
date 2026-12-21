---
name: Filler
repository: react-component/virtual-list
source: es/Filler.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 71.46
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - style overrides
  - tree shakability
very similar components: none
component version: 1.6.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Filler

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Filler
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Filler"]{1.0000, 0.7778, 0.1143, 0.5952, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, offsetX, scrollWidth, children, onInnerResize, innerProps, rtl, extra. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 47.5 KB of code from outside its repository, most of it from @rc-component/util, react-is, @rc-component/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: extra (slot). _Effort: large._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Filler.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["ResizeObserver"] --> c["Filler"]
  c --> u0["List"]
```

**Components built on Filler**

- [List](rc-component-virtual-list-list.md)

## Similarity

```mermaid
quadrantChart
    title Filler
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Filler: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.52]
    Affix: [0.14, 0.40]
    Ai: [0.14, 0.76]
    AlertDescription: [0.14, 0.23]
    AlertDialog: [0.14, 0.49]
    AlertDialog.Body: [0.14, 0.62]
    AlertDialogProvider: [0.14, 0.71]
    AnimatedButtons: [0.14, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
