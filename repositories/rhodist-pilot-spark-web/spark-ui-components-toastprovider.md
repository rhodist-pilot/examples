---
name: ToastProvider
repository: rhodist-pilot/spark-web
source: packages/components/src/toast/index.tsx
framework: React
written or installed: written
owner: none
score: 78.62
findings:
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - pluralization
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToastProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ToastProvider"]{1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 0.8000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 42142 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5539 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, limit. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseToast.Portal"] --> c["ToastProvider"]
  p1["BaseToast.Provider"] --> c
  p2["BaseToast.Viewport"] --> c
  p3["Toast"] --> c
  p4["ToastList"] --> c
  c --> u0["A11yToast"]
```

**Components built on ToastProvider**

- [A11yToast](spark-a11ytoast.md)

## Similarity

```mermaid
quadrantChart
    title ToastProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yToast: [0.70, 0.15]
    ToastViewport: [0.65, 0.48]
    Toast: [0.44, 0.44]
    A11yAlertDialog: [0.41, 0.18]
    A11yDrawer: [0.40, 0.18]
    Toaster: [0.36, 0.31]
    DocPageHeader: [0.34, 0.22]
    A11yDialog: [0.34, 0.18]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yToast](spark-a11ytoast.md) | spark | React | 57.5 | Both are regions. Both have a region that can react to focus, react to hover, be pressed and announce changes. | Only this one has an alert, a heading and a button. Only A11yToast has an alert in a region and a heading in a region. |
| [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) | @base-ui/react | React | 77.4 | Both are regions. Both have a region that can react to focus, react to hover, be pressed and announce changes. | Only this one has a button that can be hidden and react to focus, and has a heading that can show content. |
| [Toast](spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both can carry a description, have a button that can be hidden and react to focus, and have a heading that can show content. | Only this one can appear elsewhere on the page, and has a region that can react to focus and announce changes. Not found in Toast: what it is for. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both can carry a description, have a region that can show content, have text that can take focus, and have a heading that can show content. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yAlertDialog has text that can control another part, and has a button that can announce changes and show that it is busy. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both can carry a description, have a region that can show content, have text that can take focus, and have a heading that can show content. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yDrawer has text that can control another part, and has a button that can announce changes and show that it is busy. |
| [Toaster](../wobsoriano-svelte-sonner/svelte-sonner-toaster.md) | svelte-sonner | Svelte | 67.4 | Both are regions. Both can react to focus, and have a region that can announce changes, take focus and carry a label. | Only this one has a region that can react to focus, react to hover and be pressed. Only Toaster has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. |
| [DocPageHeader](../rhodist-pilot-bits-ui/docs-docpageheader.md) | docs | Svelte | 61.6 | Both are regions. Both have a region that can show content, have a button that can react to focus, have a heading that can show content, and have text that can be hidden. | Only this one has a region that can react to focus, react to hover and be pressed. Only DocPageHeader has a link that can open somewhere else and go somewhere, and has a heading in a link. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both can carry a description, have a region that can show content, have text that can take focus, and have a heading that can show content. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yDialog has a text field that can work in a form and be required, and has text that can control another part. |
