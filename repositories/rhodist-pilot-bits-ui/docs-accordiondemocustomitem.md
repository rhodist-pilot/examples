---
name: AccordionDemoCustomItem
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/accordion-demo-custom-item.svelte
framework: Svelte
written or installed: written
owner: none
score: 56.65
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AccordionDemoCustomItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionDemoCustomItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AccordionDemoCustomItem"]{1.0000, 0.6000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, content, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 2.5 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Accordion.Content"] --> c["AccordionDemoCustomItem"]
  p1["Accordion.Header"] --> c
  p2["Accordion.Item"] --> c
  p3["Accordion.Trigger"] --> c
  p4["CaretDown"] --> c
  c --> u0["AccordionDemoCustom"]
```

**Components built on AccordionDemoCustomItem**

- [AccordionDemoCustom](docs-accordiondemocustom.md)

## Similarity

```mermaid
quadrantChart
    title AccordionDemoCustomItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionDemoCustomItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Skeleton.Avatar: [0.17, 0.83]
    Skeleton.Button: [0.17, 0.84]
    Skeleton.Input: [0.17, 0.83]
    TooltipDemoGroup: [0.17, 0.54]
    AccordionDemoTransitions: [0.15, 0.46]
    CalendarDemoPresets: [0.15, 0.46]
    SliderDemoCustomSteps: [0.15, 0.47]
    SliderDemoThumbLabels: [0.15, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Skeleton.Avatar](../rhodist-pilot-ant-design/antd-skeleton-avatar.md) | antd | React | 76.7 | Both can show content, and have text. | Not found in either: what it is for. |
| [Skeleton.Button](../rhodist-pilot-ant-design/antd-skeleton-button.md) | antd | React | 77.2 | Both can show content, and have text. | Not found in either: what it is for. |
| [Skeleton.Input](../rhodist-pilot-ant-design/antd-skeleton-input.md) | antd | React | 76.6 | Both can show content, and have text. | Not found in either: what it is for. |
| [TooltipDemoGroup](docs-tooltipdemogroup.md) | docs | Svelte | 59.0 | Both can show content, and have text. | Not found in either: what it is for. |
| [AccordionDemoTransitions](docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can show content, and have text. | Only AccordionDemoTransitions can appear only sometimes. Not found in either: what it is for. |
| [CalendarDemoPresets](docs-calendardemopresets.md) | docs | Svelte | 54.1 | Both can show content, and have text. | Only CalendarDemoPresets can appear only sometimes. Not found in either: what it is for. |
| [SliderDemoCustomSteps](docs-sliderdemocustomsteps.md) | docs | Svelte | 54.9 | Both can show content, and have text. | Only SliderDemoCustomSteps can appear only sometimes. Not found in either: what it is for. |
| [SliderDemoThumbLabels](docs-sliderdemothumblabels.md) | docs | Svelte | 54.9 | Both can show content, and have text. | Only SliderDemoThumbLabels can appear only sometimes. Not found in either: what it is for. |
