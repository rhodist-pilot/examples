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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: format, colorValue, clearColor, nzDisabledAlpha, onFormatChange, onNzOnFormatChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 325199 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 48478 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 37.7 KB of code from outside its repository, most of it from @ctrl/tinycolor. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    NzTransferList: [0.39, 0.52]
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
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both are text fields. Both can show a hint, have a text field that can be disabled and change a value, and have a button that can take focus. | Only this one has a number field that can scroll, show a hint and suggest entries. Only NzTransferList has a text field that can show a hint. |
| [NzTimePicker](ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both can show a hint and be read-only, and have a text field that can suggest entries and be disabled. | Only this one has a number field that can scroll, show a hint and suggest entries. Only NzTimePicker has a text field that can react to focus, be read-only and show a hint. |
| [WaInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both are text fields. Both can move in steps and keep a value within limits, and have a text field that can suggest entries and take focus when shown. | Only this one has a number field that can scroll, show a hint and suggest entries. Only WaInput has a text field that can keep a value within limits, move in steps and check a pattern. |
| [Selection](../rhodist-pilot-naive-ui/naive-ui-selection.md) | naive-ui | Vue | 64.8 | Both are text fields. Both can show a hint and be read-only, and have a text field that can take focus when shown and be disabled. | Only this one has a number field that can scroll, show a hint and suggest entries. Only Selection has a text field that can take focus, react to focus and be read-only. |
| [ColorInputUnit](../rhodist-pilot-naive-ui/naive-ui-colorinputunit.md) | naive-ui | Vue | 64.3 | Both are text fields. Both can show a hint and scroll, and have a text field that can take focus when shown and be disabled. | Only this one has a number field that can show a hint, suggest entries and be disabled. Only ColorInputUnit has a text field that can scroll, set how many lines it shows and limit its length. |
