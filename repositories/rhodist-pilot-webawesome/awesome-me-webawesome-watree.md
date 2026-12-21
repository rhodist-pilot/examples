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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: role, tabIndex. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 188675 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 36737 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 9.3 KB of code from outside its repository, most of it from @lit/context, @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 310 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: role. _Effort: medium._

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
