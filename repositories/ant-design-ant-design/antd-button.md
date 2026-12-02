---
component: ant-design/ant-design#components/button/Button.tsx:Button
name: Button
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 82.32
dimensions:
  accessibility: 1
  api-design: 0.8889
  code-quality: 0.6685
  composition: 0.75
  dependencies: 1
  documentation: 0.3125
  i18n: 1
  performance: 0.5
  resilience: 0.6667
  security: 0.8696
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - few-todos
  - input-defaults
  - input-documentation
  - lint-compliance
  - simple-functions
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-web#packages/components/src/input/InputClearButton.tsx:InputGroup.ClearButton
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxClearButton.tsx:Combobox.ClearButton
  - tailwindlabs/headlessui#playgrounds/react/components/button.tsx:Button
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-close.component.ts:NzModalClose
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fb9b8d0de60a
---

# Button

[← all components](../../README.md) · 82.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Button"]{1.000, 1.000, 0.889, 0.313, 0.908, 0.500, 0.668, 1.000, 1.000, 0.667, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 2 of 7 | 31%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 8 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: href, htmlType, autoInsertSpace. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 66 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Lint violations | Code Quality | 40% | The component's code meets the organization's lint rules. | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Deferred work | Code Quality | 60% | The component's source records little deferred work in comments. | Resolve or file issues for the 2 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/button/Button.tsx:272` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a missing dependency: 'setInnerLoading' |
| `components/button/Button.tsx:279` | `react/exhaustive-deps` | error | React Hook useEffect contains a call to setState. Without a list of dependencies, this can lead to an infinite chain of updates. |
| `components/button/Button.tsx:296` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'autoFocus' |
| `components/button/Button.tsx:310` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'props' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button      text from prop
└─ Compact  when compactItemClassnames is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Compact | `./style/compact` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [NormalCancelBtn](antd-normalcancelbtn.md) | 58.5 |
| [NormalOkBtn](antd-normalokbtn.md) | 58.5 |
| [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) | 59.3 |
| [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) | 60.8 |
| [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) | 61.9 |
| [Overlay](antd-components-popconfirm-purepanel-overlay.md) | 68.0 |
| [FloatButton](antd-floatbutton.md) | 69.5 |
| [PickerButton](antd-pickerbutton.md) | 69.7 |
| [ActionButton](antd-actionbutton.md) | 71.8 |

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    InputGroup.ClearButton: [0.82, 0.52]
    Combobox.ClearButton: [0.77, 0.45]
    Button · playground-react: [0.38, 0.10]
    NzModalClose: [0.22, 0.52]
    CopyCodeButton: [0.21, 0.10]
    AddButton: [0.14, 0.15]
    IconButton: [0.12, 0.31]
    Button · playground-vue: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.23 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.26 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.28 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.28 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.28 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.28 | 1 | [IconButton](../leboncoin-spark-web/spark-ui-components-iconbutton.md) |
| 0.29 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.29 | 1 | [CollapsibleTrigger](../radix-ui-primitives/radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.29 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.29 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.29 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.30 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.31 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.31 | 1 | [Steps](antd-components-steps-index-steps.md) |
| 0.32 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.32 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.33 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.33 | 1 | [Chip.ClearButton](../leboncoin-spark-web/spark-ui-components-chip-clearbutton.md) |
| 0.33 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.33 | 1 | [Textarea](../leboncoin-spark-web/spark-ui-components-textarea.md) |
| 0.33 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.33 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.33 | 1 | [NzTextCopy](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) |
| 0.34 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.34 | 1 | [PickerButton](antd-pickerbutton.md) |
| 0.34 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.34 | 1 | [PanelPresets](antd-panelpresets.md) |
| 0.34 | 1 | [Label](../leboncoin-spark-web/spark-ui-components-label.md) |
| 0.34 | 1 | [TabItemViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.34 | 1 | [Mentions](antd-mentions.md) |
| 0.34 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.34 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.34 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.35 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.35 | 2 | [MenubarTrigger](../huntabyte-bits-ui/bits-ui-menubartrigger.md), [SelectTrigger](../huntabyte-bits-ui/bits-ui-selecttrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/button/Button.tsx`
- Read on 2026-12-02
- Fingerprint `fb9b8d0de60a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
