---
name: NzPopconfirm
repository: rhodist-pilot/ng-zorro-antd
source: components/popconfirm/popconfirm.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 71.61
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - interaction tests
  - loading state handling
  - ssr compatibility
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

# NzPopconfirm

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPopconfirm
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzPopconfirm"]{1.0000, 1.0000, 1.0000, 0.0000, 0.3692, 0.5952, 0.9167, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 185.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 253.2 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 14 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzPopconfirm
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPopconfirm: [0.93, 0.50] radius: 8, color: #1a7f37
    AppButton: [0.54, 0.40]
    ChipDashed: [0.50, 0.80]
    FilledIconButton: [0.50, 0.76]
    IconButton: [0.50, 0.76]
    ButtonView: [0.48, 0.40]
    ToastAction: [0.46, 0.36]
    TextFieldSideView: [0.44, 0.55]
    IconButtonView: [0.43, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both can appear only sometimes, and have a button that can be disabled, show content and be pressed. | Only this one can appear elsewhere on the page, and has text. Only AppButton has text in a button and room for content in a button. Not found in this one: what it is for. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both have a button that can be disabled, show content and be pressed. | Only this one can appear elsewhere on the page and appear only sometimes, and has text. Only ChipDashed has room for content in a button. Not found in this one: what it is for. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both have a button that can be disabled, show content and be pressed. | Only this one can appear elsewhere on the page and appear only sometimes, and has text. Only FilledIconButton has room for content in a button. Not found in this one: what it is for. |
| [IconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both have a button that can be disabled, show content and be pressed. | Only this one can appear elsewhere on the page and appear only sometimes, and has text. Only IconButton has room for content in a button. Not found in this one: what it is for. |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has a button that can show content. Only ButtonView has room for content. Not found in this one: what it is for. |
| [ToastAction](../rhodist-pilot-primitives/radix-ui-react-toast-toastaction.md) | @radix-ui/react-toast | React | 63.2 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can be disabled, and has text. Not found in either: what it is for. |
| [TextFieldSideView](../rhodist-pilot-spark-ios/sparkdemo-textfieldsideview.md) | SparkDemo | SwiftUI | 74.5 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has a button that can show content. Only TextFieldSideView has an image that can show an image or media, and has room for content. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, has a button that can show content, and has text. Only IconButtonView has room for content. Not found in this one: what it is for. |
