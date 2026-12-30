---
name: NzSlider
repository: rhodist-pilot/ng-zorro-antd
source: components/slider/slider.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 61.64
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
  - input defaults
  - input documentation
  - interaction tests
  - loading state handling
  - locale aware formatting
  - null tolerance
  - pluralization
  - small files
  - ssr compatibility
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

# NzSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSlider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSlider"]{1.0000, 0.8510, 0.0000, 0.3692, 0.5952, 0.8583, 1.0000, 0.0000, 0.3467, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzDisabled, nzDots, nzIncluded, nzRange, nzVertical, nzReverse, nzDefaultValue, nzMarks, nzMax, nzMin, nzStep, nzTooltipVisible, nzTooltipPlacement, nzTipFormatter, onNzOnAfterChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 104.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 16.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 12.2 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzDisabled, nzMax, nzMin. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 510 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-slider-handle"] --> c["NzSlider"]
  p1["nz-slider-marks"] --> c
  p2["nz-slider-step"] --> c
  p3["nz-slider-track"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderThumb: [0.34, 0.58]
    Command: [0.26, 0.74]
    Countdown: [0.25, 0.68]
    NzMessage: [0.25, 0.69]
    NzMessageContainer: [0.25, 0.58]
    Statistic: [0.25, 0.84]
    StatisticTimer: [0.25, 0.69]
    NzNotification: [0.24, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus and appear only sometimes, and have text that can show content. | Only this one can react to hover. Not found in either: what it is for. |
| [Command](../rhodist-pilot-bits-ui/bits-ui-command.md) | bits-ui | Svelte | 76.2 | Both can respond to keys, take focus and appear only sometimes, and have text that can show content. | Only this one can react to hover. Only Command has an application that can show content. Not found in this one: what it is for. |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one can respond to keys and take focus. Not found in either: what it is for. |
| [NzMessage](ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one can respond to keys and take focus. Not found in either: what it is for. |
| [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one can respond to keys and take focus. Not found in either: what it is for. |
| [Statistic](../rhodist-pilot-ant-design/antd-statistic.md) | antd | React | 81.9 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one can respond to keys and take focus. Not found in either: what it is for. |
| [StatisticTimer](../rhodist-pilot-ant-design/antd-statistictimer.md) | antd | React | 73.3 | Both can react to hover and appear only sometimes, and have text that can show content. | Only this one can respond to keys and take focus. Not found in either: what it is for. |
| [NzNotification](ng-zorro-antd-nznotification.md) | ng-zorro-antd | Angular | 67.3 | Both can react to hover, take focus and appear only sometimes, and have text that can show content. | Only this one can respond to keys. Only NzNotification can be pressed. Not found in either: what it is for. |
