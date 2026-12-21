---
name: TreeSelect
repository: rhodist-pilot/ant-design
source: components/tree-select/index.tsx
framework: React
written or installed: written
owner: none
score: 80.47
findings:
  - component description
  - deprecation hygiene
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TreeSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TreeSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeSelect"]{1.0000, 0.6440, 0.7649, 0.8769, 0.5000, 0.7483, 1.0000, 0.2381, 1.0000, 0.9630, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 32 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 174807 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 780.8 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/tree, @rc-component/form. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 24782 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 42 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: suffixIcon (slot), dropdownRender (slot), popupRender (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 27. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 441 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, suffix, suffixIcon, size, disabled, placement, popupClassName, dropdownClassName, dropdownRender, popupRender, dropdownStyle, onDropdownVisibleChange, onOpenChange, bordered, treeLine, status, switcherIcon, rootClassName, dropdownMatchSelectWidth, popupMatchSelectWidth, showArrow, variant, prefixCls, style, className, treeCheckable, multiple, listHeight, listItemHeight, notFoundContent, getPopupContainer, treeIcon, transitionName, choiceTransitionName, treeExpandAction, builtinPlacements, allowClear, tagRender, maxCount, showCheckedStrategy, treeCheckStrictly. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: showArrow. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["RcTreeSelect"] --> c["TreeSelect"]
```

## Similarity

```mermaid
quadrantChart
    title TreeSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.06, 0.37]
    Accordion: [0.06, 0.53]
    Accordion.Item: [0.06, 0.48]
    AccordionDemoCustomItem: [0.06, 0.10]
    AccordionItem · base-ui/react: [0.06, 0.50]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.45]
    AccordionRoot: [0.06, 0.50]
    Affix: [0.06, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 80.4 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
