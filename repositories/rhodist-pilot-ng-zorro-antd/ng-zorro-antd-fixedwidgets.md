---
name: FixedWidgets
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts
framework: Angular
written or installed: written
owner: none
score: 72.68
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - import hygiene
  - input documentation
  - pluralization
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FixedWidgets

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FixedWidgets
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FixedWidgets"]{1.0000, 1.0000, 1.0000, 0.0714, 0.0000, 1.0000, 0.9167, 1.0000, 0.8000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onThemeChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `fixed-widgets.component.ts:1`: Identifier 'input' is imported but never used.

#### Performance

- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["theming-icon"] --> c["FixedWidgets"]
  c --> u0["App"]
```

**Components built on FixedWidgets**

- [App](ng-zorro-antd-app.md)

## Similarity

```mermaid
quadrantChart
    title FixedWidgets
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FixedWidgets: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionPreview: [0.40, 0.41]
    NzCarousel: [0.29, 0.51]
    NzTimePickerPanel: [0.29, 0.54]
    NzListItemActions: [0.26, 0.43]
    List.Item: [0.25, 0.50]
    NzTabNavOperation: [0.24, 0.54]
    InnerPopup: [0.24, 0.41]
    NzTableSelection: [0.23, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) | ng-zorro-antd | Angular | 67.3 | Both can be pressed, have a list item that can show content, and have a list item in a list and a list. | Only this one has an icon that can draw a picture, and has an icon in an image and an image. Only NzCronExpressionPreview can appear only sometimes. Not found in either: what it is for. |
| [NzCarousel](ng-zorro-antd-nzcarousel.md) | ng-zorro-antd | Angular | 73.2 | Both have a list item that can be pressed and show content, and have a list item in a list and a list. | Only this one has an icon that can draw a picture, and has an icon in an image. Only NzCarousel has a button that can carry a label, show content and be pressed. Not found in either: what it is for. |
| [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) | ng-zorro-antd | Angular | 75.3 | Both can show content, have a list item that can be pressed, and have a list item in a list and a list. | Only this one has an icon that can draw a picture, and has an icon in an image and an image. Only NzTimePickerPanel has a button that can show content and be pressed, and has a button in a list item. Not found in either: what it is for. |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both have a list item that can show content, and have a list item in a list and a list. | Only this one has a list item that can be pressed, has an icon that can draw a picture, and has an icon in an image. Only NzListItemActions can appear only sometimes, and has text in a list item. Not found in this one: what it is for. |
| [List.Item](../rhodist-pilot-ant-design/antd-list-item.md) | antd | React | 73.0 | Both have a list item that can show content, and have a list item in a list and a list. | Only this one has a list item that can be pressed, has an icon that can draw a picture, and has an icon in an image. Only List.Item can appear only sometimes, and has text in a list item and room for content. Not found in either: what it is for. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both have a list item that can be pressed and show content, and have a list item in a list and a list. | Only this one has an icon that can draw a picture, and has an icon in an image. Only NzTabNavOperation has a button that can be hidden, react to hover and take focus. Not found in this one: what it is for. |
| [InnerPopup](ng-zorro-antd-innerpopup.md) | ng-zorro-antd | Angular | 67.3 | Both can show content, have a list item that can be pressed, and have a list item in a list and a list. | Only this one has an icon that can draw a picture, and has an icon in an image. Only InnerPopup can react to hover, and has a button that can show content and be pressed. Not found in either: what it is for. |
| [NzTableSelection](ng-zorro-antd-nztableselection.md) | ng-zorro-antd | Angular | 68.3 | Both have a list item that can be pressed and show content, and have a list item in a list and a list. | Only this one has an icon that can draw a picture, and has an icon in an image. Only NzTableSelection has text that can change a value, hold a value and carry a label. Not found in either: what it is for. |
