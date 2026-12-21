---
name: NzInputWrapper
repository: rhodist-pilot/ng-zorro-antd
source: components/input/input-wrapper.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 75.12
findings:
  - button name
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - semantic elements
  - small files
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzInputWrapper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzInputWrapper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzInputWrapper"]{0.6632, 1.0000, 0.8980, 0.0000, 0.8308, 0.5952, 0.9136, 1.0000, 1.0000, 0.1875, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAllowClear, nzPrefix, nzSuffix, nzAddonBefore, nzAddonAfter, nzShowCount, nzCount, onNzClear. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 97570 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15802 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._
- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 311 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-form-item-feedback-icon"] --> c["NzInputWrapper"]
  c --> u0["NzColorFormat"]
  c --> u1["NzTransferList"]
```

**Components built on NzInputWrapper**

- [NzColorFormat](ng-zorro-antd-nzcolorformat.md)
- [NzTransferList](ng-zorro-antd-nztransferlist.md)

## Similarity

```mermaid
quadrantChart
    title NzInputWrapper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzInputWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsTest: [0.59, 0.42]
    BaseInput: [0.53, 0.52]
    ComboboxClear: [0.50, 0.71]
    NzAlert: [0.50, 0.62]
    FilterDropdown: [0.49, 0.12]
    NzPageHeader: [0.47, 0.41]
    Combobox.ClearButton: [0.46, 0.60]
    InputGroup.ClearButton: [0.46, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both have a button that can take focus, show content and be pressed, and have text that can show content. | Only this one has a button in text and room for content in a button. Only TabsTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both have a button that can take focus, show content and be pressed, and have text that can show content. | Only BaseInput has a button that can carry a label. Not found in either: what it is for. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 87.9 | Both can appear only sometimes, and have a button that can take focus, show content and be pressed. | Only this one has text that can show content, and has a button in text and room for content in a button. Only ComboboxClear has a button. Not found in this one: what it is for. |
| [NzAlert](ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can show content, and has a button in text and room for content in a button. Only NzAlert has text in a button and a button. Not found in either: what it is for. |
| [FilterDropdown](../rhodist-pilot-ant-design/antd-filterdropdown.md) | antd | React | 52.5 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only this one has a button that can be pressed, and has a button in text and room for content in a button. Only FilterDropdown has a button. Not found in either: what it is for. |
| [NzPageHeader](ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in a button. Not found in either: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can show content, and has a button in text and room for content in a button. Only Combobox.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can show content, and has a button in text and room for content in a button. Only InputGroup.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
