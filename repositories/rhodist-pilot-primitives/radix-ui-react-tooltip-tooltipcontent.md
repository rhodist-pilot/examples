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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeTooltip, side. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 85.1 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, @floating-ui/react-dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **File size.** The component is 633 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `tooltip.tsx:588`: Using a spread operator here creates a new object unnecessarily.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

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
