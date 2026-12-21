---
name: ToolbarLink
repository: rhodist-pilot/primitives
source: packages/react/toolbar/src/toolbar.tsx
framework: React
written or installed: written
owner: none
score: 75.48
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToolbarLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToolbarLink"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeToolbar. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.a"] --> c["ToolbarLink"]
  p1["RovingFocusGroup.Item"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ToolbarLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarLink · radix-ui/react-toolbar: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarLink · bits-ui: [0.45, 0.32]
    RovingFocusGroupItem: [0.42, 0.34]
    NavigationMenuLink: [0.39, 0.44]
    WaLightboxItem: [0.38, 0.53]
    ToolbarButton: [0.38, 0.50]
    SilentUploader: [0.36, 0.45]
    Upload: [0.36, 0.62]
    Upload.Dragger: [0.36, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarLink · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbarlink.md) | bits-ui | Svelte | 64.7 | Both are links. Both can take focus, and have a link that can respond to keys, show content and go somewhere. | Only this one has text that can react to focus, respond to keys and take focus. Only ToolbarLink · bits-ui has a link that can take focus, and has room for content in a link. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a link that can respond to keys, show content and go somewhere. Only RovingFocusGroupItem has room for content in text. Not found in RovingFocusGroupItem: what it is for. |
| [NavigationMenuLink](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both are links. Both can react to focus, and have a link that can respond to keys, show content and go somewhere. | Only this one has text that can react to focus, respond to keys and take focus. Only NavigationMenuLink has a link that can react to focus, react to hover and mark the current item. |
| [WaLightboxItem](../rhodist-pilot-webawesome/awesome-me-webawesome-walightboxitem.md) | @awesome.me/webawesome | Lit | 77.0 | Both are links. Both have a link that can respond to keys, show content and go somewhere, and have text that can show content. | Only this one has text that can react to focus, respond to keys and take focus. Only WaLightboxItem has a link that can open a popup, carry a label and take focus. |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can react to focus, respond to keys, take focus and be pressed. | This one is a link and ToolbarButton is a button. Only this one has a link that can respond to keys and go somewhere, and has a link in text. Only ToolbarButton has a button that can be pressed, and has a button in text. |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both have text that can react to focus, respond to keys and take focus, and have a link that can show content. | This one is a link and SilentUploader is text. Only this one has a link that can respond to keys. Only SilentUploader can take drag and drop, and has a link that can carry a label and open somewhere else. |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both have text that can react to focus, respond to keys and take focus, and have a link that can show content. | This one is a link and Upload is text. Only this one has a link that can respond to keys. Only Upload can take drag and drop, and has a link that can carry a label and open somewhere else. |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both have text that can react to focus, respond to keys and take focus, and have a link that can show content. | This one is a link and Upload.Dragger is text. Only this one has a link that can respond to keys. Only Upload.Dragger can take drag and drop, and has a link that can carry a label and open somewhere else. |
