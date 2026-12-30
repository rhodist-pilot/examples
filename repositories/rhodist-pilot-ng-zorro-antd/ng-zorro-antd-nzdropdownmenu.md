---
name: NzDropdownMenu
repository: rhodist-pilot/ng-zorro-antd
source: components/dropdown/dropdown-menu.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 75.11
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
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

# NzDropdownMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzDropdownMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzDropdownMenu"]{1.0000, 1.0000, 0.0000, 0.4400, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 105.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 16.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzDropdownMenu"] --> u0["NzTableFilter"]
  c --> u1["NzTableSelection"]
  c --> u2["NzTabNavOperation"]
```

**Components built on NzDropdownMenu**

- [NzTableFilter](ng-zorro-antd-nztablefilter.md)
- [NzTableSelection](ng-zorro-antd-nztableselection.md)
- [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md)

## Similarity

```mermaid
quadrantChart
    title NzDropdownMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzDropdownMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    Countdown: [0.26, 0.45]
    NzMessage: [0.26, 0.46]
    NzMessageContainer: [0.26, 0.36]
    Statistic: [0.26, 0.61]
    StatisticTimer: [0.26, 0.47]
    Toaster: [0.26, 0.36]
    SelectScrollArrow: [0.21, 0.44]
    SelectScrollDownArrow: [0.21, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover, appear only sometimes and show content. | Only Countdown has a list item in a list. Not found in either: what it is for. |
| [NzMessage](ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover, appear only sometimes and show content. | Not found in either: what it is for. |
| [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover, appear only sometimes and show content. | Not found in either: what it is for. |
| [Statistic](../rhodist-pilot-ant-design/antd-statistic.md) | antd | React | 81.9 | Both can react to hover, appear only sometimes and show content. | Only Statistic has a list item in a list. Not found in either: what it is for. |
| [StatisticTimer](../rhodist-pilot-ant-design/antd-statistictimer.md) | antd | React | 73.3 | Both can react to hover, appear only sometimes and show content. | Only StatisticTimer has a list item in a list. Not found in either: what it is for. |
| [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) | react-hot-toast | React | 66.5 | Both can react to hover, appear only sometimes and show content. | Not found in either: what it is for. |
| [SelectScrollArrow](../mui-base-ui/base-ui-react-selectscrollarrow.md) | @base-ui/react | React | 71.4 | Both can react to hover, appear only sometimes and show content. | Only SelectScrollArrow can be hidden. Not found in this one: what it is for. Not found in SelectScrollArrow: what it is for and what it is made of. |
| [SelectScrollDownArrow](../mui-base-ui/base-ui-react-selectscrolldownarrow.md) | @base-ui/react | React | 86.6 | Both can react to hover, appear only sometimes and show content. | Only SelectScrollDownArrow can be hidden. Not found in this one: what it is for. Not found in SelectScrollDownArrow: what it is for and what it is made of. |
