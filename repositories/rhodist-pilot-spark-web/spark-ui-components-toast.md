---
name: Toast
repository: rhodist-pilot/spark-web
source: packages/components/src/toast/Toast.tsx
framework: React
written or installed: written
owner: none
score: 74.81
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - no debug output
  - simple functions
  - small dependency tree
  - small files
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Toast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toast
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Toast"]{1.0000, 0.7500, 0.5625, 0.7000, 0.1667, 0.5861, 0.8819, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 39.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: toast. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Debug leftovers.** The component contains 4 debugging statements left over from development. Remove it. _Effort: small._
- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 11 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 395 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AlertFill"] --> c["Toast"]
  p1["BaseToast.Close"] --> c
  p2["BaseToast.Description"] --> c
  p3["BaseToast.Root"] --> c
  p4["BaseToast.Title"] --> c
  p5["Close"] --> c
  p6["Icon"] --> c
  p7["InfoFill"] --> c
  p8["ValidFill"] --> c
  p9["WarningFill"] --> c
  c --> u0["ToastProvider"]
```

**Components built on Toast**

- [ToastProvider](spark-ui-components-toastprovider.md)

## Similarity

```mermaid
quadrantChart
    title Toast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toast: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastProvider: [0.44, 0.56]
    A11yToast: [0.34, 0.21]
    Home · playground-react: [0.29, 0.13]
    Home · playground-react: [0.29, 0.09]
    TooltipTrigger: [0.29, 0.48]
    Home · playground-react: [0.28, 0.03]
    NButton: [0.28, 0.43]
    XButton: [0.28, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToastProvider](spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both can carry a description, have a button that can be hidden and react to focus, and have a heading that can show content. | Only ToastProvider can appear elsewhere on the page, and has a region that can react to focus and announce changes. Not found in this one: what it is for. |
| [A11yToast](spark-a11ytoast.md) | spark | React | 57.5 | Both can carry a description, have a button that can be hidden and react to focus, and have a heading that can show content. | Only this one has a heading, a button and text. Only A11yToast can appear elsewhere on the page, and has a region that can react to focus and announce changes. Not found in this one: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed, and have a heading. | Only this one can carry a description, has a button that can be hidden, and has a heading that can show content. Only Home · playground-react can appear elsewhere on the page. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | playground-react | React | 50.5 | Both have a button that can react to focus, show content and be pressed, and have text that can show content. | Only this one can carry a description, has a button that can be hidden, and has a heading that can show content. Only Home · playground-react can appear elsewhere on the page, and has a link that can be disabled and go somewhere. Not found in either: what it is for. |
| [TooltipTrigger](../rhodist-pilot-primitives/radix-ui-react-tooltip-tooltiptrigger.md) | @radix-ui/react-tooltip | React | 73.7 | Both can carry a description and react to hover, and have a button that can react to focus and show content. | Only this one can respond to keys, has a button that can be hidden, and has a heading that can show content. Not found in this one: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both can be hidden, have a button that can react to focus and be pressed, and have a heading. | Only this one can carry a description, has a button that can be hidden, and has a heading that can show content. Only Home · playground-react can appear elsewhere on the page. Not found in this one: what it is for. |
| [NButton](../rhodist-pilot-naive-ui/naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can respond to keys, have a button that can react to focus and be pressed, and have text that can show content. | Only this one can carry a description and react to hover, and has a button that can be hidden. Only NButton can work in a form, has a button that can be disabled, and has an image in text. Not found in this one: what it is for. |
| [XButton](../rhodist-pilot-naive-ui/naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can respond to keys, have a button that can react to focus and be pressed, and have text that can show content. | Only this one can carry a description and react to hover, and has a button that can be hidden. Only XButton can work in a form, has a button that can be disabled, and has an image in text. Not found in this one: what it is for. |
