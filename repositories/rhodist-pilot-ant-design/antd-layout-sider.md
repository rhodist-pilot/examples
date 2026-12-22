---
name: Layout.Sider
repository: rhodist-pilot/ant-design
source: components/layout/Sider.tsx
framework: React
written or installed: written
owner: none
score: 69.57
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Layout.Sider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Layout.Sider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Layout.Sider"]{0.3333, 1.0000, 0.7786, 0.2143, 0.8462, 0.5000, 0.7417, 1.0000, 0.5000, 0.6111, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, collapsible, collapsed, defaultCollapsed, reverseArrow, onCollapse, zeroWidthTriggerStyle, trigger, width, collapsedWidth, breakpoint, theme, onBreakpoint, classNames, styles, className, children, style. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 324.3 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 73554 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12703 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: trigger (slot). _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BarsOutlined"] --> c["Layout.Sider"]
  p1["SiderContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Layout.Sider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Layout.Sider: [0.93, 0.50] radius: 8, color: #1a7f37
    FieldLabel: [0.38, 0.70]
    FormLabel: [0.38, 0.54]
    Label: [0.38, 0.62]
    NzSelectItem: [0.35, 0.47]
    LayoutSider: [0.34, 0.52]
    NzCascaderOption: [0.27, 0.54]
    SidebarNav: [0.27, 0.35]
    ContextMenuTrigger: [0.26, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 81.8 | Both have text that can be pressed and show content. | This one is a complementary and FieldLabel is text. Only this one can appear only sometimes, and has room for content in a complementary and text in a complementary. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both have text that can be pressed and show content. | This one is a complementary and FormLabel is text. Only this one can appear only sometimes, and has room for content in a complementary and text in a complementary. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 76.9 | Both have text that can be pressed and show content. | This one is a complementary and Label is text. Only this one can appear only sometimes, and has room for content in a complementary and text in a complementary. |
| [NzSelectItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselectitem.md) | ng-zorro-antd | Angular | 67.6 | Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has room for content in a complementary. Only NzSelectItem can carry a label. Not found in NzSelectItem: what it is for. |
| [LayoutSider](../rhodist-pilot-naive-ui/naive-ui-layoutsider.md) | naive-ui | Vue | 70.6 | Both are complementaries. Both have text that can be pressed and show content, and have room for content in a complementary and a complementary. | Only LayoutSider can scroll, and has text that can be disabled and carry a label. |
| [NzCascaderOption](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) | ng-zorro-antd | Angular | 72.3 | Both can appear only sometimes and show content, and have text that can be pressed. | Only this one has room for content in a complementary. Only NzCascaderOption can carry a label. Not found in NzCascaderOption: what it is for. |
| [SidebarNav](../rhodist-pilot-bits-ui/docs-sidebarnav.md) | docs | Svelte | 60.7 | Both are complementaries. Both can appear only sometimes, have text that can show content, and have a complementary. | Only this one has text that can be pressed, and has room for content in a complementary and text in a complementary. Only SidebarNav has a link that can open somewhere else and go somewhere, and has a heading in a navigation. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can appear only sometimes, and have text that can be pressed and show content. | Only this one has room for content in a complementary, text in a complementary and a complementary. Only ContextMenuTrigger has text that can react to hover. Not found in ContextMenuTrigger: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
