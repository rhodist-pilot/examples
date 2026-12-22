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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzLoading, nzDisabled, nzControl, nzCheckedChildren, nzUnCheckedChildren, nzSize, nzId. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 53994 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzLoading, nzDisabled, nzControl. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 11 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
