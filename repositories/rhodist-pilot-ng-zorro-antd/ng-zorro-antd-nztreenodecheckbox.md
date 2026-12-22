---
name: NzTreeNodeCheckbox
repository: rhodist-pilot/ng-zorro-antd
source: components/tree-view/checkbox.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 67.84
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
  - keyboard operability
  - loading state handling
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

# NzTreeNodeCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTreeNodeCheckbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTreeNodeCheckbox"]{0.3333, 1.0000, 1.0000, 0.0000, 0.6308, 0.5952, 0.9167, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzChecked, nzIndeterminate, nzDisabled, onNzClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTreeNodeCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTreeNodeCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxUIView: [0.30, 0.65]
    ClearButton: [0.30, 0.66]
    ResizeButton: [0.30, 0.48]
    ButtonSlottable · repo/ssr-testing: [0.27, 0.35]
    ButtonSlottable · repo/ssr-testing: [0.27, 0.35]
    ConditionalPortal: [0.26, 0.34]
    Page: [0.26, 0.03]
    AvatarTest: [0.24, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxUIView](../rhodist-pilot-spark-ios/spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both can be pressed, and have text. | Not found in this one: what it is for. |
| [ClearButton](../rhodist-pilot-spark-ios/sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both can be pressed, and have text. | Not found in this one: what it is for. |
| [ResizeButton](../rhodist-pilot-naive-ui/naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both can be pressed, and have text. | Not found in this one: what it is for. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both can be pressed, and have text. | Only ButtonSlottable · @repo/ssr-testing can show content, and has room for content in a button. Not found in this one: what it is for. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both can be pressed, and have text. | Only ButtonSlottable · @repo/ssr-testing can show content, and has room for content in a button. Not found in this one: what it is for. |
| [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) | @repo/ssr-testing | React | 58.3 | Both can be pressed, and have text. | Only ConditionalPortal can appear only sometimes. Not found in either: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) | @repo/ssr-testing | React | 39.3 | Both can be pressed, and have text. | Only Page can appear only sometimes. Not found in either: what it is for. |
| [AvatarTest](../rhodist-pilot-bits-ui/tests-avatartest.md) | tests | Svelte | 77.1 | Both can be pressed. | Only this one has text. Only AvatarTest has a button in a main. Not found in this one: what it is for. |
