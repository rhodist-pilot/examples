---
name: ListItem
repository: rhodist-pilot/naive-ui
source: src/list/src/ListItem.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 71.47
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ListItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["ListItem"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 100.5 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 23.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ListItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTimelineItem: [0.56, 0.49]
    NavigationMenuItem: [0.38, 0.45]
    AccordionMountAnimationTest: [0.32, 0.51]
    AccordionMultiTest: [0.32, 0.53]
    AccordionSingleForceMountTest: [0.32, 0.51]
    AccordionSingleTest: [0.32, 0.53]
    AlertDialog: [0.32, 0.36]
    AppDevOverlayErrorBoundary: [0.32, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTimelineItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimelineitem.md) | ng-zorro-antd | Angular | 71.1 | Both are list items. Both can appear only sometimes and show content, and have room for content in a list item and a list item. | — |
| [NavigationMenuItem](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both can appear only sometimes and show content, and have room for content in a list item and a list item. | Only NavigationMenuItem has a list item that can show content, and has room for content. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in AccordionMultiTest: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in AccordionSingleForceMountTest: what it is for and what it is made of. |
| [AccordionSingleTest](../rhodist-pilot-bits-ui/tests-accordionsingletest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in AccordionSingleTest: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-bits-ui/docs-alertdialog.md) | docs | Svelte | 62.9 | Both can appear only sometimes and show content. | Not found in AlertDialog: what it is for and what it is made of. |
| [AppDevOverlayErrorBoundary](../vercel-next-js/next-appdevoverlayerrorboundary.md) | next | React | 63.1 | Both can appear only sometimes and show content. | Not found in AppDevOverlayErrorBoundary: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
