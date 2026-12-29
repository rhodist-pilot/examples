---
name: MenuInput
repository: mui/base-ui
source: menu/input/MenuInput.mjs
framework: React
written or installed: installed
author: MUI Team
score: 86.57
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components:
  - FilterDropdownInput
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["MenuInput"]{1.0000, 0.8000, 1.0000, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 30.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuInput.mjs:29`: Variable 'onKeyDown' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["FilterDropdownInput"] --> c["MenuInput"]
```

## Similarity

```mermaid
quadrantChart
    title MenuInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuInput: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterDropdownInput: [0.90, 0.23]
    TopSearchBar: [0.34, 0.38]
    App: [0.18, 0.03]
    ComboboxInput: [0.10, 0.33]
    PinInput: [0.10, 0.26]
    InputNumber: [0.09, 0.30]
    NzCalendar: [0.09, 0.15]
    NzCalendarHeader: [0.09, 0.11]
```

The most similar is FilterDropdownInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterDropdownInput](base-ui-react-filterdropdowninput.md) | @base-ui/react | React | 70.5 | Both are search fields. Both have a search field that can track an active item, control another part, be disabled and react to focus. | Only this one can show content. |
| [TopSearchBar](../compose-material3/material3-topsearchbar.md) | material3 | Jetpack Compose | 79.6 | Both are search fields. Both can show content, and have a search field that can change a value and hold a value. | Only this one has a search field that can track an active item, control another part and be disabled. Only TopSearchBar can appear elsewhere on the page, has a search field that can show content, and has room for content in a search field. |
| [App](../rhodist-pilot-headlessui/playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) | playground-react | React | 51.4 | Both are search fields. Both can be pressed and show content, and have a search field. | Only this one has a search field that can track an active item, control another part and be disabled. Only App has a search field that can show a hint, has a button that can carry a label, and has an image that can show an image or media. |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both can track an active item, suggest entries, control another part and react to focus. | This one is a search field and ComboboxInput is a combo box. Only this one has a search field that can react to hover, ask for a kind of keyboard and be pressed. Only ComboboxInput has a combo box that can take focus, carry a label and show content. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both can ask for a kind of keyboard, suggest entries, react to focus and react to hover. | This one is a search field and PinInput is a text field. Only this one has a search field that can track an active item, control another part and be pressed. Only PinInput has a text field that can check a pattern, react to pasting and limit its length. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both can suggest entries, react to focus, react to hover and hold a value. | This one is a search field and InputNumber is a number field. Only this one has a search field that can track an active item, control another part and ask for a kind of keyboard. Only InputNumber has a number field that can be read-only, move in steps and keep a value within limits. |
| [NzCalendar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both can suggest entries, react to hover, hold a value and change a value. | Only this one has a search field that can track an active item, control another part and be disabled. Only NzCalendar has a text field that can suggest entries, take focus when shown and be disabled. Not found in NzCalendar: what it is for. |
| [NzCalendarHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both can suggest entries, react to hover, hold a value and change a value. | Only this one has a search field that can track an active item, control another part and be disabled. Only NzCalendarHeader has a text field that can suggest entries, take focus when shown and be disabled. Not found in NzCalendarHeader: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
