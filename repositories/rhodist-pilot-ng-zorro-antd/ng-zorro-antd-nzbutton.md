---
name: NzButton
repository: rhodist-pilot/ng-zorro-antd
source: components/button/button.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 78.79
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzButton"]{1.0000, 1.0000, 1.0000, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzBlock, nzGhost, nzLoading, nzDanger, disabled, tabIndex, nzType, nzShape, nzSize. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 58.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzButton: [0.93, 0.50] radius: 8, color: #1a7f37
    AppButton: [0.71, 0.28]
    CalendarDay: [0.69, 0.22]
    CalendarNextButton: [0.69, 0.30]
    CalendarPrevButton: [0.69, 0.30]
    DialogClose: [0.67, 0.30]
    ToolbarButton: [0.67, 0.38]
    ChipDashed: [0.62, 0.68]
    FilledIconButton: [0.62, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled, show content and be pressed. | Only this one has a button that can take focus. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has text in a button. Only CalendarDay has a button that can carry a label, and has room for content. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has text in a button. Only CalendarNextButton has a button that can carry a label, and has room for content. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has text in a button. Only CalendarPrevButton has a button that can carry a label, and has room for content. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has text in a button. Only DialogClose has a button that can respond to keys, and has room for content. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can take focus, be disabled, show content and be pressed. | Only this one has text in a button. Only ToolbarButton has a button that can respond to keys, and has room for content. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, has a button that can take focus, and has text in a button. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, has a button that can take focus, and has text in a button. |
