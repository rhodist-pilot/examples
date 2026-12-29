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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 42.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, limit. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
