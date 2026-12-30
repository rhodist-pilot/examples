---
name: Toggle
repository: rhodist-pilot/known-components
source: feature-react-composition/src/Toggle/Toggle.tsx
framework: React
written or installed: written
owner: none
score: 76.83
findings:
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - null tolerance
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
very similar components: none
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Toggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toggle"]{1.0000, 1.0000, 0.8125, 0.6429, 0.0000, 0.9286, 1.0000, 1.0000, 0.8000, 0.6000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Toggle"]
  p1["ToggleInput"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toggle: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonNestedSlottable: [0.58, 0.03]
    SelectValueLabelPersistTest: [0.57, 0.41]
    ThemeSwitcher: [0.52, 0.29]
    AppearExample: [0.51, 0.10]
    AlertDialogAction: [0.50, 0.31]
    AlertDialogCancel: [0.50, 0.33]
    ComboboxTrigger: [0.50, 0.33]
    PromoBanner: [0.48, 0.18]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 38.8 | Both have a button that can show content and be pressed, and have text that can show content. | Only this one can appear only sometimes, and has room for content in a button and room for content in text. Not found in this one: what it is for. |
| [SelectValueLabelPersistTest](../rhodist-pilot-bits-ui/tests-selectvaluelabelpersisttest.md) | tests | Svelte | 71.7 | Both can appear only sometimes, have a button that can show content and be pressed, and have text that can show content. | Only this one has room for content in a button, room for content in text and a button. Only SelectValueLabelPersistTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
| [ThemeSwitcher](../rhodist-pilot-bits-ui/docs-themeswitcher.md) | docs | Svelte | 64.1 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has text that can show content, and has room for content in a button and room for content in text. Not found in either: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has text that can show content, and has room for content in a button and room for content in text. Only AppearExample has room for content. Not found in either: what it is for. |
| [AlertDialogAction](../rhodist-pilot-bits-ui/bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both can appear only sometimes, have a button that can show content and be pressed, and have room for content in a button. | Only this one has text that can show content, and has room for content in text. Only AlertDialogAction has room for content. Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-bits-ui/bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, have a button that can show content and be pressed, and have room for content in a button. | Only this one has text that can show content, and has room for content in text. Only AlertDialogCancel has room for content. Not found in this one: what it is for. |
| [ComboboxTrigger](../rhodist-pilot-bits-ui/bits-ui-comboboxtrigger.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, have a button that can show content and be pressed, and have room for content in a button. | Only this one has text that can show content, and has room for content in text. Only ComboboxTrigger has room for content. Not found in this one: what it is for. |
| [PromoBanner](../rhodist-pilot-acme-storefront/acme-storefront-promobanner.md) | @acme/storefront | Vue | 57.9 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button that can show content, and has room for content in a button and room for content in text. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
