---
name: RawOptionList
repository: react-component/cascader
source: es/OptionList/List.js
framework: React
written or installed: installed
author: afc163@gmail.com
score: 64.11
findings:
  - component description
  - composed content
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - style overrides
  - tree shakability
very similar components: none
component version: 1.26.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RawOptionList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RawOptionList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RawOptionList"]{1.0000, 0.8222, 0.0000, 0.5952, 0.7500, 1.0000, 0.0000, 0.1667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: lockOptions, prefixCls, multiple, searchValue, toggleOpen, notFoundContent, direction, open, disabled. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 35.6 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 20126 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 30. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `List.js:1`: '\_extends' is a function.
  - `List.js:115`: React Hook useMemo has a missing dependency: 'filteredOptions'
  - `List.js:115`: React Hook useMemo has unnecessary dependency: lockOptions
  - `List.js:115`: React Hook useMemo has unnecessary dependency: open
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Column"] --> c["RawOptionList"]
  c --> u0["RefOptionList"]
```

**Components built on RawOptionList**

- [RefOptionList](rc-component-cascader-refoptionlist.md)

## Similarity

```mermaid
quadrantChart
    title RawOptionList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RawOptionList: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.32, 0.34]
    Accordion: [0.32, 0.47]
    AccordionContent: [0.32, 0.56]
    AccordionDemoTransitions: [0.32, 0.33]
    AccordionItem: [0.32, 0.58]
    AccordionMountAnimationTest: [0.32, 0.63]
    AccordionMultiTest: [0.32, 0.65]
    AccordionSingleForceMountTest: [0.32, 0.63]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
