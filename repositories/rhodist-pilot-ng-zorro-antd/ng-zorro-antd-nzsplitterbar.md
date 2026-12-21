---
name: NzSplitterBar
repository: rhodist-pilot/ng-zorro-antd
source: components/splitter/splitter-bar.component.ts
framework: Angular
written or installed: written
owner: "@laffery"
score: 72.4
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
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
rhodist version: source-42e1f44fabbe
---

# NzSplitterBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSplitterBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSplitterBar"]{0.7143, 1.0000, 0.9143, 0.0000, 0.5385, 0.5952, 0.9167, 1.0000, 0.6250, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ariaNow, ariaMin, ariaMax, active, resizable, vertical, lazy, collapsible, constrainedOffset, onOffsetStart, onCollapse. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 55983 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 1.0 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzSplitterBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSplitterBar: [0.93, 0.50] radius: 8, color: #1a7f37
    WaSplitPanel: [0.47, 0.53]
    SplitBar: [0.43, 0.53]
    Divider · naive-ui: [0.27, 0.48]
    HorizontalDivider: [0.26, 0.61]
    VerticalDivider: [0.26, 0.53]
    MenuSeparator: [0.26, 0.31]
    Divider · antd: [0.26, 0.64]
    ContextMenuSeparator: [0.25, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaSplitPanel](../rhodist-pilot-webawesome/awesome-me-webawesome-wasplitpanel.md) | @awesome.me/webawesome | Lit | 74.2 | Both are separators. Both can be pressed, and have a separator that can keep a value within limits and hold a value. | Only this one can appear only sometimes. Only WaSplitPanel has a separator that can take focus, respond to keys and carry a label. |
| [SplitBar](../rhodist-pilot-ant-design/antd-splitbar.md) | antd | React | 73.9 | Both are separators. Both can be pressed, and have a separator that can keep a value within limits and hold a value. | Only SplitBar has a separator that can be disabled and run in a set direction, and has a button that can respond to keys. |
| [Divider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-divider.md) | naive-ui | Vue | 71.2 | Both are separators. Both can appear only sometimes, and have a separator. | Only this one can be pressed, and has a separator that can keep a value within limits and hold a value. Only Divider · naive-ui can show content. |
| [HorizontalDivider](../rhodist-pilot-spark-android/spark-horizontaldivider.md) | spark | Jetpack Compose | 78.9 | Both are separators. Both can appear only sometimes, and have a separator. | Only this one can be pressed, and has a separator that can keep a value within limits and hold a value. Only HorizontalDivider can show content, and has room for content. |
| [VerticalDivider](../rhodist-pilot-spark-android/spark-verticaldivider.md) | spark | Jetpack Compose | 74.3 | Both are separators. Both can appear only sometimes, and have a separator. | Only this one can be pressed, and has a separator that can keep a value within limits and hold a value. Only VerticalDivider can show content, and has room for content. |
| [MenuSeparator](../rhodist-pilot-bits-ui/bits-ui-menuseparator.md) | bits-ui | Svelte | 60.9 | Both are separators. Both can appear only sometimes, and have a separator. | Only this one can be pressed, and has a separator that can keep a value within limits and hold a value. Only MenuSeparator has a separator that can show content, and has room for content. |
| [Divider · antd](../rhodist-pilot-ant-design/antd-divider.md) | antd | React | 81.0 | Both are separators. Both can appear only sometimes, and have a separator. | Only this one can be pressed, and has a separator that can keep a value within limits and hold a value. Only Divider · antd has text that can show content, and has room for content in text. |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator. | Only this one can be pressed, and has a separator that can keep a value within limits and hold a value. Only ContextMenuSeparator has a separator that can show content and run in a set direction. |
