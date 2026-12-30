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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 195.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 37.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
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

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 344 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: active. Add a type to each one. _Effort: medium._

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
    NzTypography: [0.21, 0.50]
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
| [NzTypography](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztypography.md) | ng-zorro-antd | Angular | 75.6 | Both can react to focus, be pressed, appear only sometimes and show content. | Only this one can respond to keys, and has room for content in a tab list. Not found in either: what it is for. |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, respond to keys, be pressed and appear only sometimes. | Only this one has a tab list that can show content, and has room for content in a tab list. Only RovingFocusGroupItem has text that can take focus and show content. Not found in either: what it is for. |
| [ContextMenuContent](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenucontent.md) | @radix-ui/react-context-menu | React | 70.7 | Both can react to focus, respond to keys, be pressed and appear only sometimes. | Only this one has room for content in a tab list. Only ContextMenuContent can take focus, and has a menu that can show content. Not found in either: what it is for. |
