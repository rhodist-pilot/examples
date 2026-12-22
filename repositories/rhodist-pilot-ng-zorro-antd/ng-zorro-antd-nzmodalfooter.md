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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modalRef, onCancelTriggered, onOkTriggered. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 133107 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21587 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
