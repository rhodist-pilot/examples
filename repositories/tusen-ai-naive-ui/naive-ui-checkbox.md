---
component: tusen-ai/naive-ui#src/checkbox/src/Checkbox.tsx:Checkbox
name: Checkbox
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 64.36
dimensions:
  accessibility: 0.8636
  api-design: 0.7219
  code-quality: 0.8235
  composition: 0.3
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7614
  resilience: 0.8571
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - form-integration
  - input-documentation
  - semantic-elements
  - semver-compliance
  - simple-functions
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/switch/src/Switch.tsx:Switch
  - tusen-ai/naive-ui#src/legacy-transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/transfer/src/TransferListItem.tsx:TransferListItem
  - tusen-ai/naive-ui#src/legacy-transfer/src/TransferListItem.tsx:TransferListItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 955040fdad1b
---

# Checkbox

[← all components](../../README.md) · 64.4 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Checkbox"]{0.864, 1.000, 0.722, 0.143, 0.000, 0.761, 0.824, 1.000, 0.857, 0.300, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 · 1 could not be checked | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 72% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 76% |
| Code Quality | 0.08 | 70% | 7 of 8 | 82% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 86% |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, checked, defaultChecked, value, disabled, indeterminate, label, focusable, checkedValue, uncheckedValue, onUpdate:checked, onUpdateChecked, privateInsideTable, onChange. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 35 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 43% | Every input declares its type. | Add types to every public input. Untyped: size, checked, defaultChecked, value, disabled, onUpdate:checked, onUpdateChecked, onChange. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                             onKeyup onKeydown  ·  role="checkbox"  ·  aria-checked="(dynamic)"  ·  aria-labelledby="(dynamic)"
└─ div
   └─ div
      ├─ NIconSwitchTransition
      └─ div
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NIconSwitchTransition | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Switch: [0.82, 0.38]
    Transfer · naive-ui: [0.37, 0.25]
    Transfer · naive-ui: [0.31, 0.10]
    TransferListItem · naive-ui: [0.22, 0.56]
    TransferListItem · naive-ui: [0.20, 0.77]
    DropdownMenu: [0.14, 0.49]
    Carousel: [0.08, 0.14]
    TransferHeader: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [Switch](naive-ui-switch.md) |
| 0.44 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.45 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.46 | 1 | [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.46 | 1 | [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.46 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.47 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.47 | 1 | [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.47 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.47 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.47 | 1 | [Progress](naive-ui-progress.md) |
| 0.47 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.47 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.48 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.48 | 1 | [TabGroup](../tailwindlabs-headlessui/headlessui-vue-tabgroup.md) |
| 0.48 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.48 | 1 | [FilterMenu](naive-ui-filtermenu.md) |
| 0.48 | 1 | [Badge](naive-ui-badge.md) |
| 0.48 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.48 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.48 | 1 | [ComboboxInput](../tailwindlabs-headlessui/headlessui-vue-comboboxinput.md) |
| 0.48 | 1 | [FloatButton](naive-ui-floatbutton.md) |
| 0.48 | 1 | [Statistic](naive-ui-statistic.md) |
| 0.48 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.48 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.48 | 1 | [Month](naive-ui-month.md) |
| 0.49 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.49 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.49 | 1 | [NzCardMeta](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardmeta.md) |
| 0.49 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.49 | 1 | [TreeNodeContent](naive-ui-treenodecontent.md) |
| 0.49 | 1 | [Close](naive-ui-close.md) |
| 0.49 | 1 | [Time](naive-ui-time.md) |
| 0.49 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.49 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.49 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.49 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.49 | 1 | [Tag](naive-ui-tag.md) |
| 0.49 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.49 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |

## Where these numbers came from

- Source: `src/checkbox/src/Checkbox.tsx`
- Read on 2026-12-02
- Fingerprint `955040fdad1b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
