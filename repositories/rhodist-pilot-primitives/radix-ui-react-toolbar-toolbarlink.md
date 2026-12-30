---
name: ToolbarLink
repository: rhodist-pilot/primitives
source: packages/react/toolbar/src/toolbar.tsx
framework: React
written or installed: written
owner: none
score: 76.32
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# ToolbarLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToolbarLink"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeToolbar. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    ToolbarLink · bits-ui: [0.45, 0.31]
    RovingFocusGroupItem: [0.42, 0.32]
    NavigationMenuLink: [0.39, 0.43]
    WaLightboxItem: [0.38, 0.51]
    ToolbarButton: [0.38, 0.50]
    SilentUploader: [0.36, 0.44]
    Upload: [0.36, 0.60]
    Upload.Dragger: [0.36, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarLink · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbarlink.md) | bits-ui | Svelte | 64.7 | Both are links. Both can take focus, and have a link that can respond to keys, show content and go somewhere. | Only this one has text that can react to focus, respond to keys and take focus. Only ToolbarLink · bits-ui has a link that can take focus, and has room for content in a link. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a link that can respond to keys, show content and go somewhere. Only RovingFocusGroupItem has room for content in text. Not found in RovingFocusGroupItem: what it is for. |
| [NavigationMenuLink](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both are links. Both can react to focus, and have a link that can respond to keys, show content and go somewhere. | Only this one has text that can react to focus, respond to keys and take focus. Only NavigationMenuLink has a link that can react to focus, react to hover and mark the current item. |
| [WaLightboxItem](../rhodist-pilot-webawesome/awesome-me-webawesome-walightboxitem.md) | @awesome.me/webawesome | Lit | 77.0 | Both are links. Both have a link that can respond to keys, show content and go somewhere, and have text that can show content. | Only this one has text that can react to focus, respond to keys and take focus. Only WaLightboxItem has a link that can open a popup, carry a label and take focus. |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | This one is a link and ToolbarButton is a button. Only this one has a link that can respond to keys and go somewhere, and has a link in text. Only ToolbarButton has a button that can be pressed, and has a button in text. |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both have text that can react to focus, respond to keys and take focus, and have a link that can show content. | This one is a link and SilentUploader is text. Only this one has a link that can respond to keys. Only SilentUploader can take drag and drop, and has a link that can carry a label and open somewhere else. |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both have text that can react to focus, respond to keys and take focus, and have a link that can show content. | This one is a link and Upload is text. Only this one has a link that can respond to keys. Only Upload can take drag and drop, and has a link that can carry a label and open somewhere else. |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both have text that can react to focus, respond to keys and take focus, and have a link that can show content. | This one is a link and Upload.Dragger is text. Only this one has a link that can respond to keys. Only Upload.Dragger can take drag and drop, and has a link that can carry a label and open somewhere else. |
