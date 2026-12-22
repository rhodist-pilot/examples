---
name: Slider.Thumb
repository: rhodist-pilot/spark-web
source: packages/components/src/slider/SliderThumb.tsx
framework: React
written or installed: written
owner: none
score: 77.16
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - small dependency tree
  - tree shakability
  - typed inputs
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Slider.Thumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Slider.Thumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Slider.Thumb"]{1.0000, 1.0000, 0.6000, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'className', 'ref', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, ref, children. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: className, ref, children. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseSlider.Thumb"] --> c["Slider.Thumb"]
  p1["SliderThumbContext"] --> c
  c --> u0["A11ySlider"]
```

**Components built on Slider.Thumb**

- [A11ySlider](spark-a11yslider.md)

## Similarity

```mermaid
quadrantChart
    title Slider.Thumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Slider.Thumb: [0.93, 0.50] radius: 8, color: #1a7f37
    Example: [0.25, 0.09]
    AppearExample: [0.23, 0.09]
    Home · playground-react: [0.22, 0.13]
    Home · playground-react: [0.22, 0.13]
    Home · playground-react: [0.22, 0.07]
    AlertDialogAction: [0.20, 0.31]
    AlertDialogCancel: [0.20, 0.32]
    ComboboxTrigger: [0.20, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Example](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) | playground-react | React | 52.7 | Both can be pressed and show content, and have room for content. | Not found in either: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can be pressed and show content, and have room for content. | Only AppearExample can appear only sometimes. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md) | playground-react | React | 54.7 | Both can be pressed and show content, and have room for content. | Only Home · playground-react has a button in text. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) | playground-react | React | 54.7 | Both can be pressed and show content, and have room for content. | Only Home · playground-react has a button in text. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) | playground-react | React | 51.2 | Both can be pressed and show content, and have room for content. | Only Home · playground-react has a button in text. Not found in either: what it is for. |
| [AlertDialogAction](../rhodist-pilot-bits-ui/bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both can be pressed and show content, and have room for content. | Only AlertDialogAction can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-bits-ui/bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both can be pressed and show content, and have room for content. | Only AlertDialogCancel can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |
| [ComboboxTrigger](../rhodist-pilot-bits-ui/bits-ui-comboboxtrigger.md) | bits-ui | Svelte | 66.6 | Both can be pressed and show content, and have room for content. | Only ComboboxTrigger can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |
