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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, active, autoFocus, onEsc, initialFocusTo, finalFocusTo, returnFocusOnDeactivated. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 13.5 KB of code from outside its repository, mostly from evtd, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 45 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:39`: Expected expression to be used
  - `index.js:104`: Expected expression to be used
  - `index.js:120`: Expected expression to be used

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
