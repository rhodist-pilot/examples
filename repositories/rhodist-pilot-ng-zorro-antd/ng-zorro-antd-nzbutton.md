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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBlock, nzGhost, nzLoading, nzDanger, disabled, tabIndex, nzType, nzShape, nzSize. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 58467 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10243 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
