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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onIndexFocused, onSelectFocusedIndex, onAddClicked, onTabScroll, position, addable, hideBar, addIcon, inkBarAnimated, extraTemplate, extraContents, indicator, selectedIndex. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required input 'extraContents', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 168639 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 265.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 24810 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 10 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 509 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: inkBarAnimated, selectedIndex. _Effort: medium._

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
