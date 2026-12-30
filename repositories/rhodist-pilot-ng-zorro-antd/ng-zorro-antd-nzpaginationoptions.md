---
name: NzPaginationOptions
repository: rhodist-pilot/ng-zorro-antd
source: components/pagination/pagination-options.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 68.29
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - input documentation
  - labels from page
  - pluralization
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzPaginationOptions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPaginationOptions
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzPaginationOptions"]{0.5625, 1.0000, 0.8015, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.8000, 0.5000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzSize, disabled, showSizeChanger, showQuickJumper, locale, total, pageIndex, pageSize, pageSizeOptions, onPageIndexChange, onPageSizeChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 240.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 36.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: disabled, showSizeChanger, showQuickJumper, total, pageIndex, pageSize. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-option"] --> c["NzPaginationOptions"]
  p1["nz-select"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzPaginationOptions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPaginationOptions: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelect: [0.51, 0.30]
    NzCalendar: [0.50, 0.45]
    NzCalendarHeader: [0.50, 0.42]
    NzCascader: [0.46, 0.50]
    NzTreeSelect: [0.45, 0.52]
    NzSelectTopControl: [0.43, 0.49]
    NzSelectSearch: [0.30, 0.50]
    ListItem: [0.30, 0.73]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSelect](ng-zorro-antd-nzselect.md) | ng-zorro-antd | Angular | 56.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in NzSelect: what it is for. |
| [NzCalendar](ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only NzCalendar has text and room for content. Not found in NzCalendar: what it is for. |
| [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only NzCalendarHeader has text and room for content. Not found in NzCalendarHeader: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | This one is a list item and NzCascader is a menu checkbox. Only this one has a text field that can respond to keys. Only NzCascader can take focus. |
| [NzTreeSelect](ng-zorro-antd-nztreeselect.md) | ng-zorro-antd | Angular | 69.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover. Only NzTreeSelect can take drag and drop and be hidden. Not found in NzTreeSelect: what it is for. |
| [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover and appear elsewhere on the page, and has an image that can show an image or media. Not found in NzSelectTopControl: what it is for. |
| [NzSelectSearch](ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | This one is a list item and NzSelectSearch is a text field. Only this one has a text field that can respond to keys, has text that can be pressed, and has an image that can show an image or media. Only NzSelectSearch has text. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both are list items. Both can react to hover and be disabled, and have text that can be pressed and show content. | Only this one has a text field that can suggest entries, take focus when shown and respond to keys. Only ListItem has a button that can be disabled. |
