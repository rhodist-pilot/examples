---
name: NzCascader
repository: rhodist-pilot/ng-zorro-antd
source: components/cascader/cascader.component.ts
framework: Angular
written or installed: written
owner: "@laffery"
score: 68.51
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - form field name
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - pluralization
  - required annotations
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

# NzCascader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCascader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCascader"]{0.4211, 1.0000, 0.7786, 0.0143, 0.8308, 0.5952, 0.5583, 1.0000, 0.8000, 0.5300, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default, loading. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzOpen, nzOptions, nzOptionRender, nzShowInput, nzShowArrow, nzAllowClear, nzAutoFocus, nzChangeOnSelect, nzDisabled, nzColumnClassName, nzExpandTrigger, nzValueProperty, nzLabelProperty, nzLabelRender, nzVariant, nzNotFoundContent, nzSize, nzBackdrop, nzShowSearch, nzPlaceHolder, nzMenuClassName, nzMenuStyle, nzStatus, nzMultiple, nzMaxTagCount, nzPlacement, nzTriggerAction, nzChangeOn, nzLoadData, nzPrefix, nzSuffixIcon, nzExpandIcon, nzPopupRender, onNzVisibleChange, onNzOpenChange, onNzSelectionChange, onNzRemoved, onNzClear. _Effort: small._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Required annotations.** Declare what each role requires alongside it, and give an element that groups its children a label of its own in place of theirs. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **File size.** The component is 1111 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 19 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `cascader.component.ts:779`: Expected expression to be used
  - `cascader.component.ts:968`: Expected expression to be used
  - `cascader.component.ts:1040`: Expected expression to be used

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 334717 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 48988 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzShowInput, nzShowArrow, nzAllowClear, nzAutoFocus, nzChangeOnSelect, nzDisabled, nzBackdrop. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-embed-empty"] --> c["NzCascader"]
  p1["nz-form-item-feedback-icon"] --> c
  p2["nz-select-clear"] --> c
  p3["nz-select-item"] --> c
  p4["nz-select-placeholder"] --> c
  p5["nz-select-search"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzCascader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCascader: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelect: [0.47, 0.30]
    NzCalendar: [0.47, 0.45]
    NzCalendarHeader: [0.47, 0.41]
    NzPaginationOptions: [0.46, 0.50]
    NzTreeSelect: [0.40, 0.52]
    NzSelectTopControl: [0.37, 0.48]
    NzTransferList: [0.34, 0.55]
    NzTransfer: [0.32, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSelect](ng-zorro-antd-nzselect.md) | ng-zorro-antd | Angular | 56.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take focus. Only NzSelect can respond to keys. Not found in NzSelect: what it is for. |
| [NzCalendar](ng-zorro-antd-nzcalendar.md) | ng-zorro-antd | Angular | 65.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take focus. Only NzCalendar can respond to keys. Not found in NzCalendar: what it is for. |
| [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) | ng-zorro-antd | Angular | 63.4 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take focus. Only NzCalendarHeader can respond to keys. Not found in NzCalendarHeader: what it is for. |
| [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) | ng-zorro-antd | Angular | 68.3 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | This one is a menu checkbox and NzPaginationOptions is a list item. Only this one can take focus. Only NzPaginationOptions has a text field that can respond to keys. |
| [NzTreeSelect](ng-zorro-antd-nztreeselect.md) | ng-zorro-antd | Angular | 69.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can take focus, and has a list item that can react to hover. Only NzTreeSelect can take drag and drop, respond to keys and be hidden. Not found in NzTreeSelect: what it is for. |
| [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) | ng-zorro-antd | Angular | 67.6 | Both have a text field that can suggest entries, take focus when shown, be disabled and change a value. | Only this one can appear elsewhere on the page, has a list item that can react to hover, and has an image that can show an image or media. Only NzSelectTopControl can respond to keys. Not found in NzSelectTopControl: what it is for. |
| [NzTransferList](ng-zorro-antd-nztransferlist.md) | ng-zorro-antd | Angular | 71.4 | Both have a list item that can be pressed, and have a text field that can be disabled, change a value and hold a value. | This one is a menu checkbox and NzTransferList is a text field. Only this one has a list item that can react to hover, and has a text field that can suggest entries and take focus when shown. Only NzTransferList has a text field that can show a hint. |
| [NzTransfer](ng-zorro-antd-nztransfer.md) | ng-zorro-antd | Angular | 74.2 | Both have a list item that can be pressed, and have a text field that can be disabled, change a value and hold a value. | Only this one has a list item that can react to hover, and has a text field that can suggest entries and take focus when shown. Only NzTransfer has a text field that can show a hint, and has a button that can be disabled. Not found in NzTransfer: what it is for. |
