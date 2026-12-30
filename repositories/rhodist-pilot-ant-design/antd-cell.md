---
name: Cell
repository: rhodist-pilot/ant-design
source: components/descriptions/Cell.tsx
framework: React
written or installed: written
owner: none
score: 74.85
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Cell

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Cell
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Cell"]{1.0000, 0.5143, 0.2143, 0.8400, 0.5000, 0.9750, 1.0000, 1.0000, 0.0909, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: itemPrefixCls, span, className, component, style, labelStyle, contentStyle, classNames, styles, bordered, label, content, colon, type. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 28.3 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot), content (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Cell"] --> u0["Row"]
```

**Components built on Cell**

- [Row](antd-components-descriptions-row-row.md)

## Similarity

```mermaid
quadrantChart
    title Cell
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Cell · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemo: [0.55, 0.15]
    AvatarFallback: [0.55, 0.46]
    BackgroundColorPreview: [0.55, 0.08]
    BitsConfigDirectionTest: [0.55, 0.42]
    Cell · rc-component/table: [0.55, 0.39]
    CheckboxIndicator: [0.55, 0.67]
    Combobox: [0.55, 0.21]
    CommandRerenderTest: [0.55, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [BackgroundColorPreview](../rhodist-pilot-spark-web/spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Cell · @rc-component/table](../react-component-table/rc-component-table-cell.md) | @rc-component/table | React | 68.0 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Combobox](../rhodist-pilot-bits-ui/docs-combobox.md) | docs | Svelte | 57.7 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [CommandRerenderTest](../rhodist-pilot-bits-ui/tests-commandrerendertest.md) | tests | Svelte | 66.8 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
