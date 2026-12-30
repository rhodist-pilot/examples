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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzBackIcon, nzTitle, nzSubtitle, nzGhost, onNzBack. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 52.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
