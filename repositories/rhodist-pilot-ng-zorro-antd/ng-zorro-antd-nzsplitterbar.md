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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ariaNow, ariaMin, ariaMax, active, resizable, vertical, lazy, collapsible, constrainedOffset, onOffsetStart, onCollapse. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 56.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 1.0 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
