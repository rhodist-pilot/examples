---
name: NzRate
repository: rhodist-pilot/ng-zorro-antd
source: components/rate/rate.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 69.11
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
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzRate

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzRate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzRate"]{1.0000, 0.9857, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.0000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzAllowClear, nzAllowHalf, nzDisabled, nzAutoFocus, nzCharacter, nzCount, nzTooltips, onNzOnBlur, onNzOnFocus, onNzOnHoverChange, onNzOnKeyDown. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 91.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 8.3 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title NzRate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzRate: [0.93, 0.50] radius: 8, color: #1a7f37
    Rate: [0.55, 0.57]
    ScrollingList.Items: [0.34, 0.67]
    NzPaginationDefault: [0.30, 0.47]
    Paragraph: [0.30, 0.54]
    NzTabNavOperation: [0.29, 0.59]
    NzTimeline: [0.28, 0.49]
    NzListItemActions: [0.26, 0.49]
    NzPaginationSimple: [0.25, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Rate](../react-component-rate/rc-component-rate-rate.md) | @rc-component/rate | React | 73.3 | Both are lists. Both have a list that can react to hover, react to focus, take focus and respond to keys. | Only Rate has a radio button that can react to hover, respond to keys and take focus. |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both are lists. Both have a list that can respond to keys. | Only this one has a list that can react to hover, react to focus and take focus. Only ScrollingList.Items has a list that can show content, and has room for content in a list. |
| [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzPaginationDefault can appear only sometimes, and has a list item that can be disabled and show content. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only Paragraph can appear only sometimes. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both are lists. Both can react to hover and take focus, and have a list item in a list and a list. | Only this one has a list that can react to focus, take focus and respond to keys. Only NzTabNavOperation has a button that can be hidden and react to hover, and has a list item that can be pressed. |
| [NzTimeline](ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzTimeline can appear only sometimes, has a list that can show content, and has room for content. |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzListItemActions can appear only sometimes, has a list item that can show content, and has text in a list item. |
| [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) | ng-zorro-antd | Angular | 71.6 | Both are lists. Both can respond to keys, and have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzPaginationSimple has a list item that can be disabled, carry a label and be pressed. |
