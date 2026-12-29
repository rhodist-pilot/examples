---
name: NzMention
repository: rhodist-pilot/ng-zorro-antd
source: components/mention/mention.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 71.73
findings:
  - accessibility tests
  - button name
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - focus management
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzMention

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzMention
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzMention"]{0.7143, 1.0000, 0.8987, 0.0000, 0.6000, 0.5952, 0.8164, 1.0000, 0.8000, 0.6000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzValueWith, nzPrefix, nzLoading, nzNotFoundContent, nzPlacement, nzSuggestions, nzStatus, nzVariant, nzAllowClear, nzClearIcon, onNzOnSelect, onNzOnSearchChange, onNzOnClear. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 147.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 181.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 13 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 481 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzLoading, nzAllowClear. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-embed-empty"] --> c["NzMention"]
  p1["nz-form-item-feedback-icon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzMention
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzMention: [0.93, 0.50] radius: 8, color: #1a7f37
    NzOptionContainer: [0.24, 0.41]
    App: [0.23, 0.16]
    NzList: [0.23, 0.50]
    CloseIconButton: [0.23, 0.56]
    DisplayModeToggle: [0.23, 0.73]
    IconPickerItem: [0.22, 0.35]
    NzTransferList: [0.22, 0.49]
    NzEmbedEmpty: [0.22, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a menu that can take focus, and has a menu item that can take focus and show content. Only NzOptionContainer can react to hover, and has an image and an icon. Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) | playground-react | React | 51.4 | Both can take focus, have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one can appear elsewhere on the page, has a menu item that can show content, and has text that can show content. Only App has a search field that can show a hint, has a button that can carry a label, and has a search field in a form. Not found in this one: what it is for. |
| [NzList](ng-zorro-antd-nzlist.md) | ng-zorro-antd | Angular | 71.6 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a menu that can take focus, and has a menu item that can take focus and be pressed. Only NzList has an image and an icon. Not found in either: what it is for. |
| [CloseIconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one has a menu that can take focus, and has a menu item that can take focus and be pressed. Only CloseIconButton has an image in a button and a button. Not found in this one: what it is for. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one has a menu that can take focus, and has a menu item that can take focus and be pressed. Only DisplayModeToggle has an image in a button and a button. Not found in this one: what it is for. |
| [IconPickerItem](../rhodist-pilot-spark-android/spark-catalog-iconpickeritem.md) | spark-catalog | Jetpack Compose | 62.7 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a menu that can take focus, and has a menu item that can take focus and show content. Only IconPickerItem has a navigation that can show content, has a region that can show content, and has a navigation in a dialog. Not found in this one: what it is for. |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both can appear elsewhere on the page, have a button that can take focus and be pressed, and have an image that can show an image or media. | Only this one has a menu that can take focus, and has a menu item that can take focus and show content. Only NzTransferList has a list item that can be pressed and show content, and has a text field that can show a hint. Not found in this one: what it is for. |
| [NzEmbedEmpty](ng-zorro-antd-nzembedempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a menu that can take focus, and has a menu item that can take focus and be pressed. Only NzEmbedEmpty has an image and an icon. Not found in either: what it is for. |
