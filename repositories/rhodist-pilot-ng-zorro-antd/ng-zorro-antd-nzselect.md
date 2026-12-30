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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzId, nzSize, nzStatus, nzVariant, nzOptionHeightPx, nzOptionOverflowSize, nzDropdownClassName, nzDropdownMatchSelectWidth, nzDropdownStyle, nzNotFoundContent, nzPlaceHolder, nzPlacement, nzMaxTagCount, nzDropdownRender, nzCustomTemplate, nzPrefix, nzSuffixIcon, nzClearIcon, nzRemoveIcon, nzMenuItemSelectedIcon, nzTokenSeparators, nzMaxTagPlaceholder, nzMaxMultipleCount, nzMode, nzFilterOption, compareWith, nzAllowClear, nzShowSearch, nzLoading, nzAutoFocus, nzAutoClearSearchValue, nzServerSearch, nzDisabled, nzOpen, nzSelectOnTab, nzBackdrop, nzOptions, nzShowArrow, onNzOnSearch, onNzScrollToBottom, onNzOpenChange, onNzBlur, onNzFocus, onNzOnClear. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 233.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 255.3 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **File size.** The component is 795 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 23 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 15 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `select.component.ts:816`: Using a spread operator here creates a new array unnecessarily.

#### API Design

- **Input count.** The component takes 44 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzOptionHeightPx, nzOptionOverflowSize, nzDropdownMatchSelectWidth, nzMaxTagCount, nzMaxMultipleCount, nzAllowClear, nzShowSearch, nzLoading, nzAutoFocus, nzAutoClearSearchValue, nzServerSearch, nzDisabled, nzOpen, nzSelectOnTab, nzBackdrop. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
