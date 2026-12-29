---
name: Row
repository: rhodist-pilot/ant-design
source: components/descriptions/Row.tsx
framework: React
written or installed: written
owner: none
score: 72.4
findings:
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Row

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Row
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Row"]{1.0000, 0.7143, 0.2143, 0.8400, 0.5000, 1.0000, 1.0000, 0.0000, 0.2500, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, vertical, row, bordered, colon, index, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 28.3 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Cell"] --> c["Row"]
  c --> u0["Descriptions"]
```

**Components built on Row**

- [Descriptions](antd-descriptions.md)

## Similarity

```mermaid
quadrantChart
    title Row
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Row: [0.93, 0.50] radius: 8, color: #1a7f37
    Descriptions: [0.48, 0.65]
    AccordionDemo: [0.45, 0.20]
    AvatarFallback: [0.45, 0.50]
    BackgroundColorPreview: [0.45, 0.12]
    BitsConfigDirectionTest: [0.45, 0.46]
    Cell · rc-component/table: [0.45, 0.43]
    Cell · antd: [0.45, 0.54]
    CheckboxIndicator: [0.45, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Descriptions](antd-descriptions.md) | antd | React | 81.7 | Both can appear only sometimes, have text that can show content, and have text in a row and a row. | This one is a row and Descriptions is a table. Only Descriptions has a row group in a table and a row in a row group. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only AccordionDemo has text. Not found in AccordionDemo: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both can appear only sometimes, and have text that can show content. | This one is a row and AvatarFallback is text. Only this one has text in a row. |
| [BackgroundColorPreview](../rhodist-pilot-spark-web/spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only BackgroundColorPreview has text. Not found in BackgroundColorPreview: what it is for. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, and have text that can show content. | This one is a row and BitsConfigDirectionTest is text. Only this one has text in a row. |
| [Cell · @rc-component/table](../react-component-table/rc-component-table-cell.md) | @rc-component/table | React | 68.0 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only Cell · @rc-component/table has text. Not found in Cell · @rc-component/table: what it is for. |
| [Cell · antd](antd-cell.md) | antd | React | 74.8 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only Cell · antd has text. Not found in Cell · antd: what it is for. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both can appear only sometimes, and have text that can show content. | This one is a row and CheckboxIndicator is text. Only this one has text in a row. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
