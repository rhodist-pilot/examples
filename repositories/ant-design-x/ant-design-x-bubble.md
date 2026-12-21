---
name: Bubble
repository: ant-design/x
source: es/bubble/Bubble.js
framework: React
written or installed: installed
owner: none
score: 68.93
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - simple functions
  - typed inputs
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Bubble

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Bubble
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Bubble"]{1.0000, 0.5000, 0.0000, 0.5000, 0.7292, 1.0000, 1.0000, 0.8333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, style, className, styles, classNames, placement, content, contentRender, editable, typing, streaming, variant, shape, header, footer, avatar, extra, footerPlacement, loading, loadingRender, onTyping, onTypingComplete, onEditConfirm, onEditCancel. _Effort: small._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: prefixCls, rootClassName, style, className, styles, classNames, placement, content, contentRender, editable, typing, streaming, variant, shape, header, footer, avatar, extra, footerPlacement, loading, loadingRender, onTyping, onTypingComplete, onEditConfirm, onEditCancel. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 173.7 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 45710 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 25. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Bubble.js:83`: React Hook useMemo has a missing dependency: 'info'
  - `Bubble.js:97`: Expected expression to be used
  - `Bubble.js:97`: React Hook useEffect has missing dependencies: 'onTypingComplete', and 'content'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'prefixCls', 'rootClassName', 'style', 'className', 'content', 'typing', 'onTyping', 'onEditConfirm', 'onEditCancel', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["EditableContent"] --> c["Bubble"]
  p1["Loading"] --> c
  c --> u0["ForwardDividerBubble"]
  c --> u1["ForwardSystemBubble"]
```

**Components built on Bubble**

- [ForwardDividerBubble](ant-design-x-forwarddividerbubble.md)
- [ForwardSystemBubble](ant-design-x-forwardsystembubble.md)

## Similarity

```mermaid
quadrantChart
    title Bubble
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Bubble: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.32, 0.26]
    Accordion: [0.32, 0.39]
    AccordionContent: [0.32, 0.48]
    AccordionDemoTransitions: [0.32, 0.25]
    AccordionItem: [0.32, 0.50]
    AccordionMountAnimationTest: [0.32, 0.55]
    AccordionMultiTest: [0.32, 0.57]
    AccordionSingleForceMountTest: [0.32, 0.55]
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
