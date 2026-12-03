---
component: ant-design/ant-design-icons#es/components/Icon.js:Icon
name: Icon
repository: ant-design/ant-design-icons
origin: installed
owner: null
ownerSource: null
version: 6.3.4
score: 64.97
dimensions:
  accessibility: 0.7273
  api-design: 0.6
  code-quality: 0.975
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.9286
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - semantic-elements
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design-icons#es/components/AntdIcon.js:Icon
  - ant-design/ant-design-icons#es/components/AntdIconLight.js:Icon
  - ant-design/x#es/sender/components/ActionButton.js:ActionButton
  - ant-design/x#es/thought-chain/Item.js:ThoughtChain.Item
  - ant-design/ant-design#components/flex/index.tsx:Flex
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 787d267329fa
---

# Icon

[← all components](../../README.md) · 65.0 · react · ant-design/ant-design-icons

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Icon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Icon"]{0.727, 1.000, 0.600, 0.000, 0.000, 0.929, 0.975, 1.000, 1.000, 0.333, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 7 | 73%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 93% |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, component, color, viewBox, spin, rotate, tabIndex, onClick, children. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className, component, color, viewBox, spin, rotate, tabIndex, onClick, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 33% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'component', 'color', 'spin', 'tabIndex', 'onClick', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/components/Icon.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span  text from i18n  ·  role="img"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **span** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Icon · ant-design/icons: [0.93, 0.50] radius: 8, color: #1a7f37
    Icon · ant-design/icons +1 tied: [0.82, 0.34]
    ActionButton: [0.30, 0.13]
    ThoughtChain.Item: [0.15, 0.10]
    Flex: [0.13, 0.90]
    AddButton: [0.12, 0.37]
    ScrollingList.NextButton +1 tied: [0.12, 0.69]
    ToastDescription +1 tied: [0.10, 0.47]
    SliderValue: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 2 | [Icon · @ant-design/icons](ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.30 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.33 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.33 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.33 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.33 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.33 | 2 | [ToastDescription](../mui-base-ui/base-ui-react-toastdescription.md), [ToastTitle](../mui-base-ui/base-ui-react-toasttitle.md) |
| 0.34 | 1 | [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) |
| 0.34 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.34 | 9 | [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md), [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md), [DialogViewport](../mui-base-ui/base-ui-react-dialogviewport.md), [MenuViewport](../mui-base-ui/base-ui-react-menuviewport.md), [MeterValue](../mui-base-ui/base-ui-react-metervalue.md), [PopoverViewport](../mui-base-ui/base-ui-react-popoverviewport.md) and 3 more |
| 0.34 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.34 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.34 | 1 | [NIcon](../tusen-ai-naive-ui/naive-ui-nicon.md) |
| 0.34 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.34 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.34 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.35 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.35 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.35 | 1 | [Input](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.35 | 1 | [FilterDropdownInput](../mui-base-ui/base-ui-react-filterdropdowninput.md) |
| 0.35 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.35 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.35 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.35 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.35 | 2 | [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md), [CollapsiblePanel](../mui-base-ui/base-ui-react-collapsiblepanel.md) |
| 0.35 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.35 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/components/Icon.js`
- Read on 2026-12-02
- Fingerprint `787d267329fa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
