---
name: Timeline
repository: rhodist-pilot/ant-design
source: components/timeline/Timeline.tsx
framework: React
written or installed: written
owner: none
score: 68.76
findings:
  - accessibility tests
  - component description
  - deprecation hygiene
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Timeline

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Timeline
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Timeline"]{1.0000, 0.4861, 0.7458, 0.4000, 0.5000, 0.9625, 1.0000, 0.0000, 0.1000, 1.0000, 0.6667, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: pending (slot), pendingDot (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 200.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 477.7 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: pending, pendingDot. Mark each one as deprecated and name its replacement. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, style, rootClassName. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["InternalContext.Provider"] --> c["Timeline"]
  p1["Steps"] --> c
  p2["UnstableContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Timeline
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Timeline: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.03, 0.73]
    Accordion.Item: [0.03, 0.68]
    AccordionItem · base-ui/react: [0.03, 0.73]
    AccordionItem · radix-ui/react-accordion: [0.03, 0.65]
    AccordionRoot: [0.03, 0.70]
    AlertDialog: [0.03, 0.72]
    AlertDialog.Trigger: [0.03, 0.70]
    App: [0.03, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in this one: what it is for. Not found in Accordion: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in this one: what it is for. Not found in Accordion.Item: what it is for and what it is made of. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 82.3 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @base-ui/react: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @radix-ui/react-accordion: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in this one: what it is for. Not found in AccordionRoot: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-spark-web/spark-ui-components-alertdialog.md) | @spark-ui/components | React | 82.2 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
| [AlertDialog.Trigger](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-trigger.md) | @spark-ui/components | React | 80.5 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog.Trigger: what it is for and what it is made of. |
| [App](../vercel-next-js/next-app.md) | next | React | 59.1 | Both can show content. | Not found in this one: what it is for. Not found in App: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
