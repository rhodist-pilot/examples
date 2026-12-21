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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: position, toastOptions, reverseOrder, gutter, containerStyle, containerClassName, children. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 16676 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 2.3 KB of code from outside its repository, most of it from goober. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    SelectScrollArrow: [0.23, 0.57]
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
| [SelectScrollArrow](../mui-base-ui/base-ui-react-selectscrollarrow.md) | @base-ui/react | React | 70.5 | Both can react to hover, appear only sometimes and show content. | Only SelectScrollArrow can be hidden. Not found in this one: what it is for. Not found in SelectScrollArrow: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
