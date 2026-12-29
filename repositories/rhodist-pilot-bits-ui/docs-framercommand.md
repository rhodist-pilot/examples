---
name: FramerCommand
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/examples/command/framer/framer-command.svelte
framework: Svelte
written or installed: written
owner: none
score: 59.28
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - form integration
  - pluralization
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

# FramerCommand

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FramerCommand
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FramerCommand"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 4 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Command.Group"] --> c["FramerCommand"]
  p1["Command.GroupHeading"] --> c
  p2["Command.GroupItems"] --> c
  p3["Command.Input"] --> c
  p4["Command.Item"] --> c
  p5["Command.List"] --> c
  p6["Command.Root"] --> c
  p7["Command.Viewport"] --> c
  p8["SearchIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FramerCommand
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FramerCommand: [0.93, 0.50] radius: 8, color: #1a7f37
    NzEmpty: [0.29, 0.69]
    ComponentsOverview: [0.27, 0.38]
    SparkUserAvatar: [0.26, 0.67]
    NzEmbedEmpty: [0.26, 0.63]
    NzListEmpty: [0.26, 0.63]
    NzList: [0.25, 0.71]
    Avatar: [0.24, 0.81]
    SparkCompanyAvatar: [0.24, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzEmpty](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzempty.md) | ng-zorro-antd | Angular | 71.0 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a radio button that can be on or off, has a text field that can show a hint, and has a radio button in text. Not found in either: what it is for. |
| [ComponentsOverview](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-componentsoverview.md) | ng-zorro-antd | Angular | 52.3 | Both can appear only sometimes, have a text field that can show a hint, and have an image that can show an image or media and carry a label. | Only this one has a radio button that can be on or off, has text that can show content, and has a radio button in text. Only ComponentsOverview can go somewhere, has a heading that can show content, and has a text field that can change a value. Not found in this one: what it is for. |
| [SparkUserAvatar](../rhodist-pilot-spark-ios/sparkcomponentavatar-sparkuseravatar.md) | SparkComponentAvatar | SwiftUI | 69.5 | Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button. | Only this one has a radio button that can be on or off, has text that can show content, and has an image that can carry a label. Only SparkUserAvatar has a button that can be pressed. Not found in this one: what it is for. |
| [NzEmbedEmpty](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzembedempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a radio button that can be on or off, has a text field that can show a hint, and has a radio button in text. Only NzEmbedEmpty can appear elsewhere on the page. Not found in either: what it is for. |
| [NzListEmpty](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a radio button that can be on or off, has a text field that can show a hint, and has a radio button in text. Only NzListEmpty can appear elsewhere on the page. Not found in either: what it is for. |
| [NzList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlist.md) | ng-zorro-antd | Angular | 71.6 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a radio button that can be on or off, has a text field that can show a hint, and has a radio button in text. Only NzList can appear elsewhere on the page, and has room for content. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-spark-ios/sparkcomponentavatar-avatar.md) | SparkComponentAvatar | SwiftUI | 77.7 | Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button. | Only this one has a radio button that can be on or off, has text that can show content, and has an image that can carry a label. Only Avatar has a button that can be pressed. Not found in this one: what it is for. |
| [SparkCompanyAvatar](../rhodist-pilot-spark-ios/sparkcomponentavatar-sparkcompanyavatar.md) | SparkComponentAvatar | SwiftUI | 69.3 | Both can show a hint and appear only sometimes, have an image that can show an image or media, and have a button. | Only this one has a radio button that can be on or off, has text that can show content, and has an image that can carry a label. Only SparkCompanyAvatar has a button that can be pressed. Not found in this one: what it is for. |
