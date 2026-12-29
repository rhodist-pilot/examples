---
name: NzSubmenuNoneInlineChild
repository: rhodist-pilot/ng-zorro-antd
source: components/menu/submenu-non-inline-child.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 76.41
findings:
  - accessibility tests
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzSubmenuNoneInlineChild

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSubmenuNoneInlineChild
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSubmenuNoneInlineChild"]{1.0000, 0.8750, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: menuClass, theme, mode, position, open, nzDisabled, nzTriggerSubMenuAction, onSubMenuMouseState. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzSubmenuNoneInlineChild
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSubmenuNoneInlineChild: [0.93, 0.50] radius: 8, color: #1a7f37
    Handle: [0.26, 0.37]
    VerticalDragHandle: [0.26, 0.70]
    Toaster: [0.24, 0.33]
    NzDropdownMenu: [0.20, 0.48]
    Countdown: [0.19, 0.43]
    NzMessage: [0.19, 0.44]
    NzMessageContainer: [0.19, 0.33]
    Statistic: [0.19, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Handle](../rhodist-pilot-spark-android/spark-handle.md) | spark | Jetpack Compose | 68.9 | Both can react to hover. | Only this one can show content. Not found in either: what it is for. |
| [VerticalDragHandle](../compose-material3/material3-verticaldraghandle.md) | material3 | Jetpack Compose | 88.5 | Both can react to hover. | Only this one can show content. Not found in either: what it is for. |
| [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) | react-hot-toast | React | 66.5 | Both can react to hover and show content. | Only Toaster can appear only sometimes. Not found in either: what it is for. |
| [NzDropdownMenu](ng-zorro-antd-nzdropdownmenu.md) | ng-zorro-antd | Angular | 75.1 | Both can react to hover and show content. | Only NzDropdownMenu can appear only sometimes. Not found in either: what it is for. |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover and show content. | Only Countdown can appear only sometimes, has text that can show content, and has a list item in a list. Not found in either: what it is for. |
| [NzMessage](ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover and show content. | Only NzMessage can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover and show content. | Only NzMessageContainer can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [Statistic](../rhodist-pilot-ant-design/antd-statistic.md) | antd | React | 81.9 | Both can react to hover and show content. | Only Statistic can appear only sometimes, has text that can show content, and has a list item in a list. Not found in either: what it is for. |
