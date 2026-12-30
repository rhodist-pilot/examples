---
name: WaZoomableFrame
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/zoomable-frame/zoomable-frame.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.45
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaZoomableFrame

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaZoomableFrame
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaZoomableFrame"]{1.0000, 1.0000, 0.8857, 0.2857, 0.5385, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 0.6250, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 143.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 29.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: label, zoomLevels. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `zoomable-frame.ts:249`: Unexpected aliasing of 'this' to local variable.

## Similarity

```mermaid
quadrantChart
    title WaZoomableFrame
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaZoomableFrame: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITab: [0.35, 0.72]
    SparkUIXXX: [0.35, 0.71]
    CalendarDay: [0.35, 0.32]
    CalendarNextButton: [0.35, 0.35]
    CalendarPrevButton: [0.35, 0.35]
    IconButton: [0.33, 0.28]
    NudgerForm: [0.33, 0.65]
    DisplayModeToggleButton: [0.33, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUITab](../rhodist-pilot-spark-ios/spark-sparkuitab.md) | Spark | UIKit | 88.4 | Both can show an image or media, and have a button that can carry a label, be disabled and show content. | Only this one can load something and work in a form, and has text that can show content. Only SparkUITab can be hidden, and has a scrolling area in a button. Not found in this one: what it is for. |
| [SparkUIXXX](../rhodist-pilot-spark-ios/spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) | Spark | UIKit | 88.3 | Both can show an image or media, and have a button that can carry a label, be disabled and show content. | Only this one can load something and work in a form, and has text that can show content. Only SparkUIXXX can be hidden, and has a scrolling area in a button. Not found in this one: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Only CalendarDay has a button that can take focus. Not found in this one: what it is for. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Only CalendarNextButton has a button that can take focus. Not found in this one: what it is for. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Only CalendarPrevButton has a button that can take focus. Not found in this one: what it is for. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Not found in this one: what it is for. |
| [NudgerForm](../rhodist-pilot-spark-android/spark-nudgerform.md) | spark | Jetpack Compose | 84.7 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one can load something, work in a form and show an image or media. Only NudgerForm can take focus. Not found in either: what it is for. |
| [DisplayModeToggleButton](../compose-material3/material3-displaymodetogglebutton.md) | material3 | Jetpack Compose | 72.7 | Both can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one can load something and work in a form, and has a button that can carry a label. Only DisplayModeToggleButton has text in a tooltip and an image in a button. Not found in either: what it is for. |
