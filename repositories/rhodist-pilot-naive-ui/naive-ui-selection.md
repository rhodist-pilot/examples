---
name: Selection
repository: rhodist-pilot/naive-ui
source: src/_internal/selection/src/Selection.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.75
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Selection

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Selection
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Selection"]{1.0000, 1.0000, 0.6641, 0.0714, 0.0000, 0.5000, 0.5833, 1.0000, 0.8286, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, bordered, active, pattern, placeholder, selectedOption, selectedOptions, labelField, valueField, multiple, filterable, clearable, disabled, size, loading, autofocus, showArrow, inputProps, focused, renderTag, onKeydown, onClick, onBlur, onFocus, onDeleteOption, maxTagCount, ellipsisTagPopoverProps, onClear, onPatternInput, onPatternFocus, onPatternBlur, renderLabel, status, inlineThemeDisabled, ignoreComposition, onResize. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 166.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 258.9 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 23.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 53 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 998 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Selection.tsx:27`: Identifier 'Fragment' is imported but never used.
  - `Selection.tsx:609`: Duplicate key 'renderLabel'. May cause name collision in script or template tag.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 36 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: bordered, selectedOption, selectedOptions, size, inputProps, renderTag, onKeydown, onClick, onBlur, onFocus, onDeleteOption, maxTagCount, ellipsisTagPopoverProps, onClear, onPatternInput, onPatternFocus, onPatternBlur, renderLabel, status, onResize. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NPopover"] --> c["Selection"]
  p1["NTag"] --> c
  p2["Suffix"] --> c
  p3["VOverflow"] --> c
  p4["Wrapper"] --> c
  c --> u0["Cascader"]
  c --> u1["Select"]
  c --> u2["TreeSelect"]
```

**Components built on Selection**

- [Cascader](naive-ui-cascader.md)
- [Select](naive-ui-select.md)
- [TreeSelect](naive-ui-treeselect.md)

## Similarity

```mermaid
quadrantChart
    title Selection
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Selection: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorInputUnit: [0.58, 0.49]
    Input: [0.58, 0.50]
    InputPreset: [0.58, 0.53]
    InputNumber: [0.58, 0.34]
    TransferFilter · naive-ui: [0.58, 0.51]
    TransferFilter · naive-ui: [0.58, 0.52]
    NzDatePicker: [0.52, 0.65]
    NzTimePicker: [0.51, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorInputUnit](naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only ColorInputUnit has a text field that can scroll, set how many lines it shows and limit its length. |
| [Input](naive-ui-input.md) | naive-ui | Vue | 64.7 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only Input has a text field that can scroll, set how many lines it shows and limit its length. |
| [InputPreset](naive-ui-inputpreset.md) | naive-ui | Vue | 66.5 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only InputPreset has a text field that can scroll, set how many lines it shows and limit its length. |
| [InputNumber](naive-ui-inputnumber.md) | naive-ui | Vue | 55.3 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only InputNumber has a text field that can scroll, set how many lines it shows and limit its length. |
| [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 65.3 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only TransferFilter · naive-ui has a text field that can scroll, set how many lines it shows and limit its length. |
| [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 66.2 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one can appear elsewhere on the page. Only TransferFilter · naive-ui has a text field that can scroll, set how many lines it shows and limit its length. |
| [NzDatePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdatepicker.md) | ng-zorro-antd | Angular | 73.5 | Both are text fields. Both have a text field that can respond to keys, react to focus, be read-only and show a hint. | Only this one has a text field that can take focus when shown, and has text that can be disabled and carry a label. Only NzDatePicker has a text field that can suggest entries, and has a button that can be disabled. |
| [NzTimePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both have a text field that can respond to keys, react to focus, be read-only and show a hint. | Only this one has a text field that can take focus when shown, and has text that can be disabled and carry a label. Only NzTimePicker has a text field that can suggest entries. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
