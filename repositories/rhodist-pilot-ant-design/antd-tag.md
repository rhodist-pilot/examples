---
name: Tag
repository: rhodist-pilot/ant-design
source: components/tag/index.tsx
framework: React
written or installed: written
owner: none
score: 79.2
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - simple functions
  - validated urls
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Tag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tag"]{0.7500, 1.0000, 0.7000, 0.7390, 0.8000, 0.5000, 0.7625, 1.0000, 1.0000, 0.1765, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 103772 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 455.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 16996 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: closeIcon (slot), icon (slot). _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, color, variant, closeIcon, onClose, style, icon, bordered, href, target, disabled, classNames, styles, children. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 29. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["PresetCmp"] --> c["Tag"]
  p1["StatusCmp"] --> c
  p2["Wave"] --> c
  c --> u0["ThemeEditor"]
```

**Components built on Tag**

- [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title Tag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tag: [0.93, 0.50] radius: 8, color: #1a7f37
    SortButton: [0.41, 0.18]
    Cell: [0.38, 0.25]
    Ellipsis: [0.38, 0.16]
    NPerformantEllipsis: [0.38, 0.35]
    TreeNodeSwitcher: [0.37, 0.29]
    Checkbox: [0.35, 0.53]
    Code: [0.35, 0.31]
    Dropdown.Value: [0.35, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SortButton](../rhodist-pilot-naive-ui/naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both are text. Both can appear only sometimes, and have text that can be disabled, be pressed and show content. | Only this one has text that can go somewhere and open somewhere else, and has room for content in text. Only SortButton has text that can carry a label and be hidden, and has an icon in text. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both are text. Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only Cell can appear elsewhere on the page, has text that can react to hover, and has room for content. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both are text. Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only Ellipsis can appear elsewhere on the page, has text that can react to hover, and has room for content. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both are text. Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only NPerformantEllipsis can appear elsewhere on the page, has text that can react to hover, and has room for content. |
| [TreeNodeSwitcher](../rhodist-pilot-naive-ui/naive-ui-treenodeswitcher.md) | naive-ui | Vue | 66.5 | Both are text. Both can appear only sometimes, and have text that can be disabled, be pressed and show content. | Only this one has text that can go somewhere and open somewhere else, and has room for content in text. Only TreeNodeSwitcher has text that can carry a label and be hidden, and has an image that can carry a label. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can go somewhere, open somewhere else and be disabled. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can go somewhere, open somewhere else and be disabled. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can go somewhere, open somewhere else and be disabled. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
