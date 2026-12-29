---
name: NzTbody
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/tbody.component.ts
framework: Angular
written or installed: written
owner: none
score: 70.01
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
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

# NzTbody

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTbody
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTbody"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 111.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 18.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-embed-empty"] --> c["NzTbody"]
```

## Similarity

```mermaid
quadrantChart
    title NzTbody
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTbody: [0.93, 0.50] radius: 8, color: #1a7f37
    NzEmbedEmpty: [0.41, 0.45]
    NzListEmpty: [0.41, 0.45]
    NzList: [0.41, 0.53]
    NzEmpty: [0.34, 0.52]
    NzTfootSummary: [0.33, 0.60]
    CalendarGridBody: [0.33, 0.34]
    CalendarGridHead: [0.33, 0.34]
    TableBody: [0.31, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzEmbedEmpty](ng-zorro-antd-nzembedempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a row group that can show content, and has an icon in a row and an image in a row. Only NzEmbedEmpty has text, an image and an icon. Not found in NzEmbedEmpty: what it is for. |
| [NzListEmpty](ng-zorro-antd-nzlistempty.md) | ng-zorro-antd | Angular | 67.3 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a row group that can show content, and has an icon in a row and an image in a row. Only NzListEmpty has text, an image and an icon. Not found in NzListEmpty: what it is for. |
| [NzList](ng-zorro-antd-nzlist.md) | ng-zorro-antd | Angular | 71.6 | Both can appear elsewhere on the page, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one has a row group that can show content, and has an icon in a row and an image in a row. Only NzList has text and room for content. Not found in NzList: what it is for. |
| [NzEmpty](ng-zorro-antd-nzempty.md) | ng-zorro-antd | Angular | 71.0 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have text that can show content. | Only this one can appear elsewhere on the page, has a row group that can show content, and has an icon in a row. Only NzEmpty has text, an image and an icon. Not found in NzEmpty: what it is for. |
| [NzTfootSummary](ng-zorro-antd-nztfootsummary.md) | ng-zorro-antd | Angular | 76.0 | Both are row groups. Both can appear only sometimes, have a row group that can show content, and have room for content in a row group. | Only this one can appear elsewhere on the page, has an image that can show an image or media, and has text that can show content. |
| [CalendarGridBody](../rhodist-pilot-bits-ui/bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both can appear only sometimes, have a row group that can show content, and have room for content in a row group. | Only this one can appear elsewhere on the page, has an image that can show an image or media, and has text that can show content. Only CalendarGridBody has room for content. |
| [CalendarGridHead](../rhodist-pilot-bits-ui/bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both can appear only sometimes, have a row group that can show content, and have room for content in a row group. | Only this one can appear elsewhere on the page, has an image that can show an image or media, and has text that can show content. Only CalendarGridHead has room for content. |
| [TableBody](../rhodist-pilot-bits-ui/docs-tablebody.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only this one can appear elsewhere on the page, has an image that can show an image or media, and has text that can show content. |
