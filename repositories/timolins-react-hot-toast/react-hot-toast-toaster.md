---
name: Toaster
repository: timolins/react-hot-toast
source: src/components/toaster.tsx
framework: React
written or installed: installed
author: Timo Lins
score: 66.48
findings:
  - component description
  - element access
  - empty state handling
  - error containment
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - style overrides
  - translatable text
  - tree shakability
very similar components: none
component version: 2.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Toaster

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toaster
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Toaster"]{1.0000, 0.6945, 0.0000, 0.6667, 1.0000, 1.0000, 0.0000, 0.1429, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: position, toastOptions, reverseOrder, gutter, containerStyle, containerClassName, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 16.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 2.3 KB of code from outside its repository, mostly from goober. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ToastBar"] --> c["Toaster"]
  c --> u0["App"]
```

**Components built on Toaster**

- [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md)

## Similarity

```mermaid
quadrantChart
    title Toaster
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toaster: [0.93, 0.50] radius: 8, color: #1a7f37
    NzDropdownMenu: [0.26, 0.64]
    Countdown: [0.24, 0.59]
    NzMessage: [0.24, 0.61]
    NzMessageContainer: [0.24, 0.50]
    Statistic: [0.24, 0.76]
    StatisticTimer: [0.24, 0.61]
    NzSubmenuNoneInlineChild: [0.24, 0.67]
    SelectScrollArrow: [0.23, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzDropdownMenu](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) | ng-zorro-antd | Angular | 75.1 | Both can react to hover, appear only sometimes and show content. | Not found in either: what it is for. |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover, appear only sometimes and show content. | Only Countdown has text that can show content, and has a list item in a list. Not found in either: what it is for. |
| [NzMessage](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover, appear only sometimes and show content. | Only NzMessage has text that can show content. Not found in either: what it is for. |
| [NzMessageContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover, appear only sometimes and show content. | Only NzMessageContainer has text that can show content. Not found in either: what it is for. |
| [Statistic](../rhodist-pilot-ant-design/antd-statistic.md) | antd | React | 81.9 | Both can react to hover, appear only sometimes and show content. | Only Statistic has text that can show content, and has a list item in a list. Not found in either: what it is for. |
| [StatisticTimer](../rhodist-pilot-ant-design/antd-statistictimer.md) | antd | React | 73.3 | Both can react to hover, appear only sometimes and show content. | Only StatisticTimer has text that can show content, and has a list item in a list. Not found in either: what it is for. |
| [NzSubmenuNoneInlineChild](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) | ng-zorro-antd | Angular | 76.4 | Both can react to hover and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SelectScrollArrow](../mui-base-ui/base-ui-react-selectscrollarrow.md) | @base-ui/react | React | 71.4 | Both can react to hover, appear only sometimes and show content. | Only SelectScrollArrow can be hidden. Not found in this one: what it is for. Not found in SelectScrollArrow: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
