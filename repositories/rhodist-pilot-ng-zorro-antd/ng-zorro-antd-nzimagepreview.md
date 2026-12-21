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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 187.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 46953 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._
- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 420 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
