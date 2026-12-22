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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, content, disabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 2.5 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
