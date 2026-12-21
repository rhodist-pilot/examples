---
name: TabsDemo
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/tabs-demo.svelte
framework: Svelte
written or installed: written
owner: none
score: 57.54
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabsDemo

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["TabsDemo"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 12 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 5.3 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Airplane"] --> c["TabsDemo"]
  p1["Tabs.Content"] --> c
  p2["Tabs.List"] --> c
  p3["Tabs.Root"] --> c
  p4["Tabs.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabsDemo
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    Error: [0.11, 0.58]
    ExpandedFullScreenSearchBar: [0.10, 0.91]
    ComboboxPopup: [0.09, 0.69]
    SwitchUIView: [0.09, 0.58]
    Toast: [0.09, 0.79]
    Menu.SubmenuTrigger: [0.09, 0.87]
    AvatarDemoLinkPreview: [0.08, 0.50]
    CardToggle: [0.08, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Error](../vercel-next-js/next-error.md) | next | React | 62.3 | Both have a heading. | Only Error can work in a form and appear only sometimes, and has a heading that can show content. Not found in either: what it is for. |
| [ExpandedFullScreenSearchBar](../compose-material3/material3-expandedfullscreensearchbar.md) | material3 | Jetpack Compose | 81.9 | Both have a separator. | Only ExpandedFullScreenSearchBar can react to focus and appear elsewhere on the page, and has room for content. Not found in either: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 69.2 | Both have text. | Only ComboboxPopup has text that can take focus, carry a label and be pressed. Not found in either: what it is for. |
| [SwitchUIView](../rhodist-pilot-spark-ios/spark-switchuiview.md) | Spark | UIKit | 62.2 | Both have text. | Only SwitchUIView can take drag and drop and describe its value in words, and has an image that can show an image or media. Not found in either: what it is for. |
| [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both have a heading and text. | Only Toast has a button that can be hidden and react to focus, and has a heading that can show content. Not found in either: what it is for. |
| [Menu.SubmenuTrigger](../rhodist-pilot-spark-web/spark-ui-components-menu-submenutrigger.md) | @spark-ui/components | React | 80.0 | Both have text. | Only Menu.SubmenuTrigger can control another part, react to focus and respond to keys. Not found in either: what it is for. |
| [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md) | docs | Svelte | 57.5 | Both have a heading and text. | Only this one has a separator. Not found in either: what it is for. |
| [CardToggle](docs-cardtoggle.md) | docs | Svelte | 56.9 | Both have a heading and text. | Only this one has a separator. Only CardToggle has a heading that can show content, and has text that can show content. Not found in either: what it is for. |
