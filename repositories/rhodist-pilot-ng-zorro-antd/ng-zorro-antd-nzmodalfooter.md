---
name: NzModalFooter
repository: rhodist-pilot/ng-zorro-antd
source: components/modal/modal-footer.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 79.49
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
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

# NzModalFooter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzModalFooter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzModalFooter"]{1.0000, 1.0000, 1.0000, 0.0000, 0.7692, 0.5952, 0.9167, 1.0000, 0.8000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modalRef, onCancelTriggered, onOkTriggered. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 133.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzModalFooter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzModalFooter: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCopyButton: [0.45, 0.35]
    SparkStepper: [0.45, 0.33]
    ChipDashed: [0.44, 0.67]
    FilledIconButton: [0.44, 0.62]
    IconButton: [0.44, 0.62]
    AppButton: [0.44, 0.26]
    ToastClose: [0.43, 0.60]
    NzPopconfirm: [0.41, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaCopyButton](../rhodist-pilot-webawesome/awesome-me-webawesome-wacopybutton.md) | @awesome.me/webawesome | Lit | 70.5 | Both can be pressed, and have a button that can be hidden, be disabled and show content. | Only WaCopyButton has a button that can carry a label, and has room for content in a button. Not found in this one: what it is for. |
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 69.5 | Both can be hidden and appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has a button that can be hidden and show content. Only SparkStepper has room for content. Not found in this one: what it is for. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both have a button that can be disabled, show content and be pressed. | Only this one can appear only sometimes, and has a button that can be hidden. Only ChipDashed has room for content in a button. Not found in this one: what it is for. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both have a button that can be disabled, show content and be pressed. | Only this one can appear only sometimes, and has a button that can be hidden. Only FilledIconButton has room for content in a button. Not found in this one: what it is for. |
| [IconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both have a button that can be disabled, show content and be pressed. | Only this one can appear only sometimes, and has a button that can be hidden. Only IconButton has room for content in a button. Not found in this one: what it is for. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both can appear only sometimes, and have a button that can be disabled, show content and be pressed. | Only this one has a button that can be hidden. Only AppButton has text in a button and room for content in a button. Not found in this one: what it is for. |
| [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) | @base-ui/react | React | 85.5 | Both have a button that can be hidden, show content and be pressed. | Only this one can appear only sometimes, and has a button that can be disabled. Only ToastClose has a button that can react to focus. Not found in this one: what it is for. |
| [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) | ng-zorro-antd | Angular | 71.6 | Both can appear only sometimes, and have a button that can be disabled, show content and be pressed. | Only this one has a button that can be hidden. Only NzPopconfirm can appear elsewhere on the page, and has text. Not found in either: what it is for. |
