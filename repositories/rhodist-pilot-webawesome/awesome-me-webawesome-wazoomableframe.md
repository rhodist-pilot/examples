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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 143380 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 29431 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: label, zoomLevels. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
    CalendarDay: [0.35, 0.28]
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
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Only CalendarDay has a button that can take focus. Not found in this one: what it is for. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Only CalendarNextButton has a button that can take focus. Not found in this one: what it is for. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Only CalendarPrevButton has a button that can take focus. Not found in this one: what it is for. |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both have a button that can carry a label, be disabled, show content and be pressed. | Only this one can load something, work in a form and show an image or media. Not found in this one: what it is for. |
| [NudgerForm](../rhodist-pilot-spark-android/spark-nudgerform.md) | spark | Jetpack Compose | 84.7 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one can load something, work in a form and show an image or media. Only NudgerForm can take focus. Not found in either: what it is for. |
| [DisplayModeToggleButton](../compose-material3/material3-displaymodetogglebutton.md) | material3 | Jetpack Compose | 72.7 | Both can show an image or media, have a button that can be disabled and be pressed, and have text that can show content. | Only this one can load something and work in a form, and has a button that can carry a label. Only DisplayModeToggleButton has text in a tooltip and an image in a button. Not found in either: what it is for. |
