---
component: ant-design/ant-design#components/switch/index.tsx:Switch
name: Switch
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.4
dimensions:
  accessibility: 0.5
  api-design: 0.6875
  code-quality: 0.9474
  composition: 1
  dependencies: 1
  documentation: 0.1701
  i18n: null
  performance: 0.5
  resilience: 0.0476
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - keyboard-operability
  - null-tolerance
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/dropdown/dropdown-button.tsx:Dropdown.Button
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
  - leboncoin/spark-web#packages/components/src/checkbox/CheckboxInput.tsx:CheckboxInput
  - ant-design/ant-design#components/float-button/BackTop.tsx:BackTop
  - ant-design/ant-design#components/input/Search.tsx:Input.Search
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7ebace4cead5
---

# Switch

[← all components](../../README.md) · 69.4 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Switch"]{0.500, 1.000, 0.688, 0.170, 0.769, 0.500, 0.947, 1.000, 0.048, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 69%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 17%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 5%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 21 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing optional inputs | Resilience & Error Handling | 5% | Every optional input can be left out without breaking the component. | Add defensive access for the 20 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input documentation | Documentation | 10% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, size, className, rootClassName, checked, defaultChecked, onChange, onClick, checkedChildren, unCheckedChildren, disabled, loading, autoFocus, style, title, tabIndex, id, classNames, styles. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: checkedChildren (slot), unCheckedChildren (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Wave
└─ RcSwitch
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **RcSwitch** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcSwitch | `@rc-component/switch` | _not audited_ |
| [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) | `../_util/wave` | 69.6 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Switch: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown.Button: [0.82, 0.78]
    Breadcrumb.Item: [0.64, 0.74]
    CheckboxInput: [0.46, 0.90]
    BackTop: [0.43, 0.67]
    Input.Search: [0.36, 0.56]
    FloatButtonGroup: [0.27, 0.49]
    Collapse: [0.10, 0.84]
    SenderSwitch: [0.08, 0.14]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.43 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.43 | 1 | [CheckboxInput](../leboncoin-spark-web/spark-ui-components-checkboxinput.md) |
| 0.44 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.44 | 1 | [Input.Search](antd-input-search.md) |
| 0.44 | 1 | [FloatButtonGroup](antd-floatbuttongroup.md) |
| 0.45 | 1 | [Collapse](antd-collapse.md) |
| 0.45 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.45 | 1 | [SparkButtonContrast](../leboncoin-spark-android/spark-sparkbuttoncontrast.md) |
| 0.45 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.45 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.46 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.46 | 1 | [Input](antd-input.md) |
| 0.46 | 1 | [Anchor](antd-anchor.md) |
| 0.46 | 1 | [IconToggleButton](../leboncoin-spark-android/spark-icontogglebutton.md) |
| 0.46 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.46 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.47 | 1 | [SparkRangeSlider](../leboncoin-spark-android/spark-sparkrangeslider.md) |
| 0.47 | 1 | [SparkTab](../leboncoin-spark-android/spark-sparktab.md) |
| 0.47 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |
| 0.47 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.47 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.47 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.47 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.47 | 1 | [Card · spark](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.47 | 1 | [Tag.CheckableTag](antd-tag-checkabletag.md) |
| 0.47 | 1 | [Dropdown](antd-dropdown.md) |
| 0.47 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.48 | 2 | [FilledIconToggleButton](../leboncoin-spark-android/spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](../leboncoin-spark-android/spark-filledtonalicontogglebutton.md) |
| 0.48 | 1 | [OutlinedIconToggleButton](../leboncoin-spark-android/spark-outlinedicontogglebutton.md) |
| 0.48 | 1 | [Tag](antd-tag.md) |
| 0.48 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.48 | 1 | [SparkButtonSuccess](../leboncoin-spark-android/spark-sparkbuttonsuccess.md) |
| 0.48 | 1 | [SparkButtonTertiary](../leboncoin-spark-android/spark-sparkbuttontertiary.md) |
| 0.48 | 1 | [Card · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.48 | 1 | [Card · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.48 | 1 | [ButtonFilled](../leboncoin-spark-android/spark-buttonfilled.md) |
| 0.48 | 1 | [SparkButtonBoost](../leboncoin-spark-android/spark-sparkbuttonboost.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/switch/index.tsx`
- Read on 2026-12-02
- Fingerprint `7ebace4cead5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
