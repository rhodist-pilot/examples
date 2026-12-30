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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: presence, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: presence (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 54.6 KB of code from outside its repository, mostly from runed, svelte-toolbelt, esm-env. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
