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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 105402 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15986 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
