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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzAllowClear, nzPrefix, nzSuffix, nzAddonBefore, nzAddonAfter, nzShowCount, nzCount, onNzClear. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 97.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 84.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 311 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
    ComboboxClear: [0.50, 0.74]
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
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both can appear only sometimes, and have a button that can take focus, show content and be pressed. | Only this one has text that can show content, and has a button in text and room for content in a button. Only ComboboxClear has a button. Not found in this one: what it is for. |
| [NzAlert](ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can show content, and has a button in text and room for content in a button. Only NzAlert has text in a button and a button. Not found in either: what it is for. |
| [FilterDropdown](../rhodist-pilot-ant-design/antd-filterdropdown.md) | antd | React | 52.5 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only this one has a button that can be pressed, and has a button in text and room for content in a button. Only FilterDropdown has a button. Not found in either: what it is for. |
| [NzPageHeader](ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in a button. Not found in either: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can show content, and has a button in text and room for content in a button. Only Combobox.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can show content, and has a button in text and room for content in a button. Only InputGroup.ClearButton has an icon in a button, text in a button and a button. Not found in this one: what it is for. |
