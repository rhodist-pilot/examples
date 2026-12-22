---
name: NzSelect
repository: rhodist-pilot/ng-zorro-antd
source: components/select/select.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 56.29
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
  - interaction tests
  - keyboard operability
  - loading state handling
  - pluralization
  - semantic elements
  - simple functions
  - small files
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

# NzSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSelect"]{0.3333, 1.0000, 0.7197, 0.0000, 0.3692, 0.5952, 0.6167, 1.0000, 0.0000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzSize, nzStatus, nzVariant, nzOptionHeightPx, nzOptionOverflowSize, nzDropdownClassName, nzDropdownMatchSelectWidth, nzDropdownStyle, nzNotFoundContent, nzPlaceHolder, nzPlacement, nzMaxTagCount, nzDropdownRender, nzCustomTemplate, nzPrefix, nzSuffixIcon, nzClearIcon, nzRemoveIcon, nzMenuItemSelectedIcon, nzTokenSeparators, nzMaxTagPlaceholder, nzMaxMultipleCount, nzMode, nzFilterOption, compareWith, nzAllowClear, nzShowSearch, nzLoading, nzAutoFocus, nzAutoClearSearchValue, nzServerSearch, nzDisabled, nzOpen, nzSelectOnTab, nzBackdrop, nzOptions, nzShowArrow, onNzOnSearch, onNzScrollToBottom, onNzOpenChange, onNzBlur, onNzFocus, onNzOnClear. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 233773 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 35289 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 255.3 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **File size.** The component is 795 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 15 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `select.component.ts:816`: Using a spread operator here creates a new array unnecessarily.

#### API Design

- **Input count.** The component takes 44 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzOptionHeightPx, nzOptionOverflowSize, nzDropdownMatchSelectWidth, nzMaxTagCount, nzMaxMultipleCount, nzAllowClear, nzShowSearch, nzLoading, nzAutoFocus, nzAutoClearSearchValue, nzServerSearch, nzDisabled, nzOpen, nzSelectOnTab, nzBackdrop. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["nz-form-item-feedback-icon"] --> c["NzSelect"]
  p1["nz-option-container"] --> c
  p2["nz-select-arrow"] --> c
  p3["nz-select-clear"] --> c
  p4["nz-select-top-control"] --> c
  c --> u0["NzCalendarHeader"]
  c --> u1["NzColorFormat"]
  c --> u2["NzPaginationOptions"]
```

**Components built on NzSelect**

- [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md)
- [NzColorFormat](ng-zorro-antd-nzcolorformat.md)
- [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md)

## Similarity

```mermaid
quadrantChart
    title NzSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPaginationOptions: [0.51, 0.70]
    NzCalendar: [0.50, 0.65]
    NzCalendarHeader: [0.50, 0.62]
    NzCascader: [0.47, 0.70]
    NzTreeSelect: [0.45, 0.72]
    NzSelectTopControl: [0.44, 0.69]
    NzSelectSearch: [0.32, 0.70]
    Input: [0.30, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in this one: what it is for. |
| [NzCalendar](ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in either: what it is for. |
| [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Not found in either: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can respond to keys. Only NzCascader can take focus. Not found in this one: what it is for. |
| [NzTreeSelect](ng-zorro-antd-nztreeselect.md) | ng-zorro-antd | Angular | 69.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover. Only NzTreeSelect can take drag and drop and be hidden. Not found in either: what it is for. |
| [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover and appear elsewhere on the page, and has an image that can show an image or media. Not found in either: what it is for. |
| [NzSelectSearch](ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can react to hover, has text that can be pressed, and has an image that can show an image or media. Not found in this one: what it is for. |
| [Input](../rhodist-pilot-spark-android/spark-input.md) | spark | Jetpack Compose | 85.9 | Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one can react to hover, and has a text field that can suggest entries and take focus when shown. Not found in this one: what it is for. |
