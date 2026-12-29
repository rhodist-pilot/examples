---
name: NzCarousel
repository: rhodist-pilot/ng-zorro-antd
source: components/carousel/carousel.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 73.23
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - state coverage
  - translatable text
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

# NzCarousel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCarousel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCarousel"]{1.0000, 1.0000, 0.9002, 0.0220, 0.5385, 0.5952, 0.8400, 1.0000, 0.0000, 0.3692, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: nzDotRender, nzEffect, nzEnableSwipe, nzDots, nzAutoPlay, nzAutoPlaySpeed, nzTransitionSpeed, nzLoop, nzArrows, nzDotPosition, onNzBeforeChange, onNzAfterChange. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 64.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 12.2 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 10 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 336 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzTransitionSpeed, nzArrows. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzCarousel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCarousel: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTimePickerPanel: [0.41, 0.53]
    CalendarFooter: [0.39, 0.65]
    InnerPopup: [0.37, 0.40]
    BaseInput: [0.36, 0.55]
    BaseSelect: [0.35, 0.34]
    Cascader: [0.35, 0.45]
    GenericTreeSelect: [0.35, 0.42]
    SelectInput: [0.35, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) | ng-zorro-antd | Angular | 75.3 | Both have a list item that can be pressed, have a button that can show content and be pressed, and have a button in a list item. | Only this one can take focus, and has a button that can carry a label. Not found in either: what it is for. |
| [CalendarFooter](ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a button that can carry a label, show content and be pressed, and have a button in a list item. | Only this one can take focus. Only CalendarFooter has a list that can show content, and has a button that can be disabled. Not found in either: what it is for. |
| [InnerPopup](ng-zorro-antd-innerpopup.md) | ng-zorro-antd | Angular | 67.3 | Both have a list item that can be pressed, have a button that can show content and be pressed, and have a button in a list item. | Only this one can take focus, and has a button that can carry a label. Only InnerPopup can react to hover. Not found in either: what it is for. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both can take focus, and have a button that can carry a label, show content and be pressed. | Only this one has a list item that can be pressed, and has a button in a list item and a list item in a list. Only BaseInput has text that can show content, and has a button in text. Not found in either: what it is for. |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both can take focus, and have a button that can carry a label, show content and be pressed. | Only BaseSelect has a button that can respond to keys. Not found in either: what it is for. |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both can take focus, and have a button that can carry a label, show content and be pressed. | Only Cascader has a button that can respond to keys. Not found in either: what it is for. |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | @rc-component/tree-select | React | 68.5 | Both can take focus, and have a button that can carry a label, show content and be pressed. | Only GenericTreeSelect has a button that can respond to keys. Not found in either: what it is for. |
| [SelectInput](../react-component-select/rc-component-select-selectinput.md) | @rc-component/select | React | 74.3 | Both can take focus, and have a button that can carry a label, show content and be pressed. | Only SelectInput has a button that can respond to keys. Not found in either: what it is for. |
