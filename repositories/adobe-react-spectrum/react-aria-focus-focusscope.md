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
rhodist version: source-253f0ffe9790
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

- **Complexity.** One function has 52 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 754 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `FocusScope.tsx:130`: Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong.
  - `FocusScope.tsx:712`: The ref's value `.current` is accessed directly in the effect cleanup function.
  - `FocusScope.tsx:713`: The ref's value `.current` is accessed directly in the effect cleanup function.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 26.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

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
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
