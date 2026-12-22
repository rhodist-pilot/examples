---
name: Input.OTP
repository: rhodist-pilot/ant-design
source: components/input/OTP/index.tsx
framework: React
written or installed: written
owner: none
score: 66.3
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Input.OTP

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input.OTP
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Input.OTP"]{1.0000, 1.0000, 0.7214, 0.2143, 0.0000, 0.5000, 0.7439, 1.0000, 0.8000, 0.1087, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 18 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, length, variant, rootClassName, className, style, size, defaultValue, value, onChange, formatter, separator, disabled, status, mask, type, autoComplete, onInput, classNames, styles, autoFocus, onFocus, inputMode. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 126133 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 464.9 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 18808 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 30. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 322 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `index.tsx:230`: React Hook useEffect has a missing dependency: 'setValueCells'
  - `index.tsx:374`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormItemInputContext.Provider"] --> c["Input.OTP"]
  p1["OTPInput"] --> c
  p2["React.Fragment"] --> c
  p3["Separator"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Input.OTP
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input.OTP: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxItemIndicator: [0.56, 0.73]
    SegmentedControl.Indicator: [0.56, 0.72]
    SelectItemIndicator: [0.56, 0.73]
    ProgressTracker.StepIndicator: [0.53, 0.68]
    ComboboxIcon: [0.50, 0.81]
    ItemIndicator: [0.50, 0.76]
    MenuCheckboxItemIndicator: [0.50, 0.84]
    MenuRadioItemIndicator: [0.50, 0.84]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 79.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
| [SelectItemIndicator](../mui-base-ui/base-ui-react-selectitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in SelectItemIndicator: what it is for and what it is made of. |
| [ProgressTracker.StepIndicator](../rhodist-pilot-spark-web/spark-ui-components-progresstracker-stepindicator.md) | @spark-ui/components | React | 76.9 | Both can appear only sometimes, and have text that can be hidden and show content. | Only ProgressTracker.StepIndicator has an icon that can draw a picture. Not found in ProgressTracker.StepIndicator: what it is for and what it is made of. |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Only this one can appear only sometimes. Not found in ComboboxIcon: what it is for and what it is made of. |
| [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) | @base-ui/react | React | 82.1 | Both have text that can be hidden and show content. | Only this one can appear only sometimes. Not found in ItemIndicator: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](../mui-base-ui/base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Only this one can appear only sometimes. Not found in MenuCheckboxItemIndicator: what it is for and what it is made of. |
| [MenuRadioItemIndicator](../mui-base-ui/base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Only this one can appear only sometimes. Not found in MenuRadioItemIndicator: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
