---
name: WaComparison
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/comparison/comparison.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.9
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - locale aware formatting
  - no known vulnerabilities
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

# WaComparison

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaComparison
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaComparison"]{1.0000, 1.0000, 1.0000, 0.2857, 0.7000, 0.1667, 0.8792, 0.5000, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 137.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaComparison
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaComparison: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsePanel: [0.12, 0.41]
    MenuSubmenuTrigger: [0.12, 0.56]
    WaSplitPanel: [0.11, 0.47]
    Menu.SubmenuTrigger: [0.11, 0.57]
    ComboboxButton: [0.11, 0.59]
    Disclosure: [0.09, 0.15]
    DisclosureButton: [0.09, 0.65]
    MenuButton: [0.09, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both can respond to keys, take focus and be pressed, and have room for content. | Only this one has a scroll bar that can control another part, keep a value within limits and hold a value. Only CollapsePanel can appear only sometimes, and has text that can take focus and show content. Not found in either: what it is for. |
| [MenuSubmenuTrigger](../mui-base-ui/base-ui-react-menusubmenutrigger.md) | @base-ui/react | React | 79.6 | Both can control another part, respond to keys, take focus and show content. | Only this one can be pressed, and has a scroll bar that can keep a value within limits and hold a value. Only MenuSubmenuTrigger can react to focus and appear only sometimes. Not found in either: what it is for. |
| [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) | @awesome.me/webawesome | Lit | 74.2 | Both can keep a value within limits, hold a value, respond to keys and take focus. | Only this one has a scroll bar that can show content, control another part and take focus. Only WaSplitPanel has a separator that can take focus, carry a label and keep a value within limits. Not found in this one: what it is for. |
| [Menu.SubmenuTrigger](../rhodist-pilot-spark-web/spark-ui-components-menu-submenutrigger.md) | @spark-ui/components | React | 80.0 | Both can control another part, respond to keys, take focus and show content. | Only this one can be pressed, and has a scroll bar that can keep a value within limits and hold a value. Only Menu.SubmenuTrigger can react to focus and appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [ComboboxButton](../rhodist-pilot-headlessui/headlessui-vue-comboboxbutton.md) | @headlessui/vue | Vue | 81.3 | Both can control another part, respond to keys, take focus and be pressed. | Only this one has a scroll bar that can keep a value within limits and hold a value, and has room for content in a scroll bar. Only ComboboxButton can open a popup, open and close and be disabled. Not found in either: what it is for. |
| [Disclosure](../rhodist-pilot-headlessui/playground-vue-disclosure.md) | playground-vue | Vue | 54.8 | Both can control another part, respond to keys, be pressed and show content. | Only this one has a scroll bar that can take focus, keep a value within limits and hold a value. Only Disclosure can open and close and be disabled. Not found in either: what it is for. |
| [DisclosureButton](../rhodist-pilot-headlessui/headlessui-vue-disclosurebutton.md) | @headlessui/vue | Vue | 85.1 | Both can control another part, respond to keys, be pressed and show content. | Only this one has a scroll bar that can take focus, keep a value within limits and hold a value. Only DisclosureButton can open and close and be disabled. Not found in either: what it is for. |
| [MenuButton](../rhodist-pilot-headlessui/headlessui-vue-menubutton.md) | @headlessui/vue | Vue | 84.4 | Both can control another part, respond to keys, be pressed and show content. | Only this one has a scroll bar that can take focus, keep a value within limits and hold a value. Only MenuButton can open a popup and open and close. Not found in either: what it is for. |
