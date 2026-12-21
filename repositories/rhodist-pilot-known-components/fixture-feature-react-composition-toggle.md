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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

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
