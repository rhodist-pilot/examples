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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 111333 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 18593 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
