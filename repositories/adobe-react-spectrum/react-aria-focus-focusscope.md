---
name: FocusScope
repository: adobe/react-spectrum
source: src/FocusScope.tsx
framework: React
written or installed: installed
owner: none
score: 86.98
findings:
  - element access
  - few runtime dependencies
  - input defaults
  - null tolerance
  - simple functions
  - small files
  - style overrides
very similar components: none
component version: 3.20.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FocusScope

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusScope
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FocusScope"]{1.0000, 0.7143, 1.0000, 0.8572, 0.6239, 1.0000, 1.0000, 0.6667, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 52. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 754 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FocusScope.tsx:130`: Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong.
  - `FocusScope.tsx:712`: The ref's value `.current` is accessed directly in the effect cleanup function.
  - `FocusScope.tsx:713`: The ref's value `.current` is accessed directly in the effect cleanup function.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 26050 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusContext.Provider"] --> c["FocusScope"]
```

## Similarity

```mermaid
quadrantChart
    title FocusScope
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusScope: [0.93, 0.50] radius: 8, color: #1a7f37
    Indent: [0.58, 0.20]
    SparkUIBadge: [0.48, 0.49]
    SparkUIDivider: [0.48, 0.41]
    CircularMeter.Value: [0.47, 0.25]
    Meter.Value: [0.47, 0.30]
    Progress.Value: [0.47, 0.25]
    ComboboxIcon: [0.45, 0.46]
    ItemIndicator: [0.45, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Indent](../react-component-tree/rc-component-tree-indent.md) | @rc-component/tree | React | 69.0 | Both have text that can be hidden. | Only this one can show content. Not found in this one: what it is for. Not found in Indent: what it is for and what it is made of. |
| [SparkUIBadge](../rhodist-pilot-spark-ios/spark-sparkuibadge.md) | Spark | UIKit | 86.6 | Both have text that can be hidden. | Only this one can show content, and has room for content. Only SparkUIBadge has text. Not found in either: what it is for. |
| [SparkUIDivider](../rhodist-pilot-spark-ios/spark-sparkuidivider.md) | Spark | UIKit | 81.3 | Both have text that can be hidden. | Only this one can show content, and has room for content. Only SparkUIDivider has text. Not found in either: what it is for. |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both can show content, have text that can be hidden, and have room for content. | Only CircularMeter.Value has text that can show content. Not found in either: what it is for. |
| [Meter.Value](../rhodist-pilot-spark-web/spark-ui-components-meter-value.md) | @spark-ui/components | React | 74.8 | Both can show content, have text that can be hidden, and have room for content. | Only Meter.Value has text that can show content. Not found in either: what it is for. |
| [Progress.Value](../rhodist-pilot-spark-web/spark-ui-components-progress-value.md) | @spark-ui/components | React | 71.7 | Both can show content, have text that can be hidden, and have room for content. | Only Progress.Value has text that can show content. Not found in either: what it is for. |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both can show content, and have text that can be hidden. | Only ComboboxIcon has text that can show content. Not found in this one: what it is for. Not found in ComboboxIcon: what it is for and what it is made of. |
| [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) | @base-ui/react | React | 82.1 | Both can show content, and have text that can be hidden. | Only ItemIndicator has text that can show content. Not found in this one: what it is for. Not found in ItemIndicator: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
