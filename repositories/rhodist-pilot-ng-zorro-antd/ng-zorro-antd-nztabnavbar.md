---
name: NzTabNavBar
repository: rhodist-pilot/ng-zorro-antd
source: components/tabs/tab-nav-bar.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 75.77
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - required input defaults
  - simple functions
  - small files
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

# NzTabNavBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTabNavBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTabNavBar"]{1.0000, 1.0000, 0.8596, 0.0000, 0.6000, 0.5952, 0.8086, 1.0000, 0.3000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onIndexFocused, onSelectFocusedIndex, onAddClicked, onTabScroll, position, addable, hideBar, addIcon, inkBarAnimated, extraTemplate, extraContents, indicator, selectedIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: extraContents. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 168.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 265.4 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 24.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 509 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: inkBarAnimated, selectedIndex. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-tab-nav-operation"] --> c["NzTabNavBar"]
  c --> u0["NzTabs"]
```

**Components built on NzTabNavBar**

- [NzTabs](ng-zorro-antd-nztabs.md)

## Similarity

```mermaid
quadrantChart
    title NzTabNavBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTabNavBar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTabs: [0.46, 0.43]
    NzTabNavOperation: [0.45, 0.48]
    NzCarousel: [0.27, 0.46]
    Toast: [0.27, 0.48]
    DateRangePopup: [0.26, 0.48]
    InnerPopup: [0.25, 0.36]
    Carousel: [0.23, 0.22]
    WaCarousel: [0.22, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTabs](ng-zorro-antd-nztabs.md) | ng-zorro-antd | Angular | 71.8 | Both have a tab list that can show content, have a tab that can take focus, and have a button that can be hidden and react to hover. | Only NzTabs has a tab that can control another part and be disabled, and has a tab panel that can carry a label. Not found in either: what it is for. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both have a button that can be hidden and react to hover, and have a list item that can be pressed and show content. | Only this one can respond to keys, and has a tab that can take focus and be pressed. Not found in this one: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both can take focus, have a list item that can be pressed and show content, and have a button that can be pressed. | Only this one has a tab list that can show content, and has a button that can be hidden and react to hover. Only NzCarousel has a button that can carry a label. Not found in either: what it is for. |
| [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both can react to hover and respond to keys, and have a button that can be hidden and be pressed. | Only this one has room for content in a tab list, a tab in a tab list and a list item in a list. Only Toast can carry a description and carry a label, and has a button that can react to focus. Not found in either: what it is for. |
| [DateRangePopup](ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both can react to hover and take focus, have a list item that can be pressed, and have a button that can be pressed. | Only this one can respond to keys, and has a button that can be hidden. Only DateRangePopup has a button that can carry a label and be disabled. Not found in this one: what it is for. |
| [InnerPopup](ng-zorro-antd-innerpopup.md) | ng-zorro-antd | Angular | 67.3 | Both can react to hover, have a list item that can be pressed, have a button that can be pressed, and have a list item in a list. | Only this one has a tab that can take focus, and has a button that can be hidden and take focus. Not found in either: what it is for. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both can respond to keys, and have a button that can react to hover, take focus and be pressed. | Only this one has a tab list that can show content, has a tab that can take focus, and has a button that can be hidden. Only Carousel has a button that can be selected, and has an icon that can draw a picture. Not found in this one: what it is for. |
| [WaCarousel](../rhodist-pilot-webawesome/awesome-me-webawesome-wacarousel.md) | @awesome.me/webawesome | Lit | 71.1 | Both can respond to keys, have a tab that can take focus and be pressed, and have a button that can be pressed. | Only this one has a button that can be hidden and react to hover, and has a list item in a list. Only WaCarousel has a tab list that can control another part, has a tab that can carry a label, and has a region that can carry a label. Not found in this one: what it is for. |
