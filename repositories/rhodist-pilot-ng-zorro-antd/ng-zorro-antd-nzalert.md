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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAction, nzCloseText, nzIconType, nzMessage, nzDescription, nzType, nzCloseable, nzShowIcon, nzBanner, nzNoAnimation, nzIcon, onNzOnClose. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 53065 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzBanner, nzNoAnimation. _Effort: medium._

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
    ComboboxClear: [0.44, 0.59]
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
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 87.9 | Both can appear only sometimes, and have a button that can take focus and be pressed. | Only this one has text that can show content, and has text in a button. Only ComboboxClear has a button that can show content. Not found in this one: what it is for. |
