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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 185718 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 28541 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 253.2 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 14 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
