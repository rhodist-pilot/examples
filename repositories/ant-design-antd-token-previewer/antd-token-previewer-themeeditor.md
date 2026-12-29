---
name: ThemeEditor
repository: ant-design/antd-token-previewer
source: es/ThemeEditor.js
framework: React
written or installed: installed
owner: none
score: 74.74
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - translatable text
very similar components: none
component version: 3.0.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ThemeEditor

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ThemeEditor
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ThemeEditor"]{1.0000, 1.0000, 0.7857, 0.0000, 0.5000, 0.7792, 1.0000, 0.8889, 0.0769, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: theme, onThemeChange, className, style, darkAlgorithm, locale, actions, mode, onModeChange, advanced, hideAdvancedSwitcher, onAdvancedChange, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 11 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 2.2 MB of code from outside its repository, mostly from vanilla-jsoneditor, @xyflow/react, @xyflow/system. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ThemeEditor.js:94`: Expected expression to be used
  - `ThemeEditor.js:107`: Expected expression to be used
  - `ThemeEditor.js:147`: Expected expression to be used

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: actions (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AdvancedContext.Provider"] --> c["ThemeEditor"]
  p1["Button"] --> c
  p2["CaretDownOutlined"] --> c
  p3["ComponentTokenEditor"] --> c
  p4["Dropdown"] --> c
  p5["EditorModal"] --> c
  p6["GlobalTokenEditor"] --> c
  p7["LocaleContext.Provider"] --> c
  p8["Segmented"] --> c
  p9["Space"] --> c
  p10["1 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ThemeEditor
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ThemeEditor: [0.93, 0.50] radius: 8, color: #1a7f37
    Overlay: [0.47, 0.54]
    BackTop: [0.45, 0.55]
    FloatButton: [0.45, 0.63]
    Input.Search: [0.45, 0.53]
    ConfirmContent: [0.44, 0.44]
    PurePanel: [0.44, 0.49]
    TourPanel: [0.44, 0.53]
    Button: [0.44, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Overlay](../rhodist-pilot-ant-design/antd-components-popconfirm-purepanel-overlay.md) | antd | React | 76.9 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Not found in either: what it is for. |
| [BackTop](../rhodist-pilot-ant-design/antd-components-float-button-backtop-backtop.md) | antd | React | 77.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only BackTop has text that can carry a label. Not found in this one: what it is for. |
| [FloatButton](../rhodist-pilot-ant-design/antd-floatbutton.md) | antd | React | 82.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only FloatButton has text that can carry a label. Not found in this one: what it is for. |
| [Input.Search](../rhodist-pilot-ant-design/antd-input-search.md) | antd | React | 76.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Not found in either: what it is for. |
| [ConfirmContent](../rhodist-pilot-ant-design/antd-confirmcontent.md) | antd | React | 71.0 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Not found in either: what it is for. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-tour-purepanel-purepanel.md) | antd | React | 74.4 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only PurePanel has a button that can carry a label. Not found in either: what it is for. |
| [TourPanel](../rhodist-pilot-ant-design/antd-tourpanel.md) | antd | React | 76.3 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Only TourPanel has a button that can carry a label. Not found in either: what it is for. |
| [Button](../rhodist-pilot-ant-design/antd-button.md) | antd | React | 84.8 | Both have a link that can take focus, be disabled, be pressed and show content. | Only this one has text that can go somewhere, open somewhere else and be disabled. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
