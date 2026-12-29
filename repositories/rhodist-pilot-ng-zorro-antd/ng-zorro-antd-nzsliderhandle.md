---
name: NzSliderHandle
repository: rhodist-pilot/ng-zorro-antd
source: components/slider/handle.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 69.36
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzSliderHandle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSliderHandle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSliderHandle"]{1.0000, 0.8500, 0.0000, 0.4800, 0.5952, 0.9167, 1.0000, 0.1500, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: vertical, reverse, offset, value, tooltipVisible, tooltipPlacement, tooltipFormatter, active, dir, dragging. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 70.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: active. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzSliderHandle"] --> u0["NzSlider"]
```

**Components built on NzSliderHandle**

- [NzSlider](ng-zorro-antd-nzslider.md)

## Similarity

```mermaid
quadrantChart
    title NzSliderHandle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSliderHandle: [0.93, 0.50] radius: 8, color: #1a7f37
    Handle: [0.18, 0.49]
    VerticalDragHandle: [0.18, 0.82]
    NzSubmenuNoneInlineChild: [0.18, 0.62]
    Toaster: [0.16, 0.45]
    NzSlider: [0.16, 0.37]
    NzNotification: [0.16, 0.47]
    NzNotificationContainer: [0.16, 0.44]
    FilterDropdownList: [0.15, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Handle](../rhodist-pilot-spark-android/spark-handle.md) | spark | Jetpack Compose | 68.9 | Both can react to hover. | Only this one can take focus. Not found in either: what it is for. |
| [VerticalDragHandle](../compose-material3/material3-verticaldraghandle.md) | material3 | Jetpack Compose | 88.5 | Both can react to hover. | Only this one can take focus. Not found in either: what it is for. |
| [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) | ng-zorro-antd | Angular | 76.4 | Both can react to hover. | Only this one can take focus. Only NzSubmenuNoneInlineChild can show content. Not found in either: what it is for. |
| [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) | react-hot-toast | React | 66.5 | Both can react to hover. | Only this one can take focus. Only Toaster can appear only sometimes and show content. Not found in either: what it is for. |
| [NzSlider](ng-zorro-antd-nzslider.md) | ng-zorro-antd | Angular | 61.6 | Both can react to hover and take focus. | Only NzSlider can respond to keys and appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [NzNotification](ng-zorro-antd-nznotification.md) | ng-zorro-antd | Angular | 67.3 | Both can react to hover and take focus. | Only NzNotification can be pressed and appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [NzNotificationContainer](ng-zorro-antd-nznotificationcontainer.md) | ng-zorro-antd | Angular | 65.9 | Both can react to hover and take focus. | Only NzNotificationContainer can be pressed and appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [FilterDropdownList](../mui-base-ui/base-ui-react-filterdropdownlist.md) | @base-ui/react | React | 68.6 | Both can react to hover and take focus. | Only FilterDropdownList can react to focus, be pressed and show content. Not found in either: what it is for. |
