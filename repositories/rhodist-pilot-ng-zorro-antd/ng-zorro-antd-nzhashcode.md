---
name: NzHashCode
repository: rhodist-pilot/ng-zorro-antd
source: components/hash-code/hash-code.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 66.42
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
  - input documentation
  - keyboard operability
  - pluralization
  - semantic elements
  - state coverage
  - translatable text
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzHashCode

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzHashCode
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzHashCode"]{0.3333, 1.0000, 1.0000, 0.0000, 0.5385, 0.5952, 0.9167, 1.0000, 0.6000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzValue, nzTitle, nzLogo, nzMode, nzType, onNzOnCopy. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 48.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzHashCode
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzHashCode: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMultiTestControlled: [0.23, 0.68]
    AccordionSingleTestControlled: [0.23, 0.65]
    CalendarTest: [0.23, 0.59]
    DateFieldTest: [0.23, 0.56]
    DatePickerTest: [0.23, 0.59]
    DateRangePickerTest: [0.23, 0.57]
    RangeCalendarTest: [0.23, 0.56]
    TimeFieldTest: [0.23, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. |
| [CalendarTest](../rhodist-pilot-bits-ui/tests-calendartest.md) | tests | Svelte | 71.6 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Only CalendarTest has a button in a main. Not found in this one: what it is for. |
| [DateFieldTest](../rhodist-pilot-bits-ui/tests-datefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Only DateFieldTest has a button in a main. Not found in this one: what it is for. |
| [DatePickerTest](../rhodist-pilot-bits-ui/tests-datepickertest.md) | tests | Svelte | 72.0 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Only DatePickerTest has a button in a main. Not found in this one: what it is for. |
| [DateRangePickerTest](../rhodist-pilot-bits-ui/tests-daterangepickertest.md) | tests | Svelte | 70.6 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Only DateRangePickerTest has a button in a main. Not found in this one: what it is for. |
| [RangeCalendarTest](../rhodist-pilot-bits-ui/tests-rangecalendartest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Only RangeCalendarTest has a button in a main. Not found in this one: what it is for. |
| [TimeFieldTest](../rhodist-pilot-bits-ui/tests-timefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Only TimeFieldTest has a button in a main. Not found in this one: what it is for. |
