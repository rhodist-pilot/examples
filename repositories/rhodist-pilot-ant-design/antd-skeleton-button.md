---
name: Skeleton.Button
repository: rhodist-pilot/ant-design
source: components/skeleton/Button.tsx
framework: React
written or installed: written
owner: none
score: 77.2
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Skeleton.Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Skeleton.Button
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Skeleton.Button"]{1.0000, 0.6833, 0.2429, 0.8800, 0.5000, 1.0000, 1.0000, 0.3000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: block, prefixCls, className, rootClassName, style, shape, active, classNames, styles. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 71.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 307.9 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Element"] --> c["Skeleton.Button"]
```

## Similarity

```mermaid
quadrantChart
    title Skeleton.Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Skeleton.Button: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoCustomItem: [0.17, 0.16]
    Skeleton.Avatar: [0.17, 0.49]
    Skeleton.Input: [0.17, 0.49]
    TooltipDemoGroup: [0.17, 0.20]
    AccordionDemoTransitions: [0.15, 0.12]
    CalendarDemoPresets: [0.15, 0.12]
    SliderDemoCustomSteps: [0.15, 0.13]
    SliderDemoThumbLabels: [0.15, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content, and have text. | Not found in either: what it is for. |
| [Skeleton.Avatar](antd-skeleton-avatar.md) | antd | React | 76.7 | Both can show content, and have text. | Not found in either: what it is for. |
| [Skeleton.Input](antd-skeleton-input.md) | antd | React | 76.6 | Both can show content, and have text. | Not found in either: what it is for. |
| [TooltipDemoGroup](../rhodist-pilot-bits-ui/docs-tooltipdemogroup.md) | docs | Svelte | 59.0 | Both can show content, and have text. | Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can show content, and have text. | Only AccordionDemoTransitions can appear only sometimes. Not found in either: what it is for. |
| [CalendarDemoPresets](../rhodist-pilot-bits-ui/docs-calendardemopresets.md) | docs | Svelte | 54.1 | Both can show content, and have text. | Only CalendarDemoPresets can appear only sometimes. Not found in either: what it is for. |
| [SliderDemoCustomSteps](../rhodist-pilot-bits-ui/docs-sliderdemocustomsteps.md) | docs | Svelte | 54.9 | Both can show content, and have text. | Only SliderDemoCustomSteps can appear only sometimes. Not found in either: what it is for. |
| [SliderDemoThumbLabels](../rhodist-pilot-bits-ui/docs-sliderdemothumblabels.md) | docs | Svelte | 54.9 | Both can show content, and have text. | Only SliderDemoThumbLabels can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
