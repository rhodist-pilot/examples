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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 113309 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 464.9 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 16775 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: addonBefore (slot), addonAfter (slot). _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: rootClassName, size, disabled, status, addonBefore, addonAfter, bordered, variant, classNames, styles, prefixCls, onBlur, onFocus, suffix, allowClear, className, style, onChange. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    AccordionItem · base-ui/react: [0.03, 0.40]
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
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 80.4 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @base-ui/react: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @radix-ui/react-accordion: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in this one: what it is for. Not found in AccordionRoot: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-spark-web/spark-ui-components-alertdialog.md) | @spark-ui/components | React | 82.2 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
| [AlertDialog.Trigger](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-trigger.md) | @spark-ui/components | React | 80.5 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog.Trigger: what it is for and what it is made of. |
| [App](../vercel-next-js/next-app.md) | next | React | 59.1 | Both can show content. | Not found in this one: what it is for. Not found in App: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
