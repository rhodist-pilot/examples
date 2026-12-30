---
name: ToastViewport
repository: mui/base-ui
source: toast/viewport/ToastViewport.mjs
framework: React
written or installed: installed
author: MUI Team
score: 77.36
findings:
  - component description
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - semantic elements
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToastViewport

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastViewport
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToastViewport"]{0.8000, 1.0000, 0.8333, 0.4286, 0.8572, 0.6667, 1.0000, 0.8000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 33 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ToastViewport.mjs:25`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ToastViewport.mjs:26`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ToastViewport.mjs:27`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 18.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusGuard"] --> c["ToastViewport"]
  c --> u0["ToastProvider"]
```

**Components built on ToastViewport**

- [ToastProvider](../rhodist-pilot-spark-web/spark-ui-components-toastprovider.md)

## Similarity

```mermaid
quadrantChart
    title ToastViewport
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastProvider: [0.65, 0.52]
    A11yToast: [0.60, 0.17]
    WaScroller: [0.41, 0.50]
    WaCodeHighlighter: [0.40, 0.44]
    A11yAlertDialog: [0.33, 0.20]
    A11yDrawer: [0.33, 0.20]
    Toaster: [0.32, 0.33]
    Accordion.ItemContent: [0.30, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToastProvider](../rhodist-pilot-spark-web/spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both are regions. Both have a region that can react to focus, react to hover, be pressed and announce changes. | Only ToastProvider has a button that can be hidden and react to focus, and has a heading that can show content. |
| [A11yToast](../rhodist-pilot-spark-web/spark-a11ytoast.md) | spark | React | 57.5 | Both are regions. Both have a region that can react to focus, react to hover, be pressed and announce changes. | Only this one has an alert and text. Only A11yToast has a button that can be hidden and react to focus, and has a heading that can show content. |
| [WaScroller](../rhodist-pilot-webawesome/awesome-me-webawesome-wascroller.md) | @awesome.me/webawesome | Lit | 77.3 | Both are regions. Both have a region that can respond to keys, take focus, carry a label and show content. | Only this one has a region that can react to focus, react to hover and be pressed. Only WaScroller has a region that can scroll, and has room for content in a region. |
| [WaCodeHighlighter](../rhodist-pilot-webawesome/awesome-me-webawesome-wacodehighlighter.md) | @awesome.me/webawesome | Lit | 73.8 | Both are regions. Both can appear only sometimes, and have a region that can respond to keys, take focus and carry a label. | Only this one has a region that can react to focus, react to hover and be pressed. Only WaCodeHighlighter has text in a region. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both can announce changes, have a region that can show content, and have text that can take focus and be hidden. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a button that can announce changes. |
| [A11yDrawer](../rhodist-pilot-spark-web/spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both can announce changes, have a region that can show content, and have text that can take focus and be hidden. | Only this one has a region that can react to focus, react to hover and be pressed. Only A11yDrawer has text that can control another part, has a dialog that can show content, and has a button that can announce changes. |
| [Toaster](../wobsoriano-svelte-sonner/svelte-sonner-toaster.md) | svelte-sonner | Svelte | 67.4 | Both are regions. Both can react to focus, and have a region that can announce changes, take focus and carry a label. | Only this one has a region that can react to focus, react to hover and be pressed. Only Toaster has a list that can take drag and drop, and has a list item that can announce changes and take drag and drop. |
| [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both are regions. Both can appear only sometimes, and have a region that can carry a label and show content. | Only this one has a region that can react to focus, react to hover and be pressed. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
