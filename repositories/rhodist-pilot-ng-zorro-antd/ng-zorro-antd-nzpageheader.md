---
name: NzPageHeader
repository: rhodist-pilot/ng-zorro-antd
source: components/page-header/page-header.component.ts
framework: Angular
written or installed: written
owner: "@CK110"
score: 69.54
findings:
  - accessibility tests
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

# NzPageHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPageHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzPageHeader"]{0.4737, 1.0000, 0.9167, 0.0000, 0.5385, 0.5952, 0.9167, 1.0000, 1.0000, 0.3000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBackIcon, nzTitle, nzSubtitle, nzGhost, onNzBack. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 52526 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzPageHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPageHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAlert: [0.56, 0.71]
    Combobox.ClearButton: [0.49, 0.70]
    InputGroup.ClearButton: [0.49, 0.71]
    TextareaGroup.ClearButton: [0.49, 0.59]
    NzInputWrapper: [0.47, 0.59]
    TabsTest: [0.45, 0.51]
    CopyBtn: [0.44, 0.48]
    FilterDropdown: [0.43, 0.22]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAlert](ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has room for content. Only NzAlert has text in a button. Not found in either: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has text and room for content. Only Combobox.ClearButton has an icon that can show content, and has an icon in a button and text in a button. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has text and room for content. Only InputGroup.ClearButton has an icon that can show content, and has an icon in a button and text in a button. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has text and room for content. Only TextareaGroup.ClearButton has an icon that can show content, and has an icon in a button and text in a button. Not found in this one: what it is for. |
| [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only NzInputWrapper has a button that can show content, and has room for content in a button. Not found in either: what it is for. |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has text and room for content. Only TabsTest has a button that can show content, and has text in a main. Not found in this one: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both can be pressed and appear only sometimes, have a button that can take focus, and have text that can show content. | Only CopyBtn has a button that can carry a label, and has room for content in text. Not found in this one: what it is for. |
| [FilterDropdown](../rhodist-pilot-ant-design/antd-filterdropdown.md) | antd | React | 52.5 | Both can appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one can be pressed. Only FilterDropdown has a button that can show content, and has room for content in text. Not found in either: what it is for. |
