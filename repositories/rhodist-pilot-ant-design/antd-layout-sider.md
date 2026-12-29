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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, collapsible, collapsed, defaultCollapsed, reverseArrow, onCollapse, zeroWidthTriggerStyle, trigger, width, collapsedWidth, breakpoint, theme, onBreakpoint, classNames, styles, className, children, style. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 324.3 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 73.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: trigger (slot). Rename them to match. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
