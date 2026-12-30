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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzContent, nzCloseIcon, nzClosable, nzMaskClosable, nzMask, nzCloseOnNavigation, nzNoAnimation, nzKeyboard, nzTitle, nzExtra, nzFooter, nzPlacement, nzSize, nzMaskStyle, nzBodyStyle, nzWrapClassName, nzWidth, nzHeight, nzZIndex, nzOffsetX, nzOffsetY, nzVisible, onNzOnViewInit, onNzOnClose, onNzVisibleChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 78.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 253.2 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzNoAnimation, nzFooter, nzZIndex, nzOffsetX, nzOffsetY. Add a type to each one. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 13 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 496 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
