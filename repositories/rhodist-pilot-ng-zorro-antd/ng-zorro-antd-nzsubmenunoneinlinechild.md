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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: menuClass, theme, mode, position, open, nzDisabled, nzTriggerSubMenuAction, onSubMenuMouseState. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
