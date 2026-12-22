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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: block, prefixCls, className, rootClassName, style, shape, active, classNames, styles. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 70996 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 307.9 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11971 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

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
