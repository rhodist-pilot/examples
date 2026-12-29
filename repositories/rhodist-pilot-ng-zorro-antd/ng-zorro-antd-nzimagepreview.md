---
name: NzImagePreview
repository: rhodist-pilot/ng-zorro-antd
source: components/image/image-preview.component.ts
framework: Angular
written or installed: written
owner: "@stygian-desolator"
score: 65.64
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - focus management
  - import hygiene
  - keyboard operability
  - loading state handling
  - pluralization
  - semantic elements
  - small files
  - ssr compatibility
  - state coverage
  - translatable text
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzImagePreview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzImagePreview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzImagePreview"]{0.7506, 1.0000, 1.0000, 0.0000, 0.5385, 0.5952, 0.8833, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 187.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 47.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 420 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzImagePreview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzImagePreview: [0.93, 0.50] radius: 8, color: #1a7f37
    DrawerBodyWrapper: [0.26, 0.42]
    NzTabNavOperation: [0.26, 0.65]
    NzCarousel: [0.25, 0.63]
    Drawer: [0.25, 0.50]
    Home: [0.24, 0.22]
    App: [0.22, 0.35]
    FixedWidgets: [0.22, 0.62]
    ConfiguredPopover: [0.21, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both can scroll, be hidden and take focus, and have a dialog that can hold focus until dismissed. | Only this one has an image that can show an image or media and carry a label, and has a list. Only DrawerBodyWrapper can react to focus and react to hover. Not found in this one: what it is for. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both can be hidden and take focus, and have a list item that can be pressed and show content. | Only this one can scroll, has a dialog that can hold focus until dismissed, and has an image that can show an image or media. Only NzTabNavOperation has a button that can react to hover. Not found in this one: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both can take focus and carry a label, and have a list item that can be pressed and show content. | Only this one can scroll, has a dialog that can hold focus until dismissed, and has an image that can show an image or media. Only NzCarousel has a button that can carry a label and show content, and has a button in a list item. Not found in either: what it is for. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both can scroll, be hidden and take focus, and have a dialog that can hold focus until dismissed. | Only this one has an image that can show an image or media and carry a label, and has a list. Only Drawer can react to focus, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-page-examples-transitions-component-examples-modal-1ea94244-home.md) | playground-react | React | 49.0 | Both can carry a label and be pressed, have a dialog that can hold focus until dismissed, and have a list item that can show content. | Only this one can scroll, has a list item that can be pressed, and has an image that can show an image or media. Only Home has a dialog that can carry a label, and has a text field that can show a hint and change a value. Not found in this one: what it is for. |
| [App](ng-zorro-antd-app.md) | ng-zorro-antd | Angular | 56.4 | Both can be hidden, have a list item that can be pressed and show content, and have an image that can show an image or media. | Only this one can scroll, and has a dialog that can hold focus until dismissed. Only App has a link that can open somewhere else and show content, and has a region that can show content. Not found in either: what it is for. |
| [FixedWidgets](ng-zorro-antd-fixedwidgets.md) | ng-zorro-antd | Angular | 72.7 | Both have a list item that can be pressed and show content, and have a list item in a list and a list. | Only this one can scroll, has a dialog that can hold focus until dismissed, and has an image that can show an image or media. Only FixedWidgets has an icon that can draw a picture, and has an icon in an image. Not found in either: what it is for. |
| [ConfiguredPopover](../rhodist-pilot-spark-android/spark-catalog-configuredpopover.md) | spark-catalog | Jetpack Compose | 61.0 | Both can be pressed and appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can scroll, has a dialog that can hold focus until dismissed, and has a list item that can show content. Only ConfiguredPopover can be disabled, and has text in a tooltip. Not found in either: what it is for. |
