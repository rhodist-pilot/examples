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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, bordered, active, pattern, placeholder, selectedOption, selectedOptions, labelField, valueField, multiple, filterable, clearable, disabled, size, loading, autofocus, showArrow, inputProps, focused, renderTag, onKeydown, onClick, onBlur, onFocus, onDeleteOption, maxTagCount, ellipsisTagPopoverProps, onClear, onPatternInput, onPatternFocus, onPatternBlur, renderLabel, status, inlineThemeDisabled, ignoreComposition, onResize. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 166582 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 258.9 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23907 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 53. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 998 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `Selection.tsx:27`: Identifier 'Fragment' is imported but never used.
  - `Selection.tsx:609`: Duplicate key 'renderLabel'. May cause name collision in script or template tag.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 36 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: bordered, selectedOption, selectedOptions, size, inputProps, renderTag, onKeydown, onClick, onBlur, onFocus, onDeleteOption, maxTagCount, ellipsisTagPopoverProps, onClear, onPatternInput, onPatternFocus, onPatternBlur, renderLabel, status, onResize. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
