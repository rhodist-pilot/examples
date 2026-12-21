---
name: TabPanel
repository: rhodist-pilot/acme-design-system
source: src/Tabs/Tabs.tsx
framework: React
written or installed: written
owner: none
score: 62.14
findings:
  - border tokens
  - color tokens
  - component description
  - edge case coverage
  - element access
  - few hardcoded values
  - input documentation
  - labels from page
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - usage examples
  - usage guidance
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabPanel"]{0.7500, 0.7021, 0.8000, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 0.7778, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Token resolution safety.** 10 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TabPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsContent · radix-ui/react-tabs: [0.58, 0.79]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.58, 0.60]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.58, 0.60]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.58, 0.54]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.58, 0.54]
    TabsContent · bits-ui: [0.56, 0.63]
    TabPane: [0.56, 0.71]
    Tabs.Content: [0.53, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both have a tab panel that can show content and carry a label, and have room for content in a tab panel. | Only TabsContent · @radix-ui/react-tabs has a tab panel that can take focus and be hidden. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one has a tab panel that can show content, and has room for content in a tab panel. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one has a tab panel that can show content, and has room for content in a tab panel. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one has a tab panel that can show content, and has room for content in a tab panel. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only this one has a tab panel that can show content, and has room for content in a tab panel. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both have a tab panel that can show content and carry a label, and have room for content in a tab panel. | Only TabsContent · bits-ui has a tab panel that can take focus and be hidden, and has room for content. |
| [TabPane](../react-component-tabs/rc-component-tabs-tabpane.md) | @rc-component/tabs | React | 74.5 | Both are tab panels. Both have a tab panel that can show content and carry a label, and have room for content in a tab panel. | Only this one can appear only sometimes. Only TabPane has a tab panel that can take focus and be hidden. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can show content and carry a label. | Only this one has room for content in a tab panel. Only Tabs.Content has a tab panel that can take focus and be hidden. |
