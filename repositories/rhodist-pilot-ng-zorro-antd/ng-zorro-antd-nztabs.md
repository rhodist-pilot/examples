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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSelectedIndex, nzTabPosition, nzTabBarExtraContent, nzCanDeactivate, nzAddIcon, nzTabBarStyle, nzType, nzSize, nzAnimated, nzTabBarGutter, nzHideAdd, nzCentered, nzHideAll, nzLinkRouter, nzLinkExact, nzDestroyInactiveTabPane, nzIndicator, onNzSelectChange, onNzSelectedIndexChange, onNzTabListScroll, onNzClose, onNzAdd. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 200353 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 29159 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 265.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input count.** The component takes 22 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzSelectedIndex, nzHideAll, nzLinkRouter, nzLinkExact, nzDestroyInactiveTabPane. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 10 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 424 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
    WaLightbox: [0.28, 0.51]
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
| [WaLightbox](../rhodist-pilot-webawesome/awesome-me-webawesome-walightbox.md) | @awesome.me/webawesome | Lit | 72.3 | Both have a tab that can take focus, control another part and be pressed, and have a button that can be hidden. | Only this one has a tab list that can show content, and has a tab that can show content and be disabled. Only WaLightbox has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can take focus. Not found in this one: what it is for. |
| [WaCarousel](../rhodist-pilot-webawesome/awesome-me-webawesome-wacarousel.md) | @awesome.me/webawesome | Lit | 71.1 | Both can control another part, and have a tab that can take focus, be pressed and be selected. | Only this one has a tab that can control another part and be disabled, and has a button that can be hidden. Only WaCarousel has a tab list that can control another part, has a tab that can carry a label, and has a region that can carry a label. Not found in this one: what it is for. |
