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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 151.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 31.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
