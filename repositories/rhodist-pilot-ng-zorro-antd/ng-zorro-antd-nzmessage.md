---
name: NzMessage
repository: rhodist-pilot/ng-zorro-antd
source: components/message/message.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 72.99
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzMessage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzMessage
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzMessage"]{1.0000, 1.0000, 0.0000, 0.3385, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: instance, onDestroyed. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 58633 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10673 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzMessage"] --> u0["NzMessageContainer"]
```

**Components built on NzMessage**

- [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md)

## Similarity

```mermaid
quadrantChart
    title NzMessage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzMessage: [0.93, 0.50] radius: 8, color: #1a7f37
    NzMessageContainer: [0.42, 0.39]
    Countdown: [0.40, 0.49]
    Statistic: [0.40, 0.65]
    StatisticTimer: [0.40, 0.50]
    ContextMenuTrigger: [0.34, 0.53]
    App: [0.32, 0.20]
    NzSubMenuTitle: [0.31, 0.48]
    AccordionDemo: [0.29, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover and appear only sometimes, and have text that can show content. | Only Countdown has a list item in a list. Not found in either: what it is for. |
| [Statistic](../rhodist-pilot-ant-design/antd-statistic.md) | antd | React | 81.9 | Both can react to hover and appear only sometimes, and have text that can show content. | Only Statistic has a list item in a list. Not found in either: what it is for. |
| [StatisticTimer](../rhodist-pilot-ant-design/antd-statistictimer.md) | antd | React | 73.3 | Both can react to hover and appear only sometimes, and have text that can show content. | Only StatisticTimer has a list item in a list. Not found in either: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 75.1 | Both can react to hover and appear only sometimes, and have text that can show content. | Only ContextMenuTrigger has text that can be pressed. Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover and appear only sometimes, and have text that can show content. | Only App has a button that can be pressed. Not found in either: what it is for. |
| [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) | ng-zorro-antd | Angular | 71.7 | Both can react to hover and appear only sometimes, and have text that can show content. | Only NzSubMenuTitle can be pressed. Not found in either: what it is for. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one can react to hover. Not found in either: what it is for. |
