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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 182157 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 35786 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 78.7 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: copyLabel, errorLabel, from, successLabel, value. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 306 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `copy-button.ts:308`: Catch parameter 'error' is caught but never used.

## Similarity

```mermaid
quadrantChart
    title WaCopyButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaCopyButton: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarDay: [0.57, 0.36]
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
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only CalendarDay has a button that can take focus. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only CalendarNextButton has a button that can take focus. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only CalendarPrevButton has a button that can take focus. |
| [Chip.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-chip-clearbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one has a button that can be hidden. Only Chip.ClearButton has a button that can take focus. |
| [PasswordToggleFieldToggle](../rhodist-pilot-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) | @radix-ui/react-password-toggle-field | React | 76.1 | Both are buttons. Both can be pressed, and have a button that can be hidden, carry a label and show content. | Only this one can appear only sometimes, and has a button that can be disabled. Only PasswordToggleFieldToggle has a button that can control another part. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both can be pressed, and have a button that can carry a label, be disabled and show content. | Only this one can appear only sometimes, has a button that can be hidden, and has room for content in a button. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both can be pressed, have a button that can be disabled and show content, and have room for content in a button. | Only this one can appear only sometimes, and has a button that can be hidden and carry a label. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both can be pressed, have a button that can be disabled and show content, and have room for content in a button. | Only this one can appear only sometimes, and has a button that can be hidden and carry a label. |
