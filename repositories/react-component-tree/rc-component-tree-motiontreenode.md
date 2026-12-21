---
name: MotionTreeNode
repository: react-component/tree
source: es/MotionTreeNode.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 64.95
findings:
  - component description
  - controlled uncontrolled support
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - tree shakability
very similar components: none
component version: 1.5.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MotionTreeNode

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MotionTreeNode
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MotionTreeNode"]{1.0000, 0.6250, 0.0159, 0.5952, 1.0000, 1.0000, 0.0000, 0.0157, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 31 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: active, motion, motionNodes, onMotionStart, onMotionEnd, motionType, treeNodeRequiredProps, eventKey, prefixCls, className, style, id, treeId, expanded, selected, checked, loaded, loading, halfChecked, title, dragOver, dragOverGapTop, dragOverGapBottom, pos, isStart, isEnd, onMouseMove, isLeaf, checkable, selectable, disabled, disableCheckbox, icon, switcherIcon, children. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 67.5 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 36 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `MotionTreeNode.js:1`: '\_extends' is a function.
  - `MotionTreeNode.js:33`: React Hook useLayoutEffect has missing dependencies: 'targetVisible', and 'visible'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["MotionTreeNode"]
  p1["TreeNode"] --> c
  c --> u0["NodeList"]
```

**Components built on MotionTreeNode**

- [NodeList](rc-component-tree-nodelist.md)

## Similarity

```mermaid
quadrantChart
    title MotionTreeNode
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MotionTreeNode: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.32, 0.33]
    Accordion: [0.32, 0.45]
    AccordionContent: [0.32, 0.55]
    AccordionDemoTransitions: [0.32, 0.32]
    AccordionItem: [0.32, 0.56]
    AccordionMountAnimationTest: [0.32, 0.62]
    AccordionMultiTest: [0.32, 0.64]
    AccordionSingleForceMountTest: [0.32, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRadioGroup](../rhodist-pilot-spark-web/spark-a11yradiogroup.md) | spark | React | 54.6 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Accordion: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionContent: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoTransitions: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionItem: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
