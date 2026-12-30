---
name: NzColorFormat
repository: rhodist-pilot/ng-zorro-antd
source: components/color-picker/color-format.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 70.26
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - input documentation
  - labels from page
  - loading state handling
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzColorFormat

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzColorFormat
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzColorFormat"]{0.5625, 1.0000, 1.0000, 0.0000, 0.6000, 0.5952, 0.9167, 1.0000, 0.5000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: format, colorValue, clearColor, nzDisabledAlpha, onFormatChange, onNzOnFormatChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 325.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 48.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 37.7 KB of code from outside its repository, mostly from @ctrl/tinycolor. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-input-number"] --> c["NzColorFormat"]
  p1["nz-input-wrapper"] --> c
  p2["nz-option"] --> c
  p3["nz-select"] --> c
  c --> u0["NzColorPicker"]
```

**Components built on NzColorFormat**

- [NzColorPicker](ng-zorro-antd-nzcolorpicker.md)

## Similarity

```mermaid
quadrantChart
    title NzColorFormat
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzColorFormat: [0.93, 0.50] radius: 8, color: #1a7f37
    NzColorPicker: [0.55, 0.44]
    NzInputNumber: [0.41, 0.53]
    NzDatePicker: [0.40, 0.55]
    NzTransferList: [0.39, 0.53]
    NzTimePicker: [0.37, 0.51]
    WaInput: [0.37, 0.60]
    Selection: [0.36, 0.41]
    ColorInputUnit: [0.35, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) | ng-zorro-antd | Angular | 66.5 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | Only NzColorPicker has a button that can open and close. Not found in NzColorPicker: what it is for. |
| [NzInputNumber](ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | This one is a text field and NzInputNumber is a number field. Only this one has a text field that can suggest entries, take focus when shown and be disabled. |
| [NzDatePicker](ng-zorro-antd-nzdatepicker.md) | ng-zorro-antd | Angular | 73.5 | Both are text fields. Both can show a hint and be read-only, and have a text field that can suggest entries and be disabled. | Only this one has a number field that can scroll, show a hint and suggest entries. Only NzDatePicker has a text field that can react to focus, be read-only and show a hint. |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 72.2 | Both are text fields. Both can show a hint, have a text field that can be disabled and change a value, and have a button that can take focus. | Only this one has a number field that can scroll, show a hint and suggest entries. Only NzTransferList has a text field that can show a hint. |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both can show a hint and be read-only, and have a text field that can suggest entries and be disabled. | Only this one has a number field that can scroll, show a hint and suggest entries. Only NzTimePicker has a text field that can react to focus, be read-only and show a hint. |
| [WaInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both are text fields. Both can move in steps and keep a value within limits, and have a text field that can suggest entries and take focus when shown. | Only this one has a number field that can scroll, show a hint and suggest entries. Only WaInput has a text field that can keep a value within limits, move in steps and check a pattern. |
| [Selection](../rhodist-pilot-naive-ui/naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both are text fields. Both can show a hint and be read-only, and have a text field that can take focus when shown and be disabled. | Only this one has a number field that can scroll, show a hint and suggest entries. Only Selection has a text field that can take focus, react to focus and be read-only. |
| [ColorInputUnit](../rhodist-pilot-naive-ui/naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both are text fields. Both can show a hint and scroll, and have a text field that can take focus when shown and be disabled. | Only this one has a number field that can show a hint, suggest entries and be disabled. Only ColorInputUnit has a text field that can scroll, set how many lines it shows and limit its length. |
