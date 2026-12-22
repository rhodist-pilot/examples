---
name: NzInputNumber
repository: rhodist-pilot/ng-zorro-antd
source: components/input-number/input-number.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 72.33
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - locale aware formatting
  - null tolerance
  - semantic elements
  - small files
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzInputNumber

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzInputNumber
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzInputNumber"]{0.8461, 1.0000, 0.7721, 0.0000, 0.8000, 0.5952, 0.8475, 1.0000, 0.0000, 0.3125, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzSize, nzPlaceHolder, nzStatus, nzVariant, nzStep, nzMin, nzMax, nzPrecision, nzParser, nzFormatter, nzDisabled, nzReadOnly, nzAutoFocus, nzKeyboard, nzControls, nzChangeOnWheel, nzPrefix, nzSuffix, nzAddonBefore, nzAddonAfter, onNzBlur, onNzFocus, onNzOnStep. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 128802 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20195 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 24 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzMin, nzMax. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 10 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 549 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `input-number.component.ts:579`: Expected expression to be used
  - `input-number.component.ts:583`: Expected expression to be used

### Impact

```mermaid
flowchart LR
  p0["nz-form-item-feedback-icon"] --> c["NzInputNumber"]
  c --> u0["NzColorFormat"]
```

**Components built on NzInputNumber**

- [NzColorFormat](ng-zorro-antd-nzcolorformat.md)

## Similarity

```mermaid
quadrantChart
    title NzInputNumber
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzInputNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    InputNumber: [0.59, 0.54]
    WaNumberInput: [0.56, 0.57]
    NumberFieldRoot: [0.44, 0.79]
    NzColorFormat: [0.41, 0.47]
    StepperConfigurationItemView: [0.41, 0.57]
    NzColorPicker: [0.39, 0.40]
    Stepper: [0.37, 0.67]
    PopoverDemoTransition: [0.29, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both are number fields. Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one has a number field that can scroll and show a hint, and has text that can show content. Only InputNumber can react to focus, and has a button that can take focus and carry a label. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both are number fields. Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | Only this one can react to hover, and has a number field that can scroll. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. |
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 89.9 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can scroll, show a hint and suggest entries. Only NumberFieldRoot has a number field that can be hidden, react to focus and take focus. Not found in NumberFieldRoot: what it is made of. |
| [NzColorFormat](ng-zorro-antd-nzcolorformat.md) | ng-zorro-antd | Angular | 70.3 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | This one is a number field and NzColorFormat is a text field. Only NzColorFormat has a text field that can suggest entries, take focus when shown and be disabled. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can scroll, show a hint and suggest entries. |
| [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) | ng-zorro-antd | Angular | 66.5 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | Only NzColorPicker has a text field that can suggest entries and take focus when shown, and has a button that can open and close. Not found in NzColorPicker: what it is for. |
| [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can scroll, show a hint and suggest entries. Only Stepper has a number field that can be hidden, react to focus and take focus. |
| [PopoverDemoTransition](../rhodist-pilot-bits-ui/docs-popoverdemotransition.md) | docs | Svelte | 58.3 | Both are number fields. Both can appear only sometimes, and have a number field that can change a value and hold a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Only PopoverDemoTransition has text that can be hidden. |
