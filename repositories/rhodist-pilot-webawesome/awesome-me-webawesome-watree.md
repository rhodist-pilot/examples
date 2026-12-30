---
name: WaTree
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/tree/tree.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 71.66
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - small files
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaTree

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTree
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaTree"]{1.0000, 1.0000, 0.8667, 0.0952, 0.7400, 0.1667, 0.6639, 0.5000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: role, tabIndex. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 188.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 36.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 9.3 KB of code from outside its repository, mostly from @lit/context, @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 310 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: role. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaTree
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTree: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkTree: [0.29, 0.77]
    NodeList: [0.28, 0.48]
    Tree: [0.28, 0.30]
    NavigationMenuViewport: [0.19, 0.61]
    Notification: [0.17, 0.33]
    TransferListItem: [0.17, 0.46]
    CascaderSelectMenu: [0.17, 0.46]
    PopselectPanel: [0.17, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CdkTree](../angular-components/angular-cdk-cdktree.md) | @angular/cdk | Angular | 88.0 | Both are trees. Both can respond to keys and show content, and have a tree. | Only this one has a tree that can react to focus, take focus and take several choices. |
| [NodeList](../react-component-tree/rc-component-tree-nodelist.md) | @rc-component/tree | React | 70.2 | Both are trees. Both can be hidden and show content, and have a tree. | Only this one has a tree that can react to focus, take focus and take several choices. Only NodeList can appear only sometimes. |
| [Tree](../react-component-tree/rc-component-tree-tree.md) | @rc-component/tree | React | 59.6 | Both are trees. Both can be hidden and show content, and have a tree. | Only this one has a tree that can react to focus, take focus and take several choices. Only Tree can appear only sometimes. |
| [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) | @base-ui/react | React | 78.5 | Both can react to focus and take focus, and have text that can be hidden and show content. | Only this one can respond to keys, and has a tree that can take focus and take several choices. Only NavigationMenuViewport can appear only sometimes, and has text that can take focus. Not found in NavigationMenuViewport: what it is for. |
| [Notification](../rhodist-pilot-naive-ui/naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both can be pressed, have text that can be hidden and show content, and have room for content in text. | Only this one has a tree that can react to focus, take focus and take several choices. Only Notification can react to hover, and has text that can be disabled and carry a label. Not found in Notification: what it is for. |
| [TransferListItem](../rhodist-pilot-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) | naive-ui | Vue | 69.2 | Both can respond to keys and take focus, and have text that can be hidden and show content. | Only this one has a tree that can react to focus, take focus and take several choices. Only TransferListItem has a checkbox that can carry a label, take focus and change a value. Not found in TransferListItem: what it is for. |
| [CascaderSelectMenu](../rhodist-pilot-naive-ui/naive-ui-cascaderselectmenu.md) | naive-ui | Vue | 69.3 | Both can react to focus and respond to keys, and have text that can be hidden and show content. | Only this one has a tree that can take several choices. Only CascaderSelectMenu can scroll, and has text that can be disabled and carry a label. Not found in CascaderSelectMenu: what it is for. |
| [PopselectPanel](../rhodist-pilot-naive-ui/naive-ui-popselectpanel.md) | naive-ui | Vue | 64.6 | Both can react to focus and respond to keys, and have text that can be hidden and show content. | Only this one has a tree that can take several choices. Only PopselectPanel can scroll, and has text that can be disabled and carry a label. Not found in PopselectPanel: what it is for. |
