---
name: TooltipContent
repository: rhodist-pilot/primitives
source: packages/react/tooltip/src/tooltip.tsx
framework: React
written or installed: written
owner: none
score: 76.03
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - focus management
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TooltipContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TooltipContent"]{0.8788, 1.0000, 0.8750, 0.2619, 0.7692, 0.5000, 0.8658, 1.0000, 1.0000, 0.3333, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeTooltip, side. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 85.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/react-dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **File size.** The component is 633 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `tooltip.tsx:588`: Using a spread operator here creates a new object unnecessarily.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer"] --> c["TooltipContent"]
  p1["PopperPrimitive.Content"] --> c
  p2["Presence"] --> c
  p3["Slottable"] --> c
  p4["TooltipContentHoverable"] --> c
  p5["TooltipContentImpl"] --> c
  p6["VisuallyHiddenPrimitive.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipContent: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemo: [0.31, 0.13]
    AvatarFallback: [0.31, 0.44]
    BackgroundColorPreview: [0.31, 0.06]
    BitsConfigDirectionTest: [0.31, 0.40]
    Cell · rc-component/table: [0.31, 0.37]
    Cell · antd: [0.31, 0.48]
    CheckboxIndicator: [0.31, 0.65]
    Combobox: [0.31, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in either: what it is for. |
| [AvatarFallback](radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in this one: what it is for. |
| [BackgroundColorPreview](../rhodist-pilot-spark-web/spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in either: what it is for. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in this one: what it is for. |
| [Cell · @rc-component/table](../react-component-table/rc-component-table-cell.md) | @rc-component/table | React | 68.0 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in either: what it is for. |
| [Cell · antd](../rhodist-pilot-ant-design/antd-cell.md) | antd | React | 74.8 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in either: what it is for. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in this one: what it is for. |
| [Combobox](../rhodist-pilot-bits-ui/docs-combobox.md) | docs | Svelte | 57.7 | Both can appear only sometimes, and have text that can show content. | Only this one has a tooltip that can show content. Not found in either: what it is for. |
