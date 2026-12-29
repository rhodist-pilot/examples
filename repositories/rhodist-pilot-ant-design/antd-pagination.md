---
name: Pagination
repository: rhodist-pilot/ant-design
source: components/pagination/Pagination.tsx
framework: React
written or installed: written
owner: none
score: 67.35
findings:
  - accessibility tests
  - component description
  - composed content
  - deprecation hygiene
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Pagination

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pagination
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Pagination"]{1.0000, 0.4400, 0.7014, 0.5400, 0.5000, 0.8167, 1.0000, 0.0000, 0.0833, 0.7500, 0.6667, 1.0000}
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
- **Optional inputs left out.** The component uses 15 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 212.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 672.2 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: selectComponentClass. Mark each one as deprecated and name its replacement. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: role, rootClassName, selectComponentClass, prefixCls, selectPrefixCls, className, style, locale. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Pagination.tsx:250`: Missing `href` attribute for the `a` element.
  - `Pagination.tsx:263`: Missing `href` attribute for the `a` element.

### Impact

```mermaid
flowchart LR
  p0["BorderedStyle"] --> c["Pagination"]
  p1["RcPagination"] --> c
  c --> u0["InternalTable"]
  c --> u1["List"]
  c --> u2["ListBody"]
```

**Components built on Pagination**

- [InternalTable](antd-internaltable.md)
- [List](antd-list.md)
- [ListBody](antd-listbody.md)

## Similarity

```mermaid
quadrantChart
    title Pagination
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pagination: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.32, 0.29]
    Accordion: [0.32, 0.41]
    AccordionContent: [0.32, 0.51]
    AccordionDemoTransitions: [0.32, 0.28]
    AccordionItem: [0.32, 0.52]
    AccordionMountAnimationTest: [0.32, 0.58]
    AccordionMultiTest: [0.32, 0.60]
    AccordionSingleForceMountTest: [0.32, 0.58]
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

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
