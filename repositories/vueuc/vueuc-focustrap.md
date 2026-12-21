---
name: FocusTrap
repository: vueuc
source: es/focus-trap/src/index.js
framework: Vue
written or installed: installed
author: 07akioni
score: 77.21
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - ssr compatibility
very similar components: none
component version: 0.4.66
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FocusTrap

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusTrap
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FocusTrap"]{1.0000, 1.0000, 0.9524, 0.0000, 0.7143, 0.7500, 1.0000, 0.7143, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, active, autoFocus, onEsc, initialFocusTo, finalFocusTo, returnFocusOnDeactivated. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 13.5 KB of code from outside its repository, most of it from evtd, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 45. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `index.js:39`: Expected expression to be used
  - `index.js:104`: Expected expression to be used
  - `index.js:120`: Expected expression to be used

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["FocusTrap"] --> u0["BodyWrapper"]
  c --> u1["DrawerBodyWrapper"]
```

**Components built on FocusTrap**

- [BodyWrapper](../rhodist-pilot-naive-ui/naive-ui-bodywrapper.md)
- [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md)

## Similarity

```mermaid
quadrantChart
    title FocusTrap
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusTrap: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverPanel: [0.37, 0.55]
    PopoverButton: [0.33, 0.55]
    NavigationMenuViewport: [0.27, 0.52]
    Affix: [0.23, 0.53]
    CalendarHeading: [0.23, 0.30]
    CommandGroup: [0.23, 0.39]
    CommandSeparator: [0.23, 0.38]
    SegmentedGauge.Segment: [0.23, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverPanel](../rhodist-pilot-headlessui/headlessui-vue-popoverpanel.md) | @headlessui/vue | Vue | 79.9 | Both can react to focus, be hidden and appear only sometimes, and have room for content. | Only this one can take focus. Only PopoverPanel can show content. Not found in this one: what it is for. |
| [PopoverButton](../rhodist-pilot-headlessui/headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both can react to focus, be hidden and appear only sometimes. | Only this one can take focus. Only PopoverButton can show content. Not found in this one: what it is for. Not found in PopoverButton: what it is made of. |
| [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) | @base-ui/react | React | 78.5 | Both can react to focus, be hidden, take focus and appear only sometimes. | Only NavigationMenuViewport has text that can show content. Not found in either: what it is for. |
| [Affix](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both can be hidden and appear only sometimes, and have room for content. | Only this one can react to focus and take focus. Only Affix can show content. Not found in either: what it is for. |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 65.3 | Both can be hidden and appear only sometimes, and have room for content. | Only this one can react to focus and take focus. Only CalendarHeading can show content. Not found in either: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden and appear only sometimes, and have room for content. | Only this one can react to focus and take focus. Only CommandGroup can show content. Not found in either: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden and appear only sometimes, and have room for content. | Only this one can react to focus and take focus. Only CommandSeparator can show content. Not found in either: what it is for. |
| [SegmentedGauge.Segment](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge-segment.md) | @spark-ui/components | React | 82.3 | Both can be hidden and appear only sometimes, and have room for content. | Only this one can react to focus and take focus. Only SegmentedGauge.Segment can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
