---
name: Transfer.Search
repository: rhodist-pilot/ant-design
source: components/transfer/search.tsx
framework: React
written or installed: written
owner: none
score: 77.41
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Transfer.Search

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Transfer.Search
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Transfer.Search"]{1.0000, 1.0000, 0.6071, 0.2143, 0.9077, 0.5000, 0.9167, 1.0000, 0.5000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, placeholder, onChange, handleClear, value, disabled. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 114143 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 467.5 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 16883 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: handleClear (event). _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Input"] --> c["Transfer.Search"]
```

## Similarity

```mermaid
quadrantChart
    title Transfer.Search
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Transfer.Search: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.03, 0.58]
    Accordion.Item: [0.03, 0.53]
    AccordionItem · base-ui/react: [0.03, 0.55]
    AccordionItem · radix-ui/react-accordion: [0.03, 0.50]
    AccordionRoot: [0.03, 0.55]
    AlertDialog: [0.03, 0.58]
    AlertDialog.Trigger: [0.03, 0.55]
    App: [0.03, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in this one: what it is for. Not found in Accordion: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in this one: what it is for. Not found in Accordion.Item: what it is for and what it is made of. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 80.4 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @base-ui/react: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @radix-ui/react-accordion: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in this one: what it is for. Not found in AccordionRoot: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-spark-web/spark-ui-components-alertdialog.md) | @spark-ui/components | React | 82.2 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
| [AlertDialog.Trigger](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-trigger.md) | @spark-ui/components | React | 80.5 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog.Trigger: what it is for and what it is made of. |
| [App](../vercel-next-js/next-app.md) | next | React | 59.1 | Both can show content. | Not found in this one: what it is for. Not found in App: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
