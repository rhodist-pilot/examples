---
name: Indent
repository: react-component/tree
source: es/Indent.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 69.03
findings:
  - component description
  - composed content
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - pluralization
  - style overrides
  - tree shakability
very similar components: none
component version: 1.5.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Indent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Indent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Indent"]{1.0000, 1.0000, 0.7500, 0.0000, 0.5952, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, level, isStart, isEnd. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Indent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Indent: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIBadge: [0.59, 0.79]
    SparkUIDivider: [0.59, 0.70]
    FocusScope: [0.58, 0.80]
    CircularMeter.Value: [0.44, 0.54]
    ComboboxIcon: [0.44, 0.76]
    ItemIndicator: [0.44, 0.72]
    MenuCheckboxItemIndicator: [0.44, 0.80]
    MenuRadioItemIndicator: [0.44, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUIBadge](../rhodist-pilot-spark-ios/spark-sparkuibadge.md) | Spark | UIKit | 86.6 | Both have text that can be hidden. | Not found in this one: what it is for and what it is made of. Not found in SparkUIBadge: what it is for. |
| [SparkUIDivider](../rhodist-pilot-spark-ios/spark-sparkuidivider.md) | Spark | UIKit | 81.3 | Both have text that can be hidden. | Not found in this one: what it is for and what it is made of. Not found in SparkUIDivider: what it is for. |
| [FocusScope](../adobe-react-spectrum/react-aria-focus-focusscope.md) | @react-aria/focus | React | 87.0 | Both have text that can be hidden. | Only FocusScope can show content. Not found in this one: what it is for and what it is made of. Not found in FocusScope: what it is for. |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden. | Only CircularMeter.Value has text that can show content. Not found in this one: what it is for and what it is made of. Not found in CircularMeter.Value: what it is for. |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden. | Only ComboboxIcon has text that can show content. Not found in either: what it is for and what it is made of. |
| [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) | @base-ui/react | React | 82.1 | Both have text that can be hidden. | Only ItemIndicator has text that can show content. Not found in either: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](../mui-base-ui/base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden. | Only MenuCheckboxItemIndicator has text that can show content. Not found in either: what it is for and what it is made of. |
| [MenuRadioItemIndicator](../mui-base-ui/base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden. | Only MenuRadioItemIndicator has text that can show content. Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
