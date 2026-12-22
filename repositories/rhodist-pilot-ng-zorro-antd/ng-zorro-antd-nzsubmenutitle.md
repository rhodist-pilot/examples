---
name: NzSubMenuTitle
repository: rhodist-pilot/ng-zorro-antd
source: components/menu/submenu-title.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 71.72
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - keyboard operability
  - semantic elements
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

# NzSubMenuTitle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSubMenuTitle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSubMenuTitle"]{0.3333, 1.0000, 0.9583, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzIcon, nzTitle, nzDisabled, paddingLeft, mode, nzTriggerSubMenuAction, onToggleSubMenu, onSubMenuMouseState. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 38990 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzDisabled. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzSubMenuTitle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSubMenuTitle: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuTrigger: [0.43, 0.57]
    App: [0.38, 0.22]
    Checkbox: [0.38, 0.64]
    Group: [0.38, 0.56]
    Transfer.List: [0.38, 0.55]
    Cell: [0.37, 0.37]
    Ellipsis: [0.37, 0.28]
    NPerformantEllipsis: [0.37, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only Cell can appear elsewhere on the page. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only Ellipsis can appear elsewhere on the page. Not found in this one: what it is for. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only NPerformantEllipsis can appear elsewhere on the page. Not found in this one: what it is for. |
