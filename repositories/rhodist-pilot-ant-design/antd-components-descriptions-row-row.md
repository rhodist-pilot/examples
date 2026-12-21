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
rhodist version: source-42e1f44fabbe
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, vertical, row, bordered, colon, index, children. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 28.3 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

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
    AvatarFallback: [0.45, 0.49]
    BackgroundColorPreview: [0.45, 0.12]
    BitsConfigDirectionTest: [0.45, 0.46]
    Cell · rc-component/table: [0.45, 0.43]
    Cell · antd: [0.45, 0.54]
    CheckboxIndicator: [0.45, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Descriptions](antd-descriptions.md) | antd | React | 81.7 | Both can appear only sometimes, have text that can show content, and have text in a row and a row. | This one is a row and Descriptions is a table. Only Descriptions has a row group in a table and a row in a row group. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only AccordionDemo has text. Not found in AccordionDemo: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 71.5 | Both can appear only sometimes, and have text that can show content. | This one is a row and AvatarFallback is text. Only this one has text in a row. |
| [BackgroundColorPreview](../rhodist-pilot-spark-web/spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only BackgroundColorPreview has text. Not found in BackgroundColorPreview: what it is for. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, and have text that can show content. | This one is a row and BitsConfigDirectionTest is text. Only this one has text in a row. |
| [Cell · @rc-component/table](../react-component-table/rc-component-table-cell.md) | @rc-component/table | React | 68.0 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only Cell · @rc-component/table has text. Not found in Cell · @rc-component/table: what it is for. |
| [Cell · antd](antd-cell.md) | antd | React | 74.8 | Both can appear only sometimes, and have text that can show content. | Only this one has text in a row and a row. Only Cell · antd has text. Not found in Cell · antd: what it is for. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 83.8 | Both can appear only sometimes, and have text that can show content. | This one is a row and CheckboxIndicator is text. Only this one has text in a row. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
