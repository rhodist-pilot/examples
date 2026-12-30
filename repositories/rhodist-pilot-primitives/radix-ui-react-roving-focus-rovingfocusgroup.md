---
name: RovingFocusGroup
repository: rhodist-pilot/primitives
source: packages/react/roving-focus/src/roving-focus-group.tsx
framework: React
written or installed: written
owner: none
score: 55.23
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RovingFocusGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RovingFocusGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RovingFocusGroup"]{1.0000, 0.8571, 0.1667, 0.0000, 0.5000, 0.8481, 1.0000, 0.1111, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: currentTabStopId, defaultCurrentTabStopId, onCurrentTabStopIdChange, onEntryFocus, preventScrollOnEntryFocus, \_\_scopeRovingFocusGroup. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 11 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 307 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["RovingFocusGroup"]
  p1["RovingFocusGroupImpl"] --> c
  c --> u0["Menubar"]
  c --> u1["MenuContent"]
  c --> u2["MenuSubContent"]
  c --> u3["OneTimePasswordField"]
  c --> u4["RadioGroup"]
  c --> u5["TabsList"]
  c --> u6["ToggleGroup"]
  c --> u7["Toolbar"]
```

**Components built on RovingFocusGroup**

- [Menubar](radix-ui-react-menubar-menubar.md)
- [MenuContent](radix-ui-react-menu-menucontent.md)
- [MenuSubContent](radix-ui-react-menu-menusubcontent.md)
- [OneTimePasswordField](radix-ui-react-one-time-password-field-onetimepasswordfield.md)
- [RadioGroup](radix-ui-react-radio-group-radiogroup.md)
- [TabsList](radix-ui-react-tabs-tabslist.md)
- [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md)
- [Toolbar](radix-ui-react-toolbar-toolbar.md)

## Similarity

```mermaid
quadrantChart
    title RovingFocusGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RovingFocusGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    Menubar: [0.22, 0.89]
    Button: [0.22, 0.37]
    Page: [0.22, 0.39]
    ToggleGroup: [0.21, 0.85]
    ToolbarToggleGroup: [0.21, 0.79]
    NzTextEdit: [0.20, 0.74]
    RovingFocusGroupItem: [0.19, 0.67]
    ToolbarButton: [0.19, 0.85]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menubar](radix-ui-react-menubar-menubar.md) | @radix-ui/react-menubar | React | 78.4 | Both can react to focus, take focus, be pressed and show content. | Not found in this one: what it is for. |
| [Button](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both can react to focus, be pressed and show content. | Only this one can take focus. Not found in this one: what it is for. |
| [Page](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md) | @repo/ssr-testing | React | 48.9 | Both can react to focus, be pressed and show content. | Only this one can take focus. Not found in either: what it is for. |
| [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both can react to focus, take focus, be pressed and show content. | Only ToggleGroup can appear only sometimes. Not found in this one: what it is for. |
| [ToolbarToggleGroup](radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both can react to focus, take focus, be pressed and show content. | Only ToolbarToggleGroup can appear only sometimes. Not found in this one: what it is for. |
| [NzTextEdit](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextedit.md) | ng-zorro-antd | Angular | 69.7 | Both can react to focus and be pressed. | Only this one can take focus and show content. Only NzTextEdit can appear only sometimes. Not found in this one: what it is for. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, take focus, be pressed and show content. | Only RovingFocusGroupItem can appear only sometimes, has text that can respond to keys, and has room for content in text. Not found in either: what it is for. |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both can react to focus, take focus, be pressed and show content. | Only ToolbarButton can appear only sometimes, has text that can respond to keys, and has a button in text. Not found in this one: what it is for. |
