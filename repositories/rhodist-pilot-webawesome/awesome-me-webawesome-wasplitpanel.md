---
name: WaSplitPanel
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/split-panel/split-panel.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 74.2
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - semantic elements
  - simple functions
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaSplitPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaSplitPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaSplitPanel"]{0.8000, 1.0000, 1.0000, 0.2857, 0.7400, 0.1667, 0.8042, 0.5000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 31.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaSplitPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaSplitPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSplitterBar: [0.47, 0.47]
    SplitBar: [0.42, 0.50]
    MenuSeparator: [0.35, 0.28]
    Divider · spark-ui/components: [0.30, 0.66]
    Divider · naive-ui: [0.28, 0.45]
    WaDivider: [0.28, 0.60]
    ContextMenuSeparator: [0.28, 0.44]
    DropdownMenuSeparator: [0.28, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSplitterBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsplitterbar.md) | ng-zorro-antd | Angular | 72.4 | Both are separators. Both can be pressed, and have a separator that can keep a value within limits and hold a value. | Only this one has a separator that can take focus, respond to keys and carry a label. Only NzSplitterBar can appear only sometimes. |
| [SplitBar](../rhodist-pilot-ant-design/antd-splitbar.md) | antd | React | 73.9 | Both are separators. Both can respond to keys, and have a separator that can be pressed, keep a value within limits and hold a value. | Only this one has a separator that can take focus, respond to keys and carry a label. Only SplitBar has a separator that can be disabled and run in a set direction, and has a button that can respond to keys. |
| [MenuSeparator](../rhodist-pilot-bits-ui/bits-ui-menuseparator.md) | bits-ui | Svelte | 60.9 | Both are separators. Both have a separator that can show content, and have room for content in a separator and room for content. | Only this one has a separator that can take focus, respond to keys and carry a label. Only MenuSeparator can appear only sometimes. |
| [Divider · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both have a separator that can show content, and have room for content. | Only this one has a separator that can take focus, respond to keys and carry a label. Only Divider · @spark-ui/components has a separator that can run in a set direction. |
| [Divider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-divider.md) | naive-ui | Vue | 71.2 | Both are separators. Both can show content, and have room for content in a separator and a separator. | Only this one has a separator that can take focus, respond to keys and carry a label. Only Divider · naive-ui can appear only sometimes. |
| [WaDivider](awesome-me-webawesome-wadivider.md) | @awesome.me/webawesome | Lit | 80.2 | Both are separators. Both can show content, and have room for content in a separator and a separator. | Only this one has a separator that can take focus, respond to keys and carry a label. Only WaDivider has a separator that can run in a set direction. |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator that can show content. | Only this one has a separator that can take focus, respond to keys and carry a label. Only ContextMenuSeparator has a separator that can run in a set direction. |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both have a separator that can show content. | Only this one has a separator that can take focus, respond to keys and carry a label. Only DropdownMenuSeparator has a separator that can run in a set direction. |
