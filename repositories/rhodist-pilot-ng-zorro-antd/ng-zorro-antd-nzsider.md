---
name: NzSider
repository: rhodist-pilot/ng-zorro-antd
source: components/layout/sider.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 66.6
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - keyboard operability
  - loading state handling
  - semantic elements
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

# NzSider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSider"]{0.3333, 1.0000, 0.8667, 0.0000, 0.5385, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onNzCollapsedChange, nzWidth, nzTheme, nzCollapsedWidth, nzBreakpoint, nzZeroTrigger, nzTrigger, nzReverseArrow, nzCollapsible, nzCollapsed. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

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
- **Bundle size.** The component's code is 127.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 3.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzCollapsedWidth, nzReverseArrow, nzCollapsible, nzCollapsed. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzSider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSider: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMultiTestControlled: [0.31, 0.68]
    AccordionSingleTestControlled: [0.31, 0.64]
    CalendarTest: [0.31, 0.58]
    DateFieldTest: [0.31, 0.56]
    DatePickerTest: [0.31, 0.59]
    DateRangePickerTest: [0.31, 0.57]
    RangeCalendarTest: [0.31, 0.56]
    TimeFieldTest: [0.31, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Not found in this one: what it is for. |
| [CalendarTest](../rhodist-pilot-bits-ui/tests-calendartest.md) | tests | Svelte | 71.6 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only CalendarTest has a button in a main. Not found in this one: what it is for. |
| [DateFieldTest](../rhodist-pilot-bits-ui/tests-datefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only DateFieldTest has a button in a main. Not found in this one: what it is for. |
| [DatePickerTest](../rhodist-pilot-bits-ui/tests-datepickertest.md) | tests | Svelte | 72.0 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only DatePickerTest has a button in a main. Not found in this one: what it is for. |
| [DateRangePickerTest](../rhodist-pilot-bits-ui/tests-daterangepickertest.md) | tests | Svelte | 70.6 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only DateRangePickerTest has a button in a main. Not found in this one: what it is for. |
| [RangeCalendarTest](../rhodist-pilot-bits-ui/tests-rangecalendartest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only RangeCalendarTest has a button in a main. Not found in this one: what it is for. |
| [TimeFieldTest](../rhodist-pilot-bits-ui/tests-timefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only this one has room for content. Only TimeFieldTest has a button in a main. Not found in this one: what it is for. |
