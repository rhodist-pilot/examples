---
name: Input
repository: rhodist-pilot/ant-design
source: components/input/Input.tsx
framework: React
written or installed: written
owner: none
score: 86.18
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Input"]{1.0000, 1.0000, 0.6967, 0.7292, 0.9385, 0.5000, 0.9500, 1.0000, 0.2222, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 14 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 113.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 464.9 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 16.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: addonBefore (slot), addonAfter (slot). Rename them to match. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: rootClassName, prefixCls, onBlur, onFocus, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RcInput"] --> c["Input"]
  c --> u0["ColorHexInput"]
  c --> u1["FilterSearch"]
  c --> u2["Input.Password"]
  c --> u3["Input.Search"]
  c --> u4["OTPInput"]
  c --> u5["Transfer.Search"]
```

**Components built on Input**

- [ColorHexInput](antd-colorhexinput.md)
- [FilterSearch](antd-filtersearch.md)
- [Input.Password](antd-input-password.md)
- [Input.Search](antd-input-search.md)
- [OTPInput](antd-otpinput.md)
- [Transfer.Search](antd-transfer-search.md)

## Similarity

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.03, 0.44]
    Accordion.Item: [0.03, 0.39]
    AccordionItem · base-ui/react: [0.03, 0.44]
    AccordionItem · radix-ui/react-accordion: [0.03, 0.35]
    AccordionRoot: [0.03, 0.41]
    AlertDialog: [0.03, 0.43]
    AlertDialog.Trigger: [0.03, 0.41]
    App: [0.03, 0.05]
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
