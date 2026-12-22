---
name: NzColorPicker
repository: rhodist-pilot/ng-zorro-antd
source: components/color-picker/color-picker.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 66.46
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - keyboard operability
  - loading state handling
  - pluralization
  - semantic elements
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

# NzColorPicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzColorPicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzColorPicker"]{0.3333, 1.0000, 0.9000, 0.0000, 0.6000, 0.5952, 0.9167, 1.0000, 0.8000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzFormat, nzValue, nzSize, nzDefaultValue, nzTrigger, nzTitle, nzFlipFlop, nzShowText, nzOpen, nzAllowClear, nzDisabled, nzDisabledAlpha, nzPresets, onNzOnChange, onNzOnFormatChange, onNzOnClear, onNzOnOpenChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 419341 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 60495 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 37.7 KB of code from outside its repository, most of it from @ctrl/tinycolor. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ng-antd-color-picker"] --> c["NzColorPicker"]
  p1["nz-color-block"] --> c
  p2["nz-color-format"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzColorPicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzColorFormat: [0.55, 0.56]
    NzInputNumber: [0.39, 0.60]
    InputNumber: [0.32, 0.64]
    WaNumberInput: [0.31, 0.67]
    NzCascader: [0.25, 0.53]
    NzCalendar: [0.25, 0.48]
    NzCalendarHeader: [0.25, 0.45]
    NzSelect: [0.25, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzColorFormat](ng-zorro-antd-nzcolorformat.md) | ng-zorro-antd | Angular | 70.3 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | Only this one has a button that can open and close. Not found in this one: what it is for. |
| [NzInputNumber](ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both have a number field that can scroll, show a hint, suggest entries and be disabled. | Only this one has a text field that can suggest entries and take focus when shown, and has a button that can open and close. Not found in this one: what it is for. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one has a number field that can scroll and show a hint, and has a text field that can suggest entries. Only InputNumber can react to focus. Not found in this one: what it is for. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | Only this one has a number field that can scroll, has a text field that can suggest entries, and has a button that can open and close. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Not found in this one: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in this one: what it is for. |
| [NzCalendar](ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in either: what it is for. |
| [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in either: what it is for. |
| [NzSelect](ng-zorro-antd-nzselect.md) | ng-zorro-antd | Angular | 56.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has a number field that can scroll, show a hint and suggest entries. Not found in either: what it is for. |
