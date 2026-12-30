---
name: WaCopyButton
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/copy-button/copy-button.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 70.53
findings:
  - accessibility tests
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - interaction tests
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - small files
  - ssr compatibility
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

# WaCopyButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaCopyButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaCopyButton"]{1.0000, 1.0000, 0.7315, 0.2857, 0.3692, 0.1667, 0.8400, 0.5000, 1.0000, 0.7500, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 182.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 78.7 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: copyLabel, errorLabel, from, successLabel, value. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 306 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `copy-button.ts:308`: Catch parameter 'error' is caught but never used.

## Similarity

```mermaid
quadrantChart
    title WaCopyButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaCopyButton: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarDay: [0.57, 0.40]
    CalendarNextButton: [0.57, 0.44]
    CalendarPrevButton: [0.57, 0.44]
    Chip.ClearButton: [0.57, 0.70]
    PasswordToggleFieldToggle: [0.55, 0.59]
    IconButton: [0.55, 0.36]
    ChipDashed: [0.49, 0.81]
    FilledIconButton: [0.49, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only CalendarDay has a button that can take focus. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only CalendarNextButton has a button that can take focus. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only CalendarPrevButton has a button that can take focus. |
| [Chip.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-chip-clearbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only Chip.ClearButton has a button that can take focus. |
| [PasswordToggleFieldToggle](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) | @radix-ui/react-password-toggle-field | React | 76.1 | Both are buttons. Both can be pressed, and have a button that can be hidden, carry a label and show content. | Only this one can appear only sometimes, and has a button that can be disabled. Only PasswordToggleFieldToggle has a button that can control another part. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one can appear only sometimes, has a button that can be hidden, and has room for content in a button. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both can be pressed, have a button that can be disabled and show content, and have room for content in a button. | Only this one can appear only sometimes, and has a button that can be hidden and carry a label. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both can be pressed, have a button that can be disabled and show content, and have room for content in a button. | Only this one can appear only sometimes, and has a button that can be hidden and carry a label. |
