---
name: InputNumber
repository: rhodist-pilot/naive-ui
source: src/input-number/src/InputNumber.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 55.34
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - locale aware formatting
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# InputNumber

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputNumber
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["InputNumber"]{1.0000, 0.6073, 0.2143, 0.0000, 0.5000, 0.6181, 1.0000, 0.0000, 0.7000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: autofocus, loading, placeholder, defaultValue, value, step, min, max, size, disabled, validator, bordered, showButton, buttonPlacement, inputProps, readonly, clearable, keyboard, updateValueOnInput, round, parse, format, precision, status, onUpdate:value, onUpdateValue, onFocus, onBlur, onClear, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 192.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 27.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 164.8 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 30 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: defaultValue, value, size, disabled, validator, bordered, buttonPlacement, inputProps, keyboard, round, parse, format, status, onUpdate:value, onUpdateValue, onFocus, onBlur, onClear, onChange. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 89 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 775 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AddIcon"] --> c["InputNumber"]
  p1["NBaseIcon"] --> c
  p2["NInput"] --> c
  p3["NxButton"] --> c
  p4["RemoveIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title InputNumber
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorInputUnit: [0.71, 0.65]
    Input: [0.71, 0.66]
    InputPreset: [0.71, 0.69]
    TransferFilter · naive-ui: [0.71, 0.67]
    TransferFilter · naive-ui: [0.71, 0.68]
    Selection: [0.58, 0.66]
    InputOtp: [0.55, 0.61]
    PairPreset: [0.54, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorInputUnit](naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [Input](naive-ui-input.md) | naive-ui | Vue | 64.7 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [InputPreset](naive-ui-inputpreset.md) | naive-ui | Vue | 66.5 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 65.3 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 66.2 | Both are text fields. Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | — |
| [Selection](naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both are text fields. Both have a text field that can take focus when shown, take focus, react to focus and be read-only. | Only this one has a text field that can scroll, set how many lines it shows and limit its length. Only Selection can appear elsewhere on the page. |
| [InputOtp](naive-ui-inputotp.md) | naive-ui | Vue | 61.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in InputOtp: what it is for. |
| [PairPreset](naive-ui-pairpreset.md) | naive-ui | Vue | 65.9 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in PairPreset: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
