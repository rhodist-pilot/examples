---
name: Input
repository: react-component/select
source: es/SelectInput/Input.js
framework: React
written or installed: installed
owner: none
score: 75.58
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Input"]{1.0000, 1.0000, 0.7750, 0.0879, 0.5238, 0.7875, 1.0000, 0.3846, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id, readOnly, value, onChange, onKeyDown, onFocus, onBlur, placeholder, className, style, maxLength. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Input"] --> u0["SingleContent"]
```

**Components built on Input**

- [SingleContent](rc-component-select-singlecontent.md)

## Similarity

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMountAnimationTest: [0.21, 0.44]
    AccordionMultiTest: [0.21, 0.46]
    AccordionSingleForceMountTest: [0.21, 0.44]
    AccordionSingleTest: [0.21, 0.46]
    AlertDialog: [0.21, 0.29]
    AppDevOverlayErrorBoundary: [0.21, 0.29]
    Bubble: [0.21, 0.39]
    CalendarDemo: [0.21, 0.14]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionSingleForceMountTest: what it is for and what it is made of. |
| [AccordionSingleTest](../rhodist-pilot-bits-ui/tests-accordionsingletest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionSingleTest: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-bits-ui/docs-alertdialog.md) | docs | Svelte | 62.9 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
| [AppDevOverlayErrorBoundary](../vercel-next-js/next-appdevoverlayerrorboundary.md) | next | React | 63.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AppDevOverlayErrorBoundary: what it is for and what it is made of. |
| [Bubble](../ant-design-x/ant-design-x-bubble.md) | @ant-design/x | React | 68.9 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in Bubble: what it is for and what it is made of. |
| [CalendarDemo](../rhodist-pilot-bits-ui/docs-calendardemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in CalendarDemo: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
