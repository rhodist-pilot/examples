---
component: ant-design/ant-design#components/float-button/FloatButtonGroup.tsx:FloatButtonGroup
name: FloatButtonGroup
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.22
dimensions:
  accessibility: 0.6667
  api-design: 0.7381
  code-quality: 0.831
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.4286
  security: 1
  testing: 0.6769
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - keyboard-operability
  - null-tolerance
  - simple-functions
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/notification/PurePanel.tsx:PurePanel
  - mui/base-ui#accordion/item/AccordionItem.mjs:AccordionItem
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItem.tsx:Combobox.Item
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownItem.tsx:Dropdown.Item
  - radix-ui/primitives#packages/react/announce/src/announce.tsx:Announce
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3bc82b5cd83c
---

# FloatButtonGroup

[← all components](../../README.md) · 69.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FloatButtonGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FloatButtonGroup"]{0.667, 1.000, 0.738, 0.143, 0.677, 0.500, 0.831, 1.000, 0.000, 0.429, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 74% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 83% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 43%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, trigger, open, onOpenChange, closeIcon, children, placement. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 43% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 50% | No function in the component is too complex to follow. | The most complex function scores 20 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input naming | API Design | 67% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: closeIcon (slot). |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/float-button/FloatButtonGroup.tsx:180` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'triggerOpen' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
GroupContext.Provider
└─ div                       text from computed
   ├─ CSSMotion              text from computed  ·  when isMenuMode is true
   └─ GroupContext.Provider  when isMenuMode is true
      └─ FloatButton         aria-label="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **FloatButton** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CSSMotion | `@rc-component/motion` | _not audited_ |
| [FloatButton](antd-floatbutton.md) | `./FloatButton` | 69.5 |
| GroupContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title FloatButtonGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FloatButtonGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    PurePanel · antd: [0.82, 0.59]
    AccordionItem: [0.46, 0.39]
    Combobox.Item +1 tied: [0.21, 0.74]
    Announce: [0.18, 0.76]
    DrawerViewport: [0.16, 0.27]
    Popover: [0.15, 0.67]
    Avatar.Group: [0.12, 0.63]
    ToastProvider: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.38 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.39 | 2 | [Combobox.Item](../leboncoin-spark-web/spark-ui-components-combobox-item.md), [Dropdown.Item](../leboncoin-spark-web/spark-ui-components-dropdown-item.md) |
| 0.39 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.39 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.39 | 1 | [Popover](antd-popover.md) |
| 0.39 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.39 | 1 | [ToastProvider](../leboncoin-spark-web/spark-ui-components-toastprovider.md) |
| 0.39 | 1 | [Button.Group](antd-button-group.md) |
| 0.39 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.39 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.39 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.40 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.40 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.40 | 1 | [Result](antd-result.md) |
| 0.40 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.40 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.40 | 1 | [EllipsisTooltip](antd-ellipsistooltip.md) |
| 0.40 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.40 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.40 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.40 | 1 | [Cell](antd-cell.md) |
| 0.40 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.40 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.40 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.41 | 1 | [Slider](antd-slider.md) |
| 0.41 | 1 | [Input.Search](antd-input-search.md) |
| 0.41 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.41 | 1 | [Affix](antd-affix.md) |
| 0.41 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.41 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.41 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.41 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.41 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.41 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.41 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.41 | 1 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/float-button/FloatButtonGroup.tsx`
- Read on 2026-12-02
- Fingerprint `3bc82b5cd83c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
