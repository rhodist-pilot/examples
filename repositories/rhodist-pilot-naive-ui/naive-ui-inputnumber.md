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
rhodist version: source-42e1f44fabbe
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

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: autofocus, loading, placeholder, defaultValue, value, step, min, max, size, disabled, validator, bordered, showButton, buttonPlacement, inputProps, readonly, clearable, keyboard, updateValueOnInput, round, parse, format, precision, status, onUpdate:value, onUpdateValue, onFocus, onBlur, onClear, onChange. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 192056 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 27589 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 164.8 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 30 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: defaultValue, value, size, disabled, validator, bordered, buttonPlacement, inputProps, keyboard, round, parse, format, status, onUpdate:value, onUpdateValue, onFocus, onBlur, onClear, onChange. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 89. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 775 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
