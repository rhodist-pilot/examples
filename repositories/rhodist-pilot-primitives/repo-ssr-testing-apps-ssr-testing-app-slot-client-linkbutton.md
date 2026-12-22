---
name: LinkButton
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/slot/client.tsx
framework: React
written or installed: written
owner: none
score: 58.2
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# LinkButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["LinkButton"]{1.0000, 0.2400, 1.0000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (4 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["LinkButton"]
  p1["Link"] --> c
  c --> u0["Page"]
```

**Components built on LinkButton**

- [Page](repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md)

## Similarity

```mermaid
quadrantChart
    title LinkButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.06, 0.90]
    Accordion.Item: [0.06, 0.85]
    AccordionItem · base-ui/react: [0.06, 0.90]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.82]
    AccordionRoot: [0.06, 0.87]
    AlertDialog: [0.06, 0.90]
    AlertDialog.Trigger: [0.06, 0.87]
    App: [0.06, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in this one: what it is for. Not found in Accordion: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in this one: what it is for. Not found in Accordion.Item: what it is for and what it is made of. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 82.3 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @base-ui/react: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in this one: what it is for. Not found in AccordionItem · @radix-ui/react-accordion: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in this one: what it is for. Not found in AccordionRoot: what it is for and what it is made of. |
| [AlertDialog](../rhodist-pilot-spark-web/spark-ui-components-alertdialog.md) | @spark-ui/components | React | 82.2 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog: what it is for and what it is made of. |
| [AlertDialog.Trigger](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-trigger.md) | @spark-ui/components | React | 80.5 | Both can show content. | Not found in this one: what it is for. Not found in AlertDialog.Trigger: what it is for and what it is made of. |
| [App](../vercel-next-js/next-app.md) | next | React | 59.1 | Both can show content. | Not found in this one: what it is for. Not found in App: what it is for and what it is made of. |
