---
name: GradientColorSlider
repository: rhodist-pilot/ant-design
source: components/color-picker/components/ColorSlider.tsx
framework: React
written or installed: written
owner: none
score: 57.58
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# GradientColorSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title GradientColorSlider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["GradientColorSlider"]{1.0000, 0.6095, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.0909, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onChange, onChangeComplete, range, className, activeIndex, onActive, type, onDragStart, onDragChange, onKeyDelete, prefixCls, colors, color. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 132469 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 507.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @rc-component/slider. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20362 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `ColorSlider.tsx:84`: React Hook useMemo has missing dependencies: 'onInternalDragStart', and 'onInternalDragChange'
  - `ColorSlider.tsx:124`: React Hook useMemo has a missing dependency: 'handleRender'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Slider"] --> c["GradientColorSlider"]
  p1["SliderInternalContext.Provider"] --> c
  p2["UnstableContext.Provider"] --> c
  c --> u0["GradientColorBar"]
  c --> u1["SingleColorSlider"]
```

**Components built on GradientColorSlider**

- [GradientColorBar](antd-gradientcolorbar.md)
- [SingleColorSlider](antd-singlecolorslider.md)

## Similarity

```mermaid
quadrantChart
    title GradientColorSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    GradientColorSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.06, 0.75]
    Accordion: [0.06, 0.91]
    Accordion.Item: [0.06, 0.86]
    AccordionDemoCustomItem: [0.06, 0.48]
    AccordionItem · base-ui/react: [0.06, 0.88]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.83]
    AccordionRoot: [0.06, 0.88]
    Affix: [0.06, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 80.4 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
