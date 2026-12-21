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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 39558 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: toast. _Effort: small._

#### Code Quality

- **Debug leftovers.** Remove the 4 debug artifacts. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 11 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 395 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
    TooltipTrigger: [0.29, 0.46]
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
| [TooltipTrigger](../rhodist-pilot-primitives/radix-ui-react-tooltip-tooltiptrigger.md) | @radix-ui/react-tooltip | React | 72.3 | Both can carry a description and react to hover, and have a button that can react to focus and show content. | Only this one can respond to keys, has a button that can be hidden, and has a heading that can show content. Not found in this one: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both can be hidden, have a button that can react to focus and be pressed, and have a heading. | Only this one can carry a description, has a button that can be hidden, and has a heading that can show content. Only Home · playground-react can appear elsewhere on the page. Not found in this one: what it is for. |
| [NButton](../rhodist-pilot-naive-ui/naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can respond to keys, have a button that can react to focus and be pressed, and have text that can show content. | Only this one can carry a description and react to hover, and has a button that can be hidden. Only NButton can work in a form, has a button that can be disabled, and has an image in text. Not found in this one: what it is for. |
| [XButton](../rhodist-pilot-naive-ui/naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can respond to keys, have a button that can react to focus and be pressed, and have text that can show content. | Only this one can carry a description and react to hover, and has a button that can be hidden. Only XButton can work in a form, has a button that can be disabled, and has an image in text. Not found in this one: what it is for. |
