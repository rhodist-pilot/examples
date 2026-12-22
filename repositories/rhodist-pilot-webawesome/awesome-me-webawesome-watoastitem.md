---
name: WaToastItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/toast-item/toast-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 72.62
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - interaction tests
  - loading state handling
  - no known vulnerabilities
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

# WaToastItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaToastItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaToastItem"]{1.0000, 1.0000, 1.0000, 0.2857, 0.3077, 0.1667, 0.9167, 0.5000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 151698 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 31027 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaToastItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaToastItem: [0.93, 0.50] radius: 8, color: #1a7f37
    RangeCalendarDay: [0.40, 0.33]
    Button: [0.35, 0.08]
    Page: [0.35, 0.10]
    Example: [0.34, 0.11]
    Notification: [0.33, 0.57]
    PurePanel · antd: [0.33, 0.42]
    PurePanel · antd: [0.33, 0.49]
    CopyCodeButton: [0.32, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RangeCalendarDay](../rhodist-pilot-bits-ui/bits-ui-rangecalendarday.md) | bits-ui | Svelte | 62.2 | Both can react to hover, and have a button that can react to focus, carry a label and be pressed. | Only RangeCalendarDay has a button that can take focus, be disabled and show content. Not found in this one: what it is for. |
| [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both can show content, and have a button that can react to focus and be pressed. | Only this one can react to hover, and has a button that can carry a label. Only Button has a button that can show content. Not found in this one: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md) | @repo/ssr-testing | React | 48.9 | Both can show content, and have a button that can react to focus and be pressed. | Only this one can react to hover, and has a button that can carry a label. Only Page has a button that can show content. Not found in either: what it is for. |
| [Example](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both can show content, and have a button that can react to focus and be pressed. | Only this one can react to hover, and has a button that can carry a label. Only Example can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for. |
| [Notification](../react-component-notification/rc-component-notification-notification.md) | @rc-component/notification | React | 76.7 | Both can react to hover, and have a button that can carry a label and be pressed. | Only this one has a button that can react to focus. Only Notification can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-message-purepanel-purepanel.md) | antd | React | 67.9 | Both can react to hover, and have a button that can carry a label and be pressed. | Only this one has a button that can react to focus. Only PurePanel · antd can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-notification-purepanel-purepanel.md) | antd | React | 71.8 | Both can react to hover, and have a button that can carry a label and be pressed. | Only this one has a button that can react to focus. Only PurePanel · antd can appear only sometimes, and has a button that can show content. Not found in either: what it is for. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both have a button that can carry a label and be pressed. | Only this one can react to hover and show content, and has a button that can react to focus. Only CopyCodeButton can appear only sometimes. Not found in this one: what it is for. |
