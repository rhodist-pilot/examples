---
name: RadioRoot
repository: mui/base-ui
source: radio/root/RadioRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 78.7
findings:
  - component description
  - composed content
  - few runtime dependencies
  - form integration
  - import hygiene
  - semantic elements
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RadioRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["RadioRoot"]{0.9464, 1.0000, 1.0000, 0.0000, 0.8572, 0.6667, 1.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 34. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 41510 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeItem"] --> c["RadioRoot"]
  p1["RadioRootContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RadioRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupItemBubbleInput: [0.66, 0.41]
    RadioBubbleInput: [0.66, 0.31]
    RadioGroupItem: [0.54, 0.36]
    RadioGroupOption: [0.54, 0.51]
    SegmentedControl.Item: [0.53, 0.53]
    RadioTrigger: [0.49, 0.33]
    BodyRadio: [0.48, 0.21]
    Radio: [0.48, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroupItemBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitembubbleinput.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can be hidden, be required, hold a value and work in a form. | Only this one has a radio button that can be read-only, carry a label and respond to keys. Not found in RadioGroupItemBubbleInput: what it is made of. |
| [RadioBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiobubbleinput.md) | @radix-ui/react-radio-group | React | 67.1 | Both are radio buttons. Both have a radio button that can be hidden, be required, hold a value and work in a form. | Only this one has a radio button that can be read-only, carry a label and respond to keys. Not found in RadioBubbleInput: what it is made of. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both are radio buttons. Both have a radio button that can respond to keys, react to focus, show content and take focus. | Only this one has a radio button that can be read-only, be hidden and be required. Only RadioGroupItem has room for content in a radio button and room for content. |
| [RadioGroupOption](../rhodist-pilot-headlessui/headlessui-vue-radiogroupoption.md) | @headlessui/vue | Vue | 79.1 | Both are radio buttons. Both have a radio button that can carry a label, react to focus, show content and take focus. | Only this one has a radio button that can be read-only, be hidden and be required. Only RadioGroupOption has a radio button that can carry a description. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can show content, take focus, be pressed and be disabled. | Only this one has a radio button that can be read-only, be hidden and be required. Only SegmentedControl.Item has text that can show content, and has text in a radio button. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can hold a value, show content, be pressed and be disabled. | Only this one has a radio button that can be read-only, be hidden and be required. |
| [BodyRadio](../rhodist-pilot-naive-ui/naive-ui-bodyradio.md) | naive-ui | Vue | 61.4 | Both are radio buttons. Both have a radio button that can hold a value, react to focus, work in a form and be disabled. | Only this one has a radio button that can be read-only, be hidden and be required. Only BodyRadio has a radio button in text and room for content in text. |
| [Radio](../rhodist-pilot-naive-ui/naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both are radio buttons. Both have a radio button that can hold a value, react to focus, work in a form and be disabled. | Only this one has a radio button that can be read-only, be hidden and be required. Only Radio has a radio button in text and room for content in text. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
