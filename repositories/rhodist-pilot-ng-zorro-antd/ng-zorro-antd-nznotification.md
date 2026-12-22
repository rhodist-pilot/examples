---
name: NzNotification
repository: rhodist-pilot/ng-zorro-antd
source: components/notification/notification.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 67.28
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - keyboard operability
  - null tolerance
  - semantic elements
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

# NzNotification

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzNotification
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzNotification"]{0.6667, 1.0000, 0.8333, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: instance, index, placement, onDestroyed. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 69660 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12217 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzNotification"] --> u0["NzNotificationContainer"]
```

**Components built on NzNotification**

- [NzNotificationContainer](ng-zorro-antd-nznotificationcontainer.md)

## Similarity

```mermaid
quadrantChart
    title NzNotification
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzNotification: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuTrigger: [0.34, 0.65]
    App: [0.31, 0.29]
    Checkbox: [0.31, 0.71]
    Group: [0.31, 0.63]
    Transfer.List: [0.31, 0.63]
    NzAlert: [0.30, 0.75]
    NzInputWrapper: [0.30, 0.63]
    TabsTest: [0.30, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only this one can take focus. Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only this one can take focus. Not found in either: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only this one can take focus. Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only this one can take focus. Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Only this one can take focus. Not found in either: what it is for. |
| [NzAlert](ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only this one can react to hover. Not found in either: what it is for. |
| [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only this one can react to hover. Not found in either: what it is for. |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only this one can react to hover. Not found in this one: what it is for. |
