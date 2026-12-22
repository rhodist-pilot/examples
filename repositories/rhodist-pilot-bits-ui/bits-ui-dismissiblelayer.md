---
name: DismissibleLayer
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/utilities/dismissible-layer/dismissible-layer.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.85
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DismissibleLayer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DismissibleLayer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DismissibleLayer"]{1.0000, 0.8333, 0.2857, 0.0000, 0.7857, 0.9167, 1.0000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, ref. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 55.2 KB of code from outside its repository, most of it from runed, svelte-toolbelt, esm-env. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["DismissibleLayer"] --> u0["AlertDialogContent"]
  c --> u1["DialogContent"]
  c --> u2["NavigationMenuContentImpl"]
  c --> u3["PopperLayerInner"]
```

**Components built on DismissibleLayer**

- [AlertDialogContent](bits-ui-alertdialogcontent.md)
- [DialogContent](bits-ui-dialogcontent.md)
- [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md)
- [PopperLayerInner](bits-ui-popperlayerinner.md)

## Similarity

```mermaid
quadrantChart
    title DismissibleLayer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DismissibleLayer: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.09, 0.54]
    Accordion: [0.09, 0.37]
    AccordionContent: [0.09, 0.47]
    AccordionItem: [0.09, 0.48]
    Affix · antd: [0.09, 0.66]
    Affix · naive-ui: [0.09, 0.43]
    Ai: [0.09, 0.79]
    AlertDescription: [0.09, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both have room for content. | Only A can show content. Not found in either: what it is for. |
| [Accordion](bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both have room for content. | Only Accordion can appear only sometimes and show content. Not found in either: what it is for. |
| [AccordionContent](bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both have room for content. | Only AccordionContent can appear only sometimes and show content. Not found in either: what it is for. |
| [AccordionItem](bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both have room for content. | Only AccordionItem can appear only sometimes and show content. Not found in either: what it is for. |
| [Affix · antd](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both have room for content. | Only Affix · antd can be hidden, appear only sometimes and show content. Not found in either: what it is for. |
| [Affix · naive-ui](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both have room for content. | Only Affix · naive-ui can show content. Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both have room for content. | Only Ai can show content. Not found in either: what it is for. |
| [AlertDescription](docs-alertdescription.md) | docs | Svelte | 55.4 | Both have room for content. | Only AlertDescription can show content. Not found in either: what it is for. |
