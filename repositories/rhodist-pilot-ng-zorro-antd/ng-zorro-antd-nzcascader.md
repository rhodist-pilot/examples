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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default, loading. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: nzOpen, nzOptions, nzOptionRender, nzShowInput, nzShowArrow, nzAllowClear, nzAutoFocus, nzChangeOnSelect, nzDisabled, nzColumnClassName, nzExpandTrigger, nzValueProperty, nzLabelProperty, nzLabelRender, nzVariant, nzNotFoundContent, nzSize, nzBackdrop, nzShowSearch, nzPlaceHolder, nzMenuClassName, nzMenuStyle, nzStatus, nzMultiple, nzMaxTagCount, nzPlacement, nzTriggerAction, nzChangeOn, nzLoadData, nzPrefix, nzSuffixIcon, nzExpandIcon, nzPopupRender, onNzVisibleChange, onNzOpenChange, onNzSelectionChange, onNzRemoved, onNzClear. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Missing accessibility details.** Some elements leave out details their role or grouping requires, so screen readers can't describe them fully. Add what each role requires, and give each group a label of its own. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **File size.** The component is 1111 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 19 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `cascader.component.ts:779`: Expected expression to be used
  - `cascader.component.ts:968`: Expected expression to be used
  - `cascader.component.ts:1040`: Expected expression to be used

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 334.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 49.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 184.1 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzShowInput, nzShowArrow, nzAllowClear, nzAutoFocus, nzChangeOnSelect, nzDisabled, nzBackdrop. Add a type to each one. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
