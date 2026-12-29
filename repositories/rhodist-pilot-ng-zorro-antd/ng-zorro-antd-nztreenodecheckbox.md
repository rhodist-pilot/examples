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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzChecked, nzIndeterminate, nzDisabled, onNzClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
