---
name: A11yAccordion
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Accordion.tsx
framework: React
written or installed: written
owner: none
score: 59.71
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# A11yAccordion

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yAccordion
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yAccordion"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 130.0 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Accordion"] --> c["A11yAccordion"]
  p1["Accordion.Item"] --> c
  p2["Accordion.ItemContent"] --> c
  p3["Accordion.ItemHeader"] --> c
  p4["Accordion.ItemTrigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yAccordion
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yAccordion: [0.93, 0.50] radius: 8, color: #1a7f37
    WaAccordionItem: [0.58, 0.79]
    A11yCollapsible: [0.47, 0.50]
    Accordion.ItemTrigger: [0.40, 0.83]
    WaDetails: [0.38, 0.81]
    A11yAlertDialog: [0.37, 0.50]
    A11yDrawer: [0.37, 0.50]
    A11yPopover: [0.36, 0.50]
    Accordion.ItemContent: [0.35, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaAccordionItem](../rhodist-pilot-webawesome/awesome-me-webawesome-waaccordionitem.md) | @awesome.me/webawesome | Lit | 77.2 | Both are regions. Both have a region that can carry a label and show content, and have a button that can control another part and open and close. | Only this one has a heading that can show content, and has an icon in a heading. Only WaAccordionItem has a button that can respond to keys, take focus and be disabled. |
| [A11yCollapsible](spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a region that can carry a label, and has an icon in a heading and a button in a heading. Only A11yCollapsible has a button that can announce changes, show that it is busy and be disabled. |
| [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both have a button that can control another part, open and close, show content and be pressed. | This one is a region and Accordion.ItemTrigger is a button. Only this one has a region that can carry a label and show content, and has a heading that can show content. Only Accordion.ItemTrigger has text and an icon. |
| [WaDetails](../rhodist-pilot-webawesome/awesome-me-webawesome-wadetails.md) | @awesome.me/webawesome | Lit | 78.1 | Both have a region that can carry a label and show content, and have a button that can control another part and open and close. | This one is a region and WaDetails is a group. Only this one has a heading that can show content, and has an icon in a heading and a button in a heading. Only WaDetails has a button that can respond to keys, take focus and be disabled. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both can control another part, have a region that can show content, have a heading that can show content, and have a button that can show content. | Only this one has a button that can control another part and open and close, and has an icon in a heading. Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a button that can announce changes. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both can control another part, have a region that can show content, have a heading that can show content, and have a button that can show content. | Only this one has a button that can control another part and open and close, and has an icon in a heading. Only A11yDrawer has text that can control another part, has a dialog that can show content, and has a button that can announce changes. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a region that can show content, have a button that can show content and be pressed, and have text that can show content. | Only this one has a button that can control another part and open and close, and has an icon in a heading. Only A11yPopover has a button that can announce changes, show that it is busy and be disabled. |
| [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both are regions. Both can appear only sometimes, and have a region that can carry a label and show content. | Only this one has a button that can control another part and open and close, and has a heading that can show content. |
