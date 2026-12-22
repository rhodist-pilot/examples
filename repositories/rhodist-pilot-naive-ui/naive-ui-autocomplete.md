---
name: AutoComplete
repository: rhodist-pilot/naive-ui
source: src/auto-complete/src/AutoComplete.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.09
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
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
rhodist version: source-28849daf2d67
---

# AutoComplete

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AutoComplete
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["AutoComplete"]{1.0000, 0.5912, 0.2143, 0.0000, 0.5000, 0.6931, 1.0000, 0.6897, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: to, menuProps, append, bordered, clearable, defaultValue, loading, disabled, placeholder, placement, value, blurAfterSelect, clearAfterSelect, getShow, showEmpty, inputProps, renderOption, renderLabel, size, options, zIndex, status, onUpdate:value, onUpdateValue, onSelect, onBlur, onFocus, scrollbarProps, onInput. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 185576 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 27886 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 260.5 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 29 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: to, menuProps, bordered, defaultValue, disabled, placement, getShow, inputProps, renderOption, renderLabel, size, options, status, onUpdate:value, onUpdateValue, onSelect, onBlur, onFocus, scrollbarProps, onInput. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 505 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NInput"] --> c["AutoComplete"]
  p1["NInternalSelectMenu"] --> c
  p2["VBinder"] --> c
  p3["VFollower"] --> c
  p4["VTarget"] --> c
```

## Similarity

```mermaid
quadrantChart
    title AutoComplete
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AutoComplete: [0.93, 0.50] radius: 8, color: #1a7f37
    Mention: [0.53, 0.46]
    ColorInputUnit: [0.53, 0.57]
    Input: [0.53, 0.58]
    InputOtp: [0.53, 0.53]
    InputPreset: [0.53, 0.61]
    InputNumber: [0.53, 0.42]
    TransferFilter · naive-ui: [0.53, 0.59]
    TransferFilter · naive-ui: [0.53, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Mention](naive-ui-mention.md) | naive-ui | Vue | 57.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Not found in either: what it is for. |
| [ColorInputUnit](naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [Input](naive-ui-input.md) | naive-ui | Vue | 64.7 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [InputOtp](naive-ui-inputotp.md) | naive-ui | Vue | 61.8 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [InputPreset](naive-ui-inputpreset.md) | naive-ui | Vue | 66.5 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [InputNumber](naive-ui-inputnumber.md) | naive-ui | Vue | 55.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 65.3 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) | naive-ui | Vue | 66.2 | Both have a text field that can scroll, set how many lines it shows, limit its length and take focus when shown. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
