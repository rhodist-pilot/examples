---
name: NzTabs
repository: rhodist-pilot/ng-zorro-antd
source: components/tabs/tabs.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 71.85
findings:
  - accessibility tests
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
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

# NzTabs

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTabs"]{0.8182, 1.0000, 0.7670, 0.0000, 0.6000, 0.5952, 0.8822, 1.0000, 0.8000, 0.3454, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzSelectedIndex, nzTabPosition, nzTabBarExtraContent, nzCanDeactivate, nzAddIcon, nzTabBarStyle, nzType, nzSize, nzAnimated, nzTabBarGutter, nzHideAdd, nzCentered, nzHideAll, nzLinkRouter, nzLinkExact, nzDestroyInactiveTabPane, nzIndicator, onNzSelectChange, onNzSelectedIndexChange, onNzTabListScroll, onNzClose, onNzAdd. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 200.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 29.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 265.4 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input count.** The component takes 22 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzSelectedIndex, nzHideAll, nzLinkRouter, nzLinkExact, nzDestroyInactiveTabPane. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Code Quality

- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 424 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-tabs-nav"] --> c["NzTabs"]
```

## Similarity

```mermaid
quadrantChart
    title NzTabs
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTabs: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTabNavBar: [0.46, 0.57]
    TabsInDialog: [0.38, 0.22]
    SimpleTabs: [0.36, 0.28]
    Tab: [0.31, 0.72]
    NzTabNavOperation: [0.31, 0.55]
    TabsTrigger: [0.30, 0.50]
    WaLightbox: [0.28, 0.53]
    WaCarousel: [0.26, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTabNavBar](ng-zorro-antd-nztabnavbar.md) | ng-zorro-antd | Angular | 75.8 | Both have a tab list that can show content, have a tab that can take focus, and have a button that can be hidden and react to hover. | Only this one has a tab that can control another part and be disabled, and has a tab panel that can carry a label. Not found in either: what it is for. |
| [TabsInDialog](../rhodist-pilot-headlessui/playground-vue-tabsindialog.md) | playground-vue | Vue | 55.2 | Both have a tab list that can show content, and have a tab that can take focus, show content and control another part. | Only this one has a button that can react to hover and take focus, and has a button in a tab. Only TabsInDialog has a tab list that can run in a set direction, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for. |
| [SimpleTabs](../rhodist-pilot-headlessui/playground-vue-simpletabs.md) | playground-vue | Vue | 58.9 | Both have a tab list that can show content, and have a tab that can take focus, show content and control another part. | Only this one has a button that can be hidden and react to hover, and has a list item that can be pressed. Only SimpleTabs has a tab list that can run in a set direction, and has a tab panel that can take focus and be hidden. Not found in this one: what it is for. |
| [Tab](../rhodist-pilot-headlessui/headlessui-vue-tab.md) | @headlessui/vue | Vue | 84.9 | Both have a tab that can take focus, show content, control another part and be disabled. | Only this one has a tab list that can show content, has a button that can be hidden, and has a tab panel that can carry a label. Not found in this one: what it is for. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both have a button that can be hidden and react to hover, and have a list item that can be pressed and show content. | Only this one has a tab that can take focus, control another part and be disabled. Not found in this one: what it is for. |
| [TabsTrigger](../rhodist-pilot-bits-ui/bits-ui-tabstrigger.md) | bits-ui | Svelte | 71.7 | Both have a tab that can take focus, show content, control another part and be disabled. | Only this one has a tab list that can show content, has a button that can be hidden, and has a tab panel that can carry a label. Only TabsTrigger has a tab that can react to focus. Not found in this one: what it is for. |
| [WaLightbox](../rhodist-pilot-webawesome/awesome-me-webawesome-walightbox.md) | @awesome.me/webawesome | Lit | 73.6 | Both have a tab that can take focus, control another part and be pressed, and have a button that can be hidden. | Only this one has a tab list that can show content, and has a tab that can show content and be disabled. Only WaLightbox has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can take focus. Not found in this one: what it is for. |
| [WaCarousel](../rhodist-pilot-webawesome/awesome-me-webawesome-wacarousel.md) | @awesome.me/webawesome | Lit | 71.1 | Both can control another part, and have a tab that can take focus, be pressed and be selected. | Only this one has a tab that can control another part and be disabled, and has a button that can be hidden. Only WaCarousel has a tab list that can control another part, has a tab that can carry a label, and has a region that can carry a label. Not found in this one: what it is for. |
