---
name: Rate
repository: react-component/rate
source: es/Rate.js
framework: React
written or installed: installed
owner: none
score: 73.33
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - tree shakability
very similar components: none
component version: 1.0.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Rate

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Rate
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Rate"]{1.0000, 1.0000, 0.8010, 0.0249, 0.6667, 0.7500, 1.0000, 0.0000, 0.3479, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, allowClear, style, prefixCls, onChange, onHoverChange, className, tabIndex, onFocus, onBlur, onKeyDown, onMouseEnter, onMouseLeave, id, autoFocus, direction, allowHalf, disabled, character, characterRender, count. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 35.0 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 37. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Rate.js:1`: '\_extends' is a function.
  - `Rate.js:151`: React Hook useEffect has missing dependencies: 'triggerFocus', 'autoFocus', and 'disabled'
  - `Rate.js:157`: Do not use `new Array(singleArgument)`.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: characterRender (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Star"] --> c["Rate"]
```

## Similarity

```mermaid
quadrantChart
    title Rate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Rate: [0.93, 0.50] radius: 8, color: #1a7f37
    NzRate: [0.55, 0.43]
    Star: [0.44, 0.48]
    RatingStar: [0.28, 0.56]
    NzTabNavOperation: [0.28, 0.52]
    ScrollingList.Items: [0.26, 0.60]
    Paragraph: [0.25, 0.47]
    NzPaginationDefault: [0.25, 0.40]
    RadioGroupItem: [0.25, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzRate](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzrate.md) | ng-zorro-antd | Angular | 69.1 | Both are lists. Both have a list that can react to hover, react to focus, take focus and respond to keys. | Only this one has a radio button that can react to hover, respond to keys and take focus. |
| [Star](rc-component-rate-star.md) | @rc-component/rate | React | 71.8 | Both have a radio button that can react to hover, respond to keys, take focus and be pressed. | This one is a list and Star is a list item. Only this one has a list that can react to hover, react to focus and take focus. |
| [RatingStar](../rhodist-pilot-spark-web/spark-ui-components-ratingstar.md) | @spark-ui/components | React | 76.8 | Both have a radio button that can react to hover, respond to keys, take focus and be pressed. | This one is a list and RatingStar is a radio button. Only this one has a list that can react to hover, react to focus and take focus. Only RatingStar has a radio button that can carry a label, show content and change a value. |
| [NzTabNavOperation](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both are lists. Both can react to hover, take focus and be pressed, and have a list item in a list. | Only this one has a list that can react to focus, take focus and respond to keys. Only NzTabNavOperation has a button that can be hidden and react to hover, and has a list item that can be pressed. |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both are lists. Both can show content, and have a list that can respond to keys. | Only this one has a list that can react to hover, react to focus and take focus. Only ScrollingList.Items has a list that can show content, and has room for content in a list. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both are lists. Both can appear only sometimes, and have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. |
| [NzPaginationDefault](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both can appear only sometimes and show content, and have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzPaginationDefault has a list item that can be disabled and show content. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both have a radio button that can respond to keys, take focus, be pressed and be on or off. | This one is a list and RadioGroupItem is a radio button. Only this one has a list that can react to hover and take focus, and has a radio button that can react to hover. Only RadioGroupItem has a radio button that can show content, be disabled and change a value. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
