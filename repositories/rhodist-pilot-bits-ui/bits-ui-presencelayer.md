---
name: PresenceLayer
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/utilities/presence-layer/presence-layer.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.12
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PresenceLayer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PresenceLayer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PresenceLayer"]{1.0000, 0.6429, 0.2143, 0.0000, 0.7857, 1.0000, 1.0000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: presence, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: presence (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 54.6 KB of code from outside its repository, most of it from runed, svelte-toolbelt, esm-env. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["PresenceLayer"] --> u0["NavigationMenuContent"]
  c --> u1["NavigationMenuIndicator"]
  c --> u2["NavigationMenuViewport"]
  c --> u3["ScrollAreaScrollbarAuto"]
  c --> u4["ScrollAreaScrollbarHover"]
  c --> u5["ScrollAreaScrollbarScroll"]
  c --> u6["ScrollAreaThumb"]
```

**Components built on PresenceLayer**

- [NavigationMenuContent](bits-ui-navigationmenucontent.md)
- [NavigationMenuIndicator](bits-ui-navigationmenuindicator.md)
- [NavigationMenuViewport](bits-ui-navigationmenuviewport.md)
- [ScrollAreaScrollbarAuto](bits-ui-scrollareascrollbarauto.md)
- [ScrollAreaScrollbarHover](bits-ui-scrollareascrollbarhover.md)
- [ScrollAreaScrollbarScroll](bits-ui-scrollareascrollbarscroll.md)
- [ScrollAreaThumb](bits-ui-scrollareathumb.md)

## Similarity

```mermaid
quadrantChart
    title PresenceLayer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PresenceLayer: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonImageView: [0.34, 0.78]
    CdkStep: [0.34, 0.74]
    ConfigProvider: [0.34, 0.42]
    Frozen: [0.34, 0.58]
    ListboxSelectedOption: [0.34, 0.59]
    NzCardTab: [0.34, 0.65]
    NzDescriptionsItem: [0.34, 0.64]
    NzListItemAction: [0.34, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonImageView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ConfigProvider](../rhodist-pilot-naive-ui/naive-ui-configprovider.md) | naive-ui | Vue | 61.5 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [Frozen](../rhodist-pilot-headlessui/headlessui-react-frozen.md) | @headlessui/react | React | 70.7 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ListboxSelectedOption](../rhodist-pilot-headlessui/headlessui-react-listboxselectedoption.md) | @headlessui/react | React | 71.7 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzCardTab](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) | ng-zorro-antd | Angular | 75.3 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzDescriptionsItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) | ng-zorro-antd | Angular | 74.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzListItemAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) | ng-zorro-antd | Angular | 70.6 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
