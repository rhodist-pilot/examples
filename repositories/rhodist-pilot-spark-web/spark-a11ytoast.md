---
name: A11yToast
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Toast.tsx
framework: React
written or installed: written
owner: none
score: 57.52
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# A11yToast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yToast
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["A11yToast"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 367.8 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ToastExample"] --> c["A11yToast"]
  p1["ToastProvider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yToast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yToast: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastProvider: [0.70, 0.85]
    ToastViewport: [0.60, 0.83]
    A11yDrawer: [0.48, 0.54]
    A11yAlertDialog: [0.48, 0.54]
    A11yDialog: [0.39, 0.54]
    A11yMenu: [0.37, 0.54]
    DocPageHeader: [0.37, 0.57]
    Toaster: [0.35, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToastProvider](spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both are regions. Both have a region that can react to focus, react to hover, be pressed and announce changes. | Only this one has an alert in a region and a heading in a region. Only ToastProvider has an alert, a heading and a button. |
| [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) | @base-ui/react | React | 77.4 | Both are regions. Both have a region that can react to focus, react to hover, be pressed and announce changes. | Only this one has a button that can be hidden and react to focus, and has a heading that can show content. Only ToastViewport has an alert and text. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both can carry a description, have a region that can show content, have text that can take focus, and have a heading that can show content. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yDrawer has text that can control another part, and has a button that can announce changes and show that it is busy. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both can carry a description, have a region that can show content, have text that can take focus, and have a heading that can show content. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yAlertDialog has text that can control another part, and has a button that can announce changes and show that it is busy. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both can carry a description, have a region that can show content, have text that can take focus, and have a heading that can show content. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yDialog has a text field that can work in a form and be required, and has text that can control another part. |
| [A11yMenu](spark-a11ymenu.md) | spark | React | 59.7 | Both are regions. Both can announce changes and react to focus, and have text that can take focus and be hidden. | Only this one has a region that can react to hover, be pressed and announce changes. Only A11yMenu has a menu checkbox that can be on or off, has a menu radio button that can be on or off, and has a separator that can run in a set direction. |
| [DocPageHeader](../rhodist-pilot-bits-ui/docs-docpageheader.md) | docs | Svelte | 61.6 | Both are regions. Both have a region that can show content, have a button that can react to focus, have a heading that can show content, and have text that can be hidden. | Only this one has a region that can react to focus, react to hover and be pressed. Only DocPageHeader has a link that can open somewhere else and go somewhere, and has a heading in a link. |
| [Toaster](../wobsoriano-svelte-sonner/svelte-sonner-toaster.md) | svelte-sonner | Svelte | 67.4 | Both are regions. Both can react to focus, and have a region that can announce changes, take focus and carry a label. | Only this one has a region that can react to focus, react to hover and be pressed. Only Toaster has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. |
