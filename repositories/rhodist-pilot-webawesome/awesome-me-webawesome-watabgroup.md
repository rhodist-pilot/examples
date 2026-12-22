---
name: WaTabGroup
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/tab-group/tab-group.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.36
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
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
rhodist version: source-28849daf2d67
---

# WaTabGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTabGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaTabGroup"]{1.0000, 1.0000, 0.9000, 0.2857, 0.7800, 0.1667, 0.7544, 0.5000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 195600 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 37494 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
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

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 344 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: active. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaTabGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTabGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    TabList · acme/react: [0.30, 0.28]
    TabsList · bits-ui: [0.24, 0.32]
    TabList · fixture/feature-vue-compound: [0.23, 0.81]
    NzTabNavBar: [0.22, 0.51]
    TabsList · radix-ui/react-tabs: [0.22, 0.57]
    NzTypography: [0.21, 0.45]
    RovingFocusGroupItem: [0.19, 0.34]
    ContextMenuContent: [0.19, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both can respond to keys, have a tab list that can show content, and have room for content in a tab list. | Only this one can react to focus, be pressed and appear only sometimes. Only TabList · @acme/react has a tab list that can carry a label. Not found in this one: what it is for. |
| [TabsList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both can appear only sometimes, have a tab list that can show content, and have room for content in a tab list. | Only this one can react to focus, respond to keys and be pressed. Only TabsList · bits-ui has a tab list that can run in a set direction. Not found in this one: what it is for. |
| [TabList · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tablist.md) | @fixture/feature-vue-compound | Vue | 93.8 | Both have a tab list that can show content, and have room for content in a tab list. | Only this one can react to focus, respond to keys and be pressed. Only TabList · @fixture/feature-vue-compound has a tab list that can carry a label. Not found in this one: what it is for. |
| [NzTabNavBar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabnavbar.md) | ng-zorro-antd | Angular | 75.8 | Both can respond to keys and be pressed, have a tab list that can show content, and have room for content in a tab list. | Only this one can react to focus. Only NzTabNavBar has a tab that can take focus, and has a button that can be hidden and react to hover. Not found in either: what it is for. |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both can react to focus and be pressed, and have a tab list that can show content. | Only this one can respond to keys and appear only sometimes, and has room for content in a tab list. Only TabsList · @radix-ui/react-tabs can take focus, and has a tab list that can run in a set direction. Not found in this one: what it is for. |
| [NzTypography](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztypography.md) | ng-zorro-antd | Angular | 72.6 | Both can react to focus, be pressed, appear only sometimes and show content. | Only this one can respond to keys, and has room for content in a tab list. Not found in either: what it is for. |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, respond to keys, be pressed and appear only sometimes. | Only this one has a tab list that can show content, and has room for content in a tab list. Only RovingFocusGroupItem has text that can take focus and show content. Not found in either: what it is for. |
| [ContextMenuContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys, be pressed and appear only sometimes. | Only this one has room for content in a tab list. Only ContextMenuContent can take focus, and has a menu that can show content. Not found in either: what it is for. |
