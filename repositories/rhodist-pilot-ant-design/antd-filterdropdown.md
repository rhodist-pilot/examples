---
name: FilterDropdown
repository: rhodist-pilot/ant-design
source: components/table/hooks/useFilter/FilterDropdown.tsx
framework: React
written or installed: written
owner: none
score: 52.49
findings:
  - component description
  - edge case coverage
  - element access
  - few hardcoded values
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - spacing tokens
  - style overrides
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FilterDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FilterDropdown"]{0.6250, 0.2629, 0.6048, 0.2143, 0.0000, 0.5000, 0.6011, 1.0000, 1.0000, 0.6667, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: tablePrefixCls, prefixCls, dropdownPrefixCls, column, filterState, filterOnClose, filterMultiple, filterMode, filterSearch, columnKey, children, triggerFilter, locale, getPopupContainer, filterResetToDefaultFilteredValue, rootClassName. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 420.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 56.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 765.1 KB of code from outside its repository, mostly from @rc-component/tree, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 55 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 536 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `FilterDropdown.tsx:247`: React Hook useEffect has a missing dependency: 'onSelectKeys'
  - `FilterDropdown.tsx:271`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: triggerFilter (event). Rename them to match. _Effort: large._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dropdown"] --> c["FilterDropdown"]
```

## Similarity

```mermaid
quadrantChart
    title FilterDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    NzInputWrapper: [0.49, 0.88]
    TabsTest: [0.44, 0.80]
    NzPageHeader: [0.43, 0.78]
    NzAlert: [0.39, 0.97]
    ComboboxClear: [0.39, 0.97]
    CopyBtn: [0.38, 0.76]
    BaseInput: [0.36, 0.89]
    Combobox.ClearButton: [0.34, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only this one has a button. Only NzInputWrapper has a button that can be pressed, and has a button in text and room for content in a button. Not found in either: what it is for. |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only this one has room for content in text, a button and text. Only TabsTest has a button that can be pressed, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in text. Only NzPageHeader can be pressed. Not found in either: what it is for. |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in text and room for content. Only NzAlert has a button that can be pressed, and has text in a button. Not found in either: what it is for. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both can appear only sometimes, and have a button that can take focus and show content. | Only this one has text that can show content, and has room for content in text. Only ComboboxClear has a button that can be pressed. Not found in this one: what it is for. |
| [CopyBtn](antd-copybtn.md) | antd | React | 68.1 | Both can appear only sometimes, have a button that can take focus, have text that can show content, and have room for content in text. | Only this one has a button that can show content. Only CopyBtn has a button that can carry a label and be pressed. Not found in this one: what it is for. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only BaseInput has a button that can carry a label and be pressed, and has a button in text. Not found in either: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in text and text. Only Combobox.ClearButton has a button that can be pressed, and has an icon in a button and text in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
