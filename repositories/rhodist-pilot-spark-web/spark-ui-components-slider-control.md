---
name: Slider.Control
repository: rhodist-pilot/spark-web
source: packages/components/src/slider/SliderControl.tsx
framework: React
written or installed: written
owner: none
score: 72.4
findings:
  - component description
  - composed content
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
rhodist version: source-253f0ffe9790
---

# Slider.Control

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Slider.Control
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Slider.Control"]{1.0000, 0.6000, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: className, ref. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: className, ref. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseSlider.Control"] --> c["Slider.Control"]
  c --> u0["A11ySlider"]
```

**Components built on Slider.Control**

- [A11ySlider](spark-a11yslider.md)

## Similarity

```mermaid
quadrantChart
    title Slider.Control
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Slider.Control: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.19, 0.63]
    AlertDialog.Cancel: [0.19, 0.63]
    AlertDialogAction: [0.19, 0.52]
    AlertDialogCancel: [0.19, 0.52]
    AlertDialogTest: [0.19, 0.56]
    Banner: [0.19, 0.35]
    BaseAction: [0.19, 0.58]
    Button: [0.19, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can be pressed and show content. | Not found in this one: what it is for. |
| [AlertDialogTest](../rhodist-pilot-bits-ui/tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both can be pressed and show content. | Only AlertDialogTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both can be pressed and show content. | Not found in either: what it is for. |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both can be pressed and show content. | Only BaseAction has room for content in a button. Not found in this one: what it is for. |
| [Button](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both can be pressed and show content. | Not found in this one: what it is for. |
