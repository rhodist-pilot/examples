---
name: Star
repository: react-component/rate
source: es/Star.js
framework: React
written or installed: installed
owner: none
score: 71.85
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - few todos
  - form integration
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - semantic elements
  - simple functions
  - style overrides
  - tree shakability
very similar components: none
component version: 1.0.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Star

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Star
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Star"]{0.8636, 1.0000, 0.6958, 0.0000, 0.6667, 0.8708, 1.0000, 1.0000, 0.2727, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, index, prefixCls, allowHalf, disabled, onHover, onClick, character, characterRender, focused, count. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 35.0 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: characterRender (slot). _Effort: large._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Star"] --> u0["Rate"]
```

**Components built on Star**

- [Rate](rc-component-rate-rate.md)

## Similarity

```mermaid
quadrantChart
    title Star
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Star: [0.93, 0.50] radius: 8, color: #1a7f37
    Rate: [0.44, 0.52]
    RatingStar: [0.40, 0.58]
    BreadcrumbItem: [0.30, 0.57]
    RadioGroupItem: [0.30, 0.47]
    MenuItem: [0.28, 0.60]
    Toast: [0.28, 0.49]
    Menu.Item: [0.26, 0.55]
    DateRangePopup: [0.25, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Rate](rc-component-rate-rate.md) | @rc-component/rate | React | 73.3 | Both have a radio button that can react to hover, respond to keys, take focus and be pressed. | This one is a list item and Rate is a list. Only Rate has a list that can react to hover, react to focus and take focus. |
| [RatingStar](../rhodist-pilot-spark-web/spark-ui-components-ratingstar.md) | @spark-ui/components | React | 76.8 | Both have a radio button that can react to hover, respond to keys, take focus and be pressed. | This one is a list item and RatingStar is a radio button. Only this one has a radio button in a list item. Only RatingStar has a radio button that can carry a label, show content and change a value. |
| [BreadcrumbItem](../rhodist-pilot-naive-ui/naive-ui-breadcrumbitem.md) | naive-ui | Vue | 76.1 | Both are list items. Both can be pressed, appear only sometimes and show content, and have a list item. | Only this one has a radio button that can react to hover, respond to keys and take focus. Only BreadcrumbItem can mark the current item and go somewhere, and has text that can be hidden. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both have a radio button that can respond to keys, take focus, be pressed and be on or off. | This one is a list item and RadioGroupItem is a radio button. Only this one has a radio button that can react to hover, and has a radio button in a list item. Only RadioGroupItem has a radio button that can react to focus, show content and be disabled. |
| [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) | @rc-component/menu | React | 78.0 | Both are list items. Both can respond to keys, take focus and be pressed, and have a list item. | Only this one has a radio button that can react to hover, respond to keys and take focus. Only MenuItem has a list item that can react to focus, respond to keys and take focus. |
| [Toast](../rhodist-pilot-primitives/radix-ui-react-toast-toast.md) | @radix-ui/react-toast | React | 71.5 | Both are list items. Both can react to hover, respond to keys, take focus and be pressed. | Only this one has a radio button that can react to hover, respond to keys and take focus. Only Toast has a list item that can respond to keys, take focus and react to hover. |
| [Menu.Item](../rhodist-pilot-ant-design/antd-menu-item.md) | antd | React | 74.8 | Both are list items. Both can respond to keys, take focus and be pressed, and have a list item. | Only this one has a radio button that can react to hover, respond to keys and take focus. Only Menu.Item has a list item that can react to focus, respond to keys and take focus. |
| [DateRangePopup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both are list items. Both can react to hover, take focus and be pressed, and have a list item. | Only this one has a radio button that can respond to keys and be on or off. Only DateRangePopup has a list item that can react to hover and be pressed, and has a list that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
