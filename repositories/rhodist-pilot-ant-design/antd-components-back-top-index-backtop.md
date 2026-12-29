---
name: BackTop
repository: rhodist-pilot/ant-design
source: components/back-top/index.tsx
framework: React
written or installed: written
owner: none
score: 66.83
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - semantic elements
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# BackTop

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BackTop
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["BackTop"]{0.3333, 1.0000, 0.7143, 0.2143, 0.5385, 0.5000, 0.9167, 1.0000, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: visibilityHeight, onClick, target, prefixCls, className, rootClassName, style, duration. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 321.1 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 68.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `index.tsx:68`: React Hook useEffect has a missing dependency: 'handleScroll'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["BackTop"]
  p1["VerticalAlignTopOutlined"] --> c
```

## Similarity

```mermaid
quadrantChart
    title BackTop
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BackTop: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMultiTestControlled: [0.31, 0.68]
    AccordionSingleTestControlled: [0.31, 0.64]
    CalendarTest: [0.31, 0.58]
    DateFieldTest: [0.31, 0.55]
    DatePickerTest: [0.31, 0.59]
    DateRangePickerTest: [0.31, 0.56]
    RangeCalendarTest: [0.31, 0.55]
    TimeFieldTest: [0.31, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can be pressed, appear only sometimes and show content. | Not found in this one: what it is for. |
| [CalendarTest](../rhodist-pilot-bits-ui/tests-calendartest.md) | tests | Svelte | 71.6 | Both can be pressed, appear only sometimes and show content. | Only CalendarTest has a button in a main. Not found in this one: what it is for. |
| [DateFieldTest](../rhodist-pilot-bits-ui/tests-datefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only DateFieldTest has a button in a main. Not found in this one: what it is for. |
| [DatePickerTest](../rhodist-pilot-bits-ui/tests-datepickertest.md) | tests | Svelte | 72.0 | Both can be pressed, appear only sometimes and show content. | Only DatePickerTest has a button in a main. Not found in this one: what it is for. |
| [DateRangePickerTest](../rhodist-pilot-bits-ui/tests-daterangepickertest.md) | tests | Svelte | 70.6 | Both can be pressed, appear only sometimes and show content. | Only DateRangePickerTest has a button in a main. Not found in this one: what it is for. |
| [RangeCalendarTest](../rhodist-pilot-bits-ui/tests-rangecalendartest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only RangeCalendarTest has a button in a main. Not found in this one: what it is for. |
| [TimeFieldTest](../rhodist-pilot-bits-ui/tests-timefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only TimeFieldTest has a button in a main. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
