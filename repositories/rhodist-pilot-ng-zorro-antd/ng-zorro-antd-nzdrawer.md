---
name: NzDrawer
repository: rhodist-pilot/ng-zorro-antd
source: components/drawer/drawer.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 70.51
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - semantic elements
  - small files
  - ssr compatibility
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

# NzDrawer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzDrawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzDrawer"]{0.8421, 1.0000, 0.7524, 0.0000, 0.5692, 0.5952, 0.8622, 1.0000, 1.0000, 0.3542, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzContent, nzCloseIcon, nzClosable, nzMaskClosable, nzMask, nzCloseOnNavigation, nzNoAnimation, nzKeyboard, nzTitle, nzExtra, nzFooter, nzPlacement, nzSize, nzMaskStyle, nzBodyStyle, nzWrapClassName, nzWidth, nzHeight, nzZIndex, nzOffsetX, nzOffsetY, nzVisible, onNzOnViewInit, onNzOnClose, onNzVisibleChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 77970 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 253.2 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12837 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzNoAnimation, nzFooter, nzZIndex, nzOffsetX, nzOffsetY. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 13 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 496 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzDrawer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzDrawer: [0.93, 0.50] radius: 8, color: #1a7f37
    TabItemViewDeprecated: [0.52, 0.67]
    TabSingleItemDeprecated: [0.52, 0.76]
    CopyCodeButton: [0.50, 0.44]
    DemoCodeContainer: [0.46, 0.36]
    DemoCodeTabs: [0.46, 0.43]
    TabApportionsSizeViewDeprecated: [0.45, 0.40]
    TabEqualSizeViewDeprecated: [0.45, 0.40]
    TabView: [0.45, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabItemViewDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [TabSingleItemDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can show content. Not found in this one: what it is for. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one can appear elsewhere on the page and show content. Not found in this one: what it is for. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one can appear elsewhere on the page. Only DemoCodeContainer has text that can show content. Not found in either: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one can appear elsewhere on the page. Only DemoCodeTabs has text that can show content. Not found in either: what it is for. |
| [TabApportionsSizeViewDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabapportionssizeviewdeprecated.md) | SparkComponentTab | SwiftUI | 64.4 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can show content, and has a button. Only TabApportionsSizeViewDeprecated has a button in a list and a list in a scrolling area. Not found in either: what it is for. |
| [TabEqualSizeViewDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabequalsizeviewdeprecated.md) | SparkComponentTab | SwiftUI | 64.4 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can show content, and has a button. Only TabEqualSizeViewDeprecated has a button in a list and a list in a scrolling area. Not found in either: what it is for. |
| [TabView](../rhodist-pilot-spark-ios/sparkcomponenttab-tabview.md) | SparkComponentTab | SwiftUI | 78.4 | Both can appear elsewhere on the page, carry a label and appear only sometimes, and have a button that can be pressed. | Only this one can show content, and has a button. Only TabView has a button in a list and a list in a scrolling area. Not found in either: what it is for. |
