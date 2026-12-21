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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 367.8 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
