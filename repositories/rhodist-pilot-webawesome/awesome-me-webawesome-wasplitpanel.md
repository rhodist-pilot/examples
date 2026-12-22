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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 30989 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7092 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
