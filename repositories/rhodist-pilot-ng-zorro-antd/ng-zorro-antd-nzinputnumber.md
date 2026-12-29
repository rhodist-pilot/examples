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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzId, nzSize, nzPlaceHolder, nzStatus, nzVariant, nzStep, nzMin, nzMax, nzPrecision, nzParser, nzFormatter, nzDisabled, nzReadOnly, nzAutoFocus, nzKeyboard, nzControls, nzChangeOnWheel, nzPrefix, nzSuffix, nzAddonBefore, nzAddonAfter, onNzBlur, onNzFocus, onNzOnStep. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 128.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 84.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 24 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzMin, nzMax. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 549 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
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
