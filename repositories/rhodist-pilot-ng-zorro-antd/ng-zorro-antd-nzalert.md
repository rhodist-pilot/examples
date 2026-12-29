---
name: NzAlert
repository: rhodist-pilot/ng-zorro-antd
source: components/alert/alert.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 82.33
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - simple functions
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

# NzAlert

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzAlert
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzAlert"]{1.0000, 1.0000, 0.9238, 0.0000, 0.7692, 0.5952, 0.8917, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzAction, nzCloseText, nzIconType, nzMessage, nzDescription, nzType, nzCloseable, nzShowIcon, nzBanner, nzNoAnimation, nzIcon, onNzOnClose. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 53.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzBanner, nzNoAnimation. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzAlert
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzAlert: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.ClearButton: [0.61, 0.48]
    InputGroup.ClearButton: [0.61, 0.50]
    TextareaGroup.ClearButton: [0.61, 0.37]
    NzPageHeader: [0.56, 0.29]
    NzInputWrapper: [0.50, 0.38]
    TabsTest: [0.49, 0.30]
    CopyBtn: [0.48, 0.26]
    ComboboxClear: [0.44, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has text. Only Combobox.ClearButton has an icon that can show content and draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has text. Only InputGroup.ClearButton has an icon that can show content and draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has text. Only TextareaGroup.ClearButton has an icon that can show content and draw a picture, and has an icon in a button. Not found in this one: what it is for. |
| [NzPageHeader](ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has text in a button. Only NzPageHeader has room for content. Not found in either: what it is for. |
| [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has text in a button and a button. Only NzInputWrapper has a button that can show content, and has a button in text and room for content in a button. Not found in either: what it is for. |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has text in a button, a button and text. Only TabsTest has a button that can show content, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has text in a button. Only CopyBtn has a button that can carry a label, and has room for content in text and room for content. Not found in this one: what it is for. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both can appear only sometimes, and have a button that can take focus and be pressed. | Only this one has text that can show content, and has text in a button. Only ComboboxClear has a button that can show content. Not found in this one: what it is for. |
