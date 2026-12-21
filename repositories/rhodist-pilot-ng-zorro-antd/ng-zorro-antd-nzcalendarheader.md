---
name: NzCalendarHeader
repository: rhodist-pilot/ng-zorro-antd
source: components/calendar/calendar-header.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 63.38
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - loading state handling
  - null tolerance
  - pluralization
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzCalendarHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCalendarHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCalendarHeader"]{1.0000, 0.8690, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.0000, 0.2857, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: mode, fullscreen, activeDate, nzCustomHeader, onModeChange, onYearChange, onMonthChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 260642 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38717 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: activeDate. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-option"] --> c["NzCalendarHeader"]
  p1["nz-radio-group"] --> c
  p2["nz-select"] --> c
  c --> u0["NzCalendar"]
```

**Components built on NzCalendarHeader**

- [NzCalendar](ng-zorro-antd-nzcalendar.md)

## Similarity

```mermaid
quadrantChart
    title NzCalendarHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCalendarHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelect: [0.50, 0.38]
    NzCalendar: [0.50, 0.53]
    NzPaginationOptions: [0.50, 0.58]
    NzCascader: [0.47, 0.59]
    NzTreeSelect: [0.44, 0.60]
    NzSelectTopControl: [0.42, 0.57]
    NzSelectSearch: [0.32, 0.58]
    InputForm: [0.30, 0.86]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSelect](ng-zorro-antd-nzselect.md) | ng-zorro-antd | Angular | 56.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in either: what it is for. |
| [NzCalendar](ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in either: what it is for. |
| [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one has text and room for content. Not found in this one: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can respond to keys. Only NzCascader can take focus. Not found in this one: what it is for. |
| [NzTreeSelect](ng-zorro-antd-nztreeselect.md) | ng-zorro-antd | Angular | 69.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover. Only NzTreeSelect can take drag and drop and be hidden. Not found in either: what it is for. |
| [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover and appear elsewhere on the page, and has an image that can show an image or media. Not found in either: what it is for. |
| [NzSelectSearch](ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover, has text that can be pressed, and has an image that can show an image or media. Not found in this one: what it is for. |
| [InputForm](../rhodist-pilot-spark-android/spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one can react to hover, and has a text field that can suggest entries and take focus when shown. Not found in this one: what it is for. |
