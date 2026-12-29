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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 12 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 5.3 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
    ComboboxPopup: [0.09, 0.71]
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
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both have text. | Only ComboboxPopup has text that can take focus, carry a label and be pressed. Not found in either: what it is for. |
| [SwitchUIView](../rhodist-pilot-spark-ios/spark-switchuiview.md) | Spark | UIKit | 62.2 | Both have text. | Only SwitchUIView can take drag and drop and describe its value in words, and has an image that can show an image or media. Not found in either: what it is for. |
| [Toast](../rhodist-pilot-spark-web/spark-ui-components-toast.md) | @spark-ui/components | React | 74.8 | Both have a heading and text. | Only Toast has a button that can be hidden and react to focus, and has a heading that can show content. Not found in either: what it is for. |
| [Menu.SubmenuTrigger](../rhodist-pilot-spark-web/spark-ui-components-menu-submenutrigger.md) | @spark-ui/components | React | 80.0 | Both have text. | Only Menu.SubmenuTrigger can control another part, react to focus and respond to keys. Not found in either: what it is for. |
| [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md) | docs | Svelte | 57.5 | Both have a heading and text. | Only this one has a separator. Not found in either: what it is for. |
| [CardToggle](docs-cardtoggle.md) | docs | Svelte | 56.9 | Both have a heading and text. | Only this one has a separator. Only CardToggle has a heading that can show content, and has text that can show content. Not found in either: what it is for. |
