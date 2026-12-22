---
name: CopyCodeButton
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/copy-code-button.svelte
framework: Svelte
written or installed: written
owner: none
score: 67.11
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CopyCodeButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CopyCodeButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CopyCodeButton"]{1.0000, 1.0000, 0.5833, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, copyCode, copied. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: copyCode (event). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 111.6 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Check"] --> c["CopyCodeButton"]
  p1["CopySimple"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CopyCodeButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CopyCodeButton: [0.93, 0.50] radius: 8, color: #1a7f37
    NzModalClose: [0.72, 0.74]
    AddButton: [0.71, 0.59]
    SparkTextLink: [0.69, 0.77]
    Carousel.PageIndicator: [0.63, 0.77]
    RepeatableIconButton: [0.62, 0.64]
    TabItemViewDeprecated: [0.58, 0.73]
    TabSingleItemDeprecated: [0.58, 0.82]
    IconButton: [0.57, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one can appear only sometimes. Only NzModalClose has text in a button. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only AddButton has a button that can show content. |
| [SparkTextLink](../rhodist-pilot-spark-ios/sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only SparkTextLink can be hidden, and has text in a button. |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one can appear only sometimes. Only Carousel.PageIndicator has a button that can show content, and has room for content in a button. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one can appear only sometimes. Only RepeatableIconButton has a button that can be disabled. |
| [TabItemViewDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only TabItemViewDeprecated can appear elsewhere on the page, and has text. |
| [TabSingleItemDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both are buttons. Both can carry a label and appear only sometimes, and have a button that can be pressed. | Only TabSingleItemDeprecated can appear elsewhere on the page, and has text. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one can appear only sometimes. Only IconButton has a button that can be disabled and show content. |
