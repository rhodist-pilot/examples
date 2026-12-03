---
component: tusen-ai/naive-ui#src/popselect/src/PopselectPanel.tsx:PopselectPanel
name: PopselectPanel
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 61.25
dimensions:
  accessibility: null
  api-design: 0.6083
  code-quality: 0.825
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.8
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/dynamic-tags/src/DynamicTags.tsx:DynamicTags
  - tusen-ai/naive-ui#src/color-picker/src/ColorInputUnit.tsx:ColorInputUnit
  - tusen-ai/naive-ui#src/notification/src/NotificationProvider.tsx:NotificationProvider
  - tusen-ai/naive-ui#src/tabs/src/TabsButton.tsx:TabsButton
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu-inline-child.component.ts:NzSubmenuInlineChild
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: db22f27b65a5
---

# PopselectPanel

[← all components](../../README.md) · 61.3 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title PopselectPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PopselectPanel"]{1.000, 0.608, 0.143, 0.000, 0.500, 0.825, 1.000, 0.800, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 61%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 80% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: multiple, value, cancelable, options, size, scrollable, onUpdate:value, onUpdateValue, onMouseenter, onMouseleave, renderLabel, showCheckmark, nodeProps, virtualScroll, onChange. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'action' was added shipped as a patch bump; slot 'empty' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump; slot 'header' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 30% | No function in the component is too complex to follow. | The most complex function scores 24 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Typed inputs | API Design | 33% | Every input declares its type. | Add types to every public input. Untyped: value, options, size, onUpdate:value, onUpdateValue, onMouseenter, onMouseleave, renderLabel, nodeProps, onChange. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 107515 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NInternalSelectMenu
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NInternalSelectMenu | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PopselectPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopselectPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    DynamicTags: [0.82, 0.38]
    ColorInputUnit: [0.47, 0.49]
    NotificationProvider: [0.21, 0.67]
    TabsButton: [0.18, 0.56]
    NzSubmenuInlineChild: [0.12, 0.90]
    NScrollbar: [0.09, 0.52]
    DropdownOption: [0.08, 0.45]
    Time: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.34 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.37 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.37 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.38 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.38 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.38 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.38 | 1 | [Time](naive-ui-time.md) |
| 0.38 | 1 | [Transfer](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.38 | 1 | [CheckboxGroup](naive-ui-checkboxgroup.md) |
| 0.38 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.38 | 1 | [ColorPicker](naive-ui-colorpicker.md) |
| 0.39 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.39 | 1 | [Equation](naive-ui-equation.md) |
| 0.39 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.39 | 1 | [Popconfirm](naive-ui-popconfirm.md) |
| 0.39 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.39 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.39 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.39 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.39 | 1 | [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.39 | 1 | [Popselect](naive-ui-popselect.md) |
| 0.39 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.40 | 1 | [Suffix](naive-ui-suffix.md) |
| 0.40 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.40 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.40 | 1 | [NzTreeNodeSwitcher](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeswitcher.md) |
| 0.40 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.40 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.40 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.40 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.40 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.40 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.40 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.40 | 2 | [Document · next](../vercel-next-js/next-document.md), [Document · next](../vercel-next-js/next-document.md) |
| 0.40 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.40 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-react-radiogroupoption.md) |
| 0.40 | 1 | [PanelHeader](naive-ui-panelheader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/popselect/src/PopselectPanel.tsx`
- Read on 2026-12-02
- Fingerprint `db22f27b65a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
