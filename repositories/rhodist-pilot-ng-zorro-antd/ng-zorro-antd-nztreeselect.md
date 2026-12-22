---
name: NzTreeSelect
repository: rhodist-pilot/ng-zorro-antd
source: components/tree-select/tree-select.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 69.64
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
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

# NzTreeSelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTreeSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTreeSelect"]{0.6667, 1.0000, 0.7677, 0.0000, 0.6000, 0.5952, 0.7536, 1.0000, 0.8000, 0.5610, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzAllowClear, nzShowExpand, nzShowLine, nzDropdownMatchSelectWidth, nzCheckable, nzHideUnMatched, nzShowIcon, nzShowSearch, nzDisabled, nzAsyncData, nzMultiple, nzDefaultExpandAll, nzCheckStrictly, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzVirtualHeight, nzExpandedIcon, nzNotFoundContent, nzNodes, nzOpen, nzSize, nzVariant, nzPlaceHolder, nzDropdownStyle, nzDropdownClassName, nzBackdrop, nzStatus, nzPlacement, nzExpandedKeys, nzPrefix, nzSuffixIcon, nzDisplayWith, nzMaxTagCount, nzMaxTagPlaceholder, onNzOpenChange, onNzCleared, onNzRemoved, onNzExpandChange, onNzTreeClick, onNzTreeCheckboxChange, nzTreeTemplate. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 370478 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 52535 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 255.3 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **File size.** The component is 707 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 20 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input count.** The component takes 43 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzDisabled, nzAsyncData, nzMultiple, nzDefaultExpandAll, nzCheckStrictly, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzOpen, nzPlaceHolder, nzBackdrop. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-embed-empty"] --> c["NzTreeSelect"]
  p1["nz-form-item-feedback-icon"] --> c
  p2["nz-select-arrow"] --> c
  p3["nz-select-clear"] --> c
  p4["nz-select-item"] --> c
  p5["nz-select-placeholder"] --> c
  p6["nz-select-search"] --> c
  p7["nz-tree"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzTreeSelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPaginationOptions: [0.45, 0.48]
    NzSelect: [0.45, 0.28]
    NzCalendar: [0.44, 0.43]
    NzCalendarHeader: [0.44, 0.40]
    NzSelectTopControl: [0.41, 0.47]
    NzCascader: [0.40, 0.48]
    NzSelectSearch: [0.31, 0.48]
    Input: [0.29, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take drag and drop and be hidden. Only NzPaginationOptions can react to hover. Not found in this one: what it is for. |
| [NzSelect](ng-zorro-antd-nzselect.md) | ng-zorro-antd | Angular | 56.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take drag and drop and be hidden. Only NzSelect can react to hover. Not found in either: what it is for. |
| [NzCalendar](ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take drag and drop and be hidden. Only NzCalendar can react to hover. Not found in either: what it is for. |
| [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take drag and drop and be hidden. Only NzCalendarHeader can react to hover. Not found in either: what it is for. |
| [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take drag and drop and appear elsewhere on the page, and has an image that can show an image or media. Not found in either: what it is for. |
| [NzCascader](ng-zorro-antd-nzcascader.md) | ng-zorro-antd | Angular | 68.5 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take drag and drop, respond to keys and be hidden. Only NzCascader can take focus, and has a list item that can react to hover. Not found in this one: what it is for. |
| [NzSelectSearch](ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take drag and drop, has text that can be pressed, and has an image that can show an image or media. Not found in this one: what it is for. |
| [Input](../rhodist-pilot-spark-android/spark-input.md) | spark | Jetpack Compose | 85.9 | Both have a text field that can be disabled, change a value and hold a value, and have an image that can show an image or media. | Only this one can take drag and drop, and has a text field that can suggest entries and take focus when shown. Not found in this one: what it is for. |
