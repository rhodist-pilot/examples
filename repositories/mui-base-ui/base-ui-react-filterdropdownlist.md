---
name: FilterDropdownList
repository: mui/base-ui
source: filter-dropdown/list/FilterDropdownList.mjs
framework: React
written or installed: installed
author: MUI Team
score: 67.46
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - typed inputs
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FilterDropdownList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterDropdownList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["FilterDropdownList"]{1.0000, 0.5000, 0.0000, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, id. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'render', 'className', 'style', 'id', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: render, className, style, id. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `FilterDropdownList.mjs:18`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FilterDropdownList.mjs:19`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FilterDropdownList.mjs:20`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `FilterDropdownList.mjs:21`: Variable 'idProp' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["FilterDropdownList"] --> u0["MenuFilterList"]
```

**Components built on FilterDropdownList**

- [MenuFilterList](base-ui-react-menufilterlist.md)

## Similarity

```mermaid
quadrantChart
    title FilterDropdownList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterDropdownList: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuFilterList: [0.24, 0.71]
    MenuItem: [0.24, 0.77]
    RangeCalendarDay: [0.20, 0.41]
    WaToastItem: [0.20, 0.59]
    HoverCardTrigger: [0.19, 0.53]
    NzRate: [0.19, 0.53]
    ComboboxOption: [0.18, 0.66]
    ListboxOption: [0.18, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuFilterList](base-ui-react-menufilterlist.md) | @base-ui/react | React | 80.1 | Both can react to focus, react to hover, take focus and be pressed. | Not found in this one: what it is for. |
| [MenuItem](../rhodist-pilot-headlessui/headlessui-vue-menuitem.md) | @headlessui/vue | Vue | 83.6 | Both can react to focus, react to hover, take focus and be pressed. | Only MenuItem has a menu item that can be disabled. Not found in this one: what it is for. |
| [RangeCalendarDay](../rhodist-pilot-bits-ui/bits-ui-rangecalendarday.md) | bits-ui | Svelte | 62.2 | Both can react to focus, react to hover, take focus and be pressed. | Only RangeCalendarDay can appear only sometimes, and has a button that can carry a label and be disabled. Not found in this one: what it is for. |
| [WaToastItem](../rhodist-pilot-webawesome/awesome-me-webawesome-watoastitem.md) | @awesome.me/webawesome | Lit | 72.6 | Both can react to focus, react to hover, be pressed and show content. | Only this one can take focus. Only WaToastItem has a button that can carry a label. Not found in either: what it is for. |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.0 | Both can react to focus, react to hover, be pressed and show content. | Only this one can take focus. Only HoverCardTrigger can appear only sometimes, and has a link that can go somewhere. Not found in this one: what it is for. |
| [NzRate](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzrate.md) | ng-zorro-antd | Angular | 69.1 | Both can react to focus, react to hover and take focus. | Only this one can be pressed and show content. Only NzRate has a list that can respond to keys, and has a list item in a list. Not found in this one: what it is for. |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both can react to focus, react to hover, take focus and be pressed. | Only ComboboxOption has an option that can be disabled and be selected. Not found in this one: what it is for. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both can react to focus, react to hover, take focus and be pressed. | Only ListboxOption has an option that can be disabled and be selected. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
