---
name: WaFormatDate
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/format-date/format-date.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 72.61
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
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

# WaFormatDate

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaFormatDate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaFormatDate"]{1.0000, 0.9600, 0.2857, 0.4000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 20.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title WaFormatDate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaFormatDate: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.71, 0.50]
    BitsConfigDirectionTest: [0.71, 0.46]
    CheckboxIndicator: [0.71, 0.71]
    RadioIndicator: [0.71, 0.71]
    Time: [0.71, 0.46]
    WaRelativeTime: [0.71, 0.51]
    Divider.Content: [0.67, 0.63]
    RatingDisplay.Count: [0.67, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [RadioIndicator](../mui-base-ui/base-ui-react-radioindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Time](../rhodist-pilot-naive-ui/naive-ui-time.md) | naive-ui | Vue | 70.1 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [WaRelativeTime](awesome-me-webawesome-warelativetime.md) | @awesome.me/webawesome | Lit | 73.1 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Divider.Content](../rhodist-pilot-spark-web/spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Divider.Content has room for content in text. |
| [RatingDisplay.Count](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both are text. Both can appear only sometimes, and have text that can show content. | Only RatingDisplay.Count has room for content in text. |
