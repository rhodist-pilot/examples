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
rhodist version: source-42e1f44fabbe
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

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 137394 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 28576 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
