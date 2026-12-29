---
name: Button
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/ui/button/button.svelte
framework: Svelte
written or installed: written
owner: none
score: 69.71
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - BaseAction
  - Button · @fixture/feature-react-composition
  - Button · playground-vue
  - ExtendedFloatingActionButton
  - ExternalOverlayTrigger
  - IconButton
  - LargeFloatingActionButton
  - SaveButton
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Button"]{1.0000, 1.0000, 0.7000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: class, variant, size, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Bundle size.** The component's code is 212.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 26.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 219.0 KB of code from outside its repository, mostly from tailwind-variants, tailwind-merge, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Button"] --> u0["CommandGridDemo"]
```

**Components built on Button**

- [CommandGridDemo](docs-commandgriddemo.md)

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · docs: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAction: [0.81, 0.62]
    Button · playground-vue: [0.81, 0.42]
    Button · fixture/feature-react-composition: [0.81, 0.57]
    ExtendedFloatingActionButton: [0.81, 0.84]
    ExternalOverlayTrigger: [0.81, 0.51]
    IconButton: [0.81, 0.72]
    LargeFloatingActionButton: [0.81, 0.77]
    SaveButton: [0.81, 0.49]
```

The most similar is BaseAction. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [Button · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExtendedFloatingActionButton](../rhodist-pilot-spark-android/spark-extendedfloatingactionbutton.md) | spark | Jetpack Compose | 89.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) | @repo/storybook | React | 70.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [IconButton](../compose-material3/material3-iconbutton.md) | material3 | Jetpack Compose | 83.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [LargeFloatingActionButton](../compose-material3/material3-largefloatingactionbutton.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
| [SaveButton](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-savebutton.md) | @fixture/feature-rendered-by-tag | Vue | 69.1 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | — |
