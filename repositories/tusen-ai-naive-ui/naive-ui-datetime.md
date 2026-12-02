---
component: tusen-ai/naive-ui#src/date-picker/src/panel/datetime.tsx:Datetime
name: Datetime
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 64.94
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9368
  composition: 0.75
  dependencies: 1
  documentation: 0.2
  i18n: null
  performance: 0.1818
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - semver-compliance
  - small-bundle
  - small-compressed-bundle
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/date-picker/src/panel/daterange.tsx:Daterange
  - tusen-ai/naive-ui#src/date-picker/src/panel/monthrange.tsx:Monthrange
  - tusen-ai/naive-ui#src/date-picker/src/panel/month.tsx:Month
  - tusen-ai/naive-ui#src/date-picker/src/panel/date.tsx:Date
  - tusen-ai/naive-ui#src/date-picker/src/panel/datetimerange.tsx:Datetimerange
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 54ac3fc4a569
---

# Datetime

[← all components](../../README.md) · 64.9 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Datetime
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Datetime"]{1.000, 1.000, 0.200, 0.000, 0.182, 0.937, 1.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 20%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 18%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 276349 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 38345 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/date-picker/src/panel/datetime.tsx:47` | `jsx-a11y/no-noninteractive-tabindex` | error | `tabIndex` should only be declared on interactive elements. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

20 elements, nested 4 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                               onKeydown onFocus
├─ div
│  ├─ NInput                      onBlur
│  └─ NTimePicker
├─ div
│  ├─ div
│  │  ├─ div
│  │  ├─ div
│  │  ├─ PanelHeader
│  │  ├─ div
│  │  └─ div
│  ├─ div
│  └─ div
├─ div                            conditionally rendered
├─ div                            conditionally rendered
│  ├─ div
│  └─ div
│     ├─ datePickerSlots.now      conditionally rendered
│     └─ datePickerSlots.confirm  conditionally rendered
└─ NBaseFocusDetector             onFocus
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **datePickerSlots.now** — Rhodist could not tell what kind of element \<datePickerSlots.now> is.
- (~) **datePickerSlots.confirm** — Rhodist could not tell what kind of element \<datePickerSlots.confirm> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NBaseFocusDetector | `../../../_internal` | _not audited_ |
| NInput | `../../../input` | _not audited_ |
| NTimePicker | `../../../time-picker` | _not audited_ |
| [PanelHeader](naive-ui-panelheader.md) | `./panelHeader` | 62.7 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Datetime
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Datetime: [0.93, 0.50] radius: 8, color: #1a7f37
    Daterange: [0.82, 0.50]
    Monthrange: [0.75, 0.10]
    Month: [0.56, 0.39]
    Date: [0.45, 0.16]
    Datetimerange: [0.38, 0.47]
    DatePicker: [0.29, 0.42]
    Message: [0.23, 0.14]
    Disclosure: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [Daterange](naive-ui-daterange.md) |
| 0.05 | 1 | [Monthrange](naive-ui-monthrange.md) |
| 0.09 | 1 | [Month](naive-ui-month.md) |
| 0.11 | 1 | [Date](naive-ui-date.md) |
| 0.13 | 1 | [Datetimerange](naive-ui-datetimerange.md) |
| 0.14 | 1 | [DatePicker](naive-ui-datepicker.md) |
| 0.16 | 1 | [Message](naive-ui-message.md) |
| 0.19 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.19 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.19 | 1 | [MainTable](naive-ui-maintable.md) |
| 0.19 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.20 | 1 | [FocusTrap](../tailwindlabs-headlessui/headlessui-react-focustrap.md) |
| 0.21 | 1 | [Result](naive-ui-result.md) |
| 0.21 | 1 | [DataTable](naive-ui-datatable.md) |
| 0.21 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.21 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.21 | 1 | [PopoverButton](../tailwindlabs-headlessui/headlessui-react-popoverbutton.md) |
| 0.21 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.21 | 1 | [TreeNode](naive-ui-treenode.md) |
| 0.22 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.22 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.22 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.22 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.22 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.22 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.22 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.22 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.22 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.23 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.23 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.23 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.23 | 1 | [Col](naive-ui-col.md) |
| 0.23 | 1 | [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.23 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.23 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.23 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.23 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.23 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/date-picker/src/panel/datetime.tsx`
- Read on 2026-12-02
- Fingerprint `54ac3fc4a569`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
