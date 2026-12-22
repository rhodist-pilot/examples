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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValueWith, nzPrefix, nzLoading, nzNotFoundContent, nzPlacement, nzSuggestions, nzStatus, nzVariant, nzAllowClear, nzClearIcon, onNzOnSelect, onNzOnSearchChange, onNzOnClear. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 147803 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 25200 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 181.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 13 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 481 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzLoading, nzAllowClear. _Effort: medium._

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
