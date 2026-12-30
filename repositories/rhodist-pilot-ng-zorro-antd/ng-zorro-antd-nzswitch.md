---
name: NzSwitch
repository: rhodist-pilot/ng-zorro-antd
source: components/switch/switch.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 76.18
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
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
rhodist version: source-253f0ffe9790
---

# NzSwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSwitch"]{1.0000, 1.0000, 0.8286, 0.0000, 0.5692, 0.5952, 0.8542, 1.0000, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzLoading, nzDisabled, nzControl, nzCheckedChildren, nzUnCheckedChildren, nzSize, nzId. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 84.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 54.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzLoading, nzDisabled, nzControl. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 11 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzSwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    PaginationNextButton: [0.59, 0.35]
    PaginationPrevButton: [0.59, 0.35]
    Dropdown.Trigger: [0.53, 0.57]
    DialogClose: [0.51, 0.34]
    ToolbarButton: [0.51, 0.42]
    Button: [0.49, 0.89]
    ButtonView: [0.47, 0.33]
    ColorClear: [0.47, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PaginationNextButton](../rhodist-pilot-bits-ui/bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both can be pressed and appear only sometimes, and have a button that can respond to keys and be disabled. | Only this one has text that can show content, and has text in a button. Only PaginationNextButton has a button that can show content, and has room for content in a button. |
| [PaginationPrevButton](../rhodist-pilot-bits-ui/bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both can be pressed and appear only sometimes, and have a button that can respond to keys and be disabled. | Only this one has text that can show content, and has text in a button. Only PaginationPrevButton has a button that can show content, and has room for content in a button. |
| [Dropdown.Trigger](../rhodist-pilot-spark-web/spark-ui-components-dropdown-trigger.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both can be pressed and appear only sometimes, have a button that can be disabled, and have text that can show content. | Only this one has a button that can respond to keys. Only Dropdown.Trigger has an icon that can show content, and has an icon in a button and room for content in text. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can be pressed and appear only sometimes, and have a button that can respond to keys and be disabled. | Only this one has text that can show content, and has text in a button. Only DialogClose has a button that can take focus and show content, and has room for content in a button. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both can be pressed and appear only sometimes, and have a button that can respond to keys and be disabled. | Only this one has text that can show content, and has text in a button. Only ToolbarButton has a button that can take focus and show content, and has room for content in a button. |
| [Button](../rhodist-pilot-known-components/fixture-scoring-button-good-button.md) | @fixture/scoring-button-good | React | 99.4 | Both are buttons. Both can be pressed, have a button that can respond to keys and be disabled, and have text that can show content. | Only Button has a button that can stay pressed and show that it is busy, and has text that can be hidden. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both are buttons. Both can be pressed and appear only sometimes, and have a button that can be disabled. | Only this one has a button that can respond to keys, has text that can show content, and has text in a button. |
| [ColorClear](../rhodist-pilot-ant-design/antd-colorclear.md) | antd | React | 64.2 | Both are buttons. Both can be pressed, and have a button that can respond to keys and be disabled. | Only this one can appear only sometimes, has text that can show content, and has text in a button. Only ColorClear has a button that can take focus and carry a label. |
