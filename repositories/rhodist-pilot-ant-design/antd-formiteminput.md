---
name: FormItemInput
repository: rhodist-pilot/ant-design
source: components/form/FormItemInput.tsx
framework: React
written or installed: written
owner: none
score: 74.01
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FormItemInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormItemInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FormItemInput"]{1.0000, 0.5000, 0.2143, 0.9200, 0.5000, 0.8000, 1.0000, 1.0000, 0.2857, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: labelCol, wrapperCol, extra, status, help, fieldId, label. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: extra (slot), help (slot), label (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 96.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 423.5 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `FormItemInput.tsx:69`: Empty fallbacks in spreads are unnecessary

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Col"] --> c["FormItemInput"]
  p1["ErrorList"] --> c
  p2["FormContext.Provider"] --> c
  p3["FormItemPrefixContext.Provider"] --> c
  c --> u0["ItemHolder"]
```

**Components built on FormItemInput**

- [ItemHolder](antd-itemholder.md)

## Similarity

```mermaid
quadrantChart
    title FormItemInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormItemInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.30]
    AccordionContent: [0.36, 0.40]
    AccordionItem: [0.36, 0.41]
    AlertDialogContent: [0.36, 0.33]
    AlertDialogOverlay: [0.36, 0.49]
    AnchorAdapter: [0.36, 0.47]
    AnimatedNavigationItem: [0.36, 0.52]
    AnimatedNavigationItemLayout: [0.36, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogContent](../rhodist-pilot-bits-ui/bits-ui-alertdialogcontent.md) | bits-ui | Svelte | 63.6 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogOverlay](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnchorAdapter](../rhodist-pilot-naive-ui/naive-ui-anchoradapter.md) | naive-ui | Vue | 72.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItem](../compose-material3/material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](../compose-material3/material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
