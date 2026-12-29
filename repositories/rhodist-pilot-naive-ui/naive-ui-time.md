---
name: Time
repository: rhodist-pilot/naive-ui
source: src/time/src/Time.ts
framework: Vue
written or installed: written
author: 07akioni
score: 70.08
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Time

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Time
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Time"]{1.0000, 0.8571, 0.2143, 0.0000, 0.5000, 0.9625, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: time, type, to, unix, format, text, timeZone. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 162.5 KB of code from outside its repository, mostly from date-fns, date-fns-tz. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: time, type, to. Add a type to each one. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Time
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Time: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.71, 0.54]
    BitsConfigDirectionTest: [0.71, 0.50]
    CheckboxIndicator: [0.71, 0.75]
    RadioIndicator: [0.71, 0.75]
    WaFormatDate: [0.71, 0.54]
    WaRelativeTime: [0.71, 0.55]
    Divider.Content: [0.67, 0.67]
    RatingDisplay.Count: [0.67, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [RadioIndicator](../mui-base-ui/base-ui-react-radioindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [WaFormatDate](../rhodist-pilot-webawesome/awesome-me-webawesome-waformatdate.md) | @awesome.me/webawesome | Lit | 72.6 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [WaRelativeTime](../rhodist-pilot-webawesome/awesome-me-webawesome-warelativetime.md) | @awesome.me/webawesome | Lit | 73.1 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Divider.Content](../rhodist-pilot-spark-web/spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Divider.Content has room for content in text. |
| [RatingDisplay.Count](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both are text. Both can appear only sometimes, and have text that can show content. | Only RatingDisplay.Count has room for content in text. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
