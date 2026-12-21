---
name: SlideOver
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/dialog/slide-over.vue
framework: Vue
written or installed: written
owner: none
score: 59.9
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SlideOver

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SlideOver
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["SlideOver"]{1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 0.9167, 0.4320, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `slide-over.vue:88`: Name "Dialog" is reserved in HTML.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dialog"] --> c["SlideOver"]
  p1["DialogPanel"] --> c
  p2["DialogTitle"] --> c
  p3["TransitionChild"] --> c
  p4["TransitionRoot"] --> c
  p5["XIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SlideOver
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SlideOver: [0.93, 0.50] radius: 8, color: #1a7f37
    TabItemViewDeprecated: [0.28, 0.85]
    TabSingleItemDeprecated: [0.28, 0.94]
    ChipView: [0.27, 0.71]
    Dialog: [0.27, 0.72]
    NzDrawer: [0.25, 0.68]
    NzModalClose: [0.25, 0.86]
    CdkDialogContainer: [0.24, 0.68]
    SparkTextLink: [0.24, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabItemViewDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Only this one can hold focus until dismissed, carry a description and show content. Only TabItemViewDeprecated can appear only sometimes. Not found in this one: what it is for. |
| [TabSingleItemDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Only this one can hold focus until dismissed, carry a description and show content. Only TabSingleItemDeprecated can appear only sometimes. Not found in this one: what it is for. |
| [ChipView](../rhodist-pilot-spark-ios/sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both can appear elsewhere on the page, have a button that can be pressed, and have text in a button. | Only this one can hold focus until dismissed, carry a description and carry a label. Only ChipView can appear only sometimes. Not found in this one: what it is for. |
| [Dialog](headlessui-vue-dialog.md) | @headlessui/vue | Vue | 72.9 | Both can hold focus until dismissed, carry a description, appear elsewhere on the page and carry a label. | Only this one has a button that can be pressed, and has text in a button. Not found in either: what it is for. |
| [NzDrawer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdrawer.md) | ng-zorro-antd | Angular | 70.5 | Both can appear elsewhere on the page and carry a label, and have a button that can be pressed. | Only this one can hold focus until dismissed and carry a description, and has text in a button. Only NzDrawer can appear only sometimes. Not found in either: what it is for. |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both can carry a label, have a button that can be pressed, and have text in a button. | Only this one can hold focus until dismissed, carry a description and appear elsewhere on the page. Not found in this one: what it is for. |
| [CdkDialogContainer](../angular-components/angular-cdk-cdkdialogcontainer.md) | @angular/cdk | Angular | 70.8 | Both can hold focus until dismissed, carry a description, appear elsewhere on the page and carry a label. | Only this one has a button that can be pressed, and has text in a button. Only CdkDialogContainer can take focus. Not found in either: what it is for. |
| [SparkTextLink](../rhodist-pilot-spark-ios/sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both can carry a label, have a button that can be pressed, and have text in a button. | Only this one can hold focus until dismissed, carry a description and appear elsewhere on the page. Only SparkTextLink can be hidden and appear only sometimes. Not found in this one: what it is for. |
