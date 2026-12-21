---
name: Cell
repository: react-component/table
source: es/Cell/index.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, afc163@gmail.com
score: 68
findings:
  - component description
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Cell

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Cell
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Cell"]{1.0000, 0.5291, 0.0381, 0.5238, 0.7500, 1.0000, 1.0000, 0.1333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, record, dataIndex, render, component, children, colSpan, rowSpan, scope, ellipsis, align, shouldCellUpdate, fixStart, fixEnd, fixedStartShadow, fixedEndShadow, offsetFixedStartShadow, offsetFixedEndShadow, zIndex, zIndexReverse, allColsFixedLeft, appendNode, additionalProps, originRowSpan, rowType, isSticky. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 26 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 45.9 KB of code from outside its repository, most of it from @rc-component/util, react-is, @rc-component/context. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 30 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: appendNode (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 42. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  c["Cell"] --> u0["ResponseBodyLine"]
```

**Components built on Cell**

- [ResponseBodyLine](rc-component-table-responsebodyline.md)

## Similarity

```mermaid
quadrantChart
    title Cell
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Cell · rc-component/table: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemo: [0.55, 0.27]
    AvatarFallback: [0.55, 0.56]
    BackgroundColorPreview: [0.55, 0.19]
    BitsConfigDirectionTest: [0.55, 0.54]
    Cell · antd: [0.55, 0.61]
    CheckboxIndicator: [0.55, 0.76]
    Combobox: [0.55, 0.33]
    CommandRerenderTest: [0.55, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 71.5 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [BackgroundColorPreview](../rhodist-pilot-spark-web/spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Cell · antd](../rhodist-pilot-ant-design/antd-cell.md) | antd | React | 74.8 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 83.8 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Combobox](../rhodist-pilot-bits-ui/docs-combobox.md) | docs | Svelte | 57.7 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [CommandRerenderTest](../rhodist-pilot-bits-ui/tests-commandrerendertest.md) | tests | Svelte | 66.8 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
