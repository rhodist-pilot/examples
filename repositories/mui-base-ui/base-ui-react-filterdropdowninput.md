---
name: FilterDropdownInput
repository: mui/base-ui
source: filter-dropdown/input/FilterDropdownInput.mjs
framework: React
written or installed: installed
author: MUI Team
score: 70.52
findings:
  - component description
  - composed content
  - few runtime dependencies
  - form integration
  - import hygiene
  - input documentation
  - required input defaults
  - simple functions
  - typed inputs
very similar components:
  - MenuInput
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FilterDropdownInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterDropdownInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FilterDropdownInput"]{1.0000, 1.0000, 0.5000, 0.0000, 0.8572, 0.8542, 1.0000, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, id, disabled, activeItemId, navigationProps. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'render', 'className', 'style', 'id', 'disabled', 'activeItemId', 'navigationProps', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: render, className, style, id, disabled, activeItemId, navigationProps. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FilterDropdownInput.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FilterDropdownInput.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FilterDropdownInput.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["FilterDropdownInput"] --> u0["MenuInput"]
```

**Components built on FilterDropdownInput**

- [MenuInput](base-ui-react-menuinput.md)

## Similarity

```mermaid
quadrantChart
    title FilterDropdownInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterDropdownInput: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuInput: [0.90, 0.77]
    TopSearchBar: [0.34, 0.65]
    App: [0.18, 0.18]
    ComboboxInput: [0.10, 0.59]
    PinInput: [0.09, 0.52]
    InputNumber: [0.09, 0.57]
    NzCalendar: [0.09, 0.41]
    NzCalendarHeader: [0.09, 0.38]
```

The most similar is MenuInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuInput](base-ui-react-menuinput.md) | @base-ui/react | React | 86.6 | Both are search fields. Both have a search field that can track an active item, control another part, be disabled and react to focus. | Only MenuInput can show content. |
| [TopSearchBar](../compose-material3/material3-topsearchbar.md) | material3 | Jetpack Compose | 79.6 | Both are search fields. Both have a search field that can change a value and hold a value. | Only this one has a search field that can track an active item, control another part and be disabled. Only TopSearchBar can appear elsewhere on the page, has a search field that can show content, and has room for content in a search field. |
| [App](../rhodist-pilot-headlessui/playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) | playground-react | React | 51.4 | Both are search fields. Both can be pressed, and have a search field. | Only this one has a search field that can track an active item, control another part and be disabled. Only App has a search field that can show a hint, has a button that can carry a label, and has an image that can show an image or media. |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both can track an active item, suggest entries, control another part and react to focus. | This one is a search field and ComboboxInput is a combo box. Only this one has a search field that can react to hover, ask for a kind of keyboard and be pressed. Only ComboboxInput has a combo box that can take focus, carry a label and show content. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both can ask for a kind of keyboard, suggest entries, react to focus and react to hover. | This one is a search field and PinInput is a text field. Only this one has a search field that can track an active item, control another part and be pressed. Only PinInput has a text field that can check a pattern, react to pasting and limit its length. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both can suggest entries, react to focus, react to hover and hold a value. | This one is a search field and InputNumber is a number field. Only this one has a search field that can track an active item, control another part and ask for a kind of keyboard. Only InputNumber has a number field that can be read-only, move in steps and keep a value within limits. |
| [NzCalendar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both can suggest entries, react to hover, hold a value and change a value. | Only this one has a search field that can track an active item, control another part and be disabled. Only NzCalendar has a text field that can suggest entries, take focus when shown and be disabled. Not found in NzCalendar: what it is for. |
| [NzCalendarHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both can suggest entries, react to hover, hold a value and change a value. | Only this one has a search field that can track an active item, control another part and be disabled. Only NzCalendarHeader has a text field that can suggest entries, take focus when shown and be disabled. Not found in NzCalendarHeader: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
