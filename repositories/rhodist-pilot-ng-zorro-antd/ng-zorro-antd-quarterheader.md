---
name: QuarterHeader
repository: rhodist-pilot/ng-zorro-antd
source: components/date-picker/lib/quarter-header.component.ts
framework: Angular
written or installed: written
owner: none
score: 71.95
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
  - interaction tests
  - pluralization
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# QuarterHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QuarterHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["QuarterHeader"]{1.0000, 1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.8000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 49.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title QuarterHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    QuarterHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    DateHeader: [0.71, 0.50]
    DecadeHeader: [0.71, 0.51]
    MonthHeader: [0.71, 0.50]
    YearHeader: [0.71, 0.51]
    BaseInput: [0.53, 0.57]
    RadioGroupTest: [0.52, 0.49]
    CalendarDay: [0.48, 0.38]
    CalendarNextButton: [0.48, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateHeader](ng-zorro-antd-dateheader.md) | ng-zorro-antd | Angular | 72.0 | Both have a button that can take focus, carry a label, show content and be pressed. | Not found in either: what it is for. |
| [DecadeHeader](ng-zorro-antd-decadeheader.md) | ng-zorro-antd | Angular | 72.6 | Both have a button that can take focus, carry a label, show content and be pressed. | Not found in either: what it is for. |
| [MonthHeader](ng-zorro-antd-monthheader.md) | ng-zorro-antd | Angular | 72.0 | Both have a button that can take focus, carry a label, show content and be pressed. | Not found in either: what it is for. |
| [YearHeader](ng-zorro-antd-yearheader.md) | ng-zorro-antd | Angular | 72.6 | Both have a button that can take focus, carry a label, show content and be pressed. | Not found in either: what it is for. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both have a button that can take focus, carry a label, show content and be pressed. | Only BaseInput can appear only sometimes, has text that can show content, and has a button in text. Not found in either: what it is for. |
| [RadioGroupTest](../rhodist-pilot-bits-ui/tests-radiogrouptest.md) | tests | Svelte | 71.1 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one has text in a button and a button. Only RadioGroupTest has text that can show content, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one has text in a button. Only CalendarDay can appear only sometimes, has a button that can be disabled, and has room for content in a button. Not found in this one: what it is for. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can take focus, carry a label, show content and be pressed. | Only this one has text in a button. Only CalendarNextButton can appear only sometimes, has a button that can be disabled, and has room for content in a button. Not found in this one: what it is for. |
