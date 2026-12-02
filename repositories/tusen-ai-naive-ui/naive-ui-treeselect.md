---
component: tusen-ai/naive-ui#src/tree-select/src/TreeSelect.tsx:TreeSelect
name: TreeSelect
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 56.78
dimensions:
  accessibility: null
  api-design: 0.5973
  code-quality: 0.7053
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.1818
  resilience: 0.6744
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.2222
findings: 18
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - deprecation-hygiene
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/cascader/src/Cascader.tsx:Cascader
  - tusen-ai/naive-ui#src/mention/src/Mention.tsx:Mention
  - tusen-ai/naive-ui#src/input-otp/src/InputOtp.tsx:InputOtp
  - tusen-ai/naive-ui#src/time-picker/src/TimePicker.tsx:TimePicker
  - tusen-ai/naive-ui#src/auto-complete/src/AutoComplete.tsx:AutoComplete
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3e5f645c7358
---

# TreeSelect

[← all components](../../README.md) · 56.8 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title TreeSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeSelect"]{1.000, 0.597, 0.143, 0.000, 0.182, 0.705, 1.000, 0.674, 1.000, 0.222, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 18%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 71% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 3 | 22%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Deprecations | Versioning & Stability | 0% | Every deprecated input is marked as deprecated and says what to use instead. | Annotate deprecated inputs and include migration guidance naming what to use instead: leafOnly. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 43 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, cascade, checkable, clearable, clearFilterAfterSelect, consistentMenuWidth, defaultShow, defaultValue, disabled, filterable, checkStrategy, loading, maxTagCount, multiple, showLine, showPath, separator, options, placeholder, placement, show, size, value, to, menuProps, virtualScroll, status, renderTag, ellipsisTagPopoverProps, renderLabel, renderPrefix, renderSuffix, nodeProps, watchProps, getChildren, onBlur, onFocus, onLoad, onUpdateShow, onUpdateValue, onUpdate:value, onUpdate:show, leafOnly. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'arrow' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 92 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 326436 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 45248 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1102 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 37% | Every input declares its type. | Add types to every public input. Untyped: defaultValue, disabled, checkStrategy, maxTagCount, options, placement, show, size, value, to, menuProps, status, renderTag, ellipsisTagPopoverProps, renderLabel, renderPrefix, renderSuffix, nodeProps, watchProps, getChildren, onBlur, onFocus, onLoad, onUpdateShow, onUpdateValue, onUpdate:value, onUpdate:show. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input defaults | API Design | 61% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/tree-select/src/TreeSelect.tsx:1004` | `jsx-a11y/no-noninteractive-tabindex` | error | `tabIndex` should only be declared on interactive elements. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ VBinder
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| VBinder | `vueuc` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TreeSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    Cascader: [0.82, 0.52]
    Mention: [0.46, 0.26]
    InputOtp: [0.42, 0.64]
    TimePicker: [0.37, 0.41]
    AutoComplete: [0.35, 0.45]
    Select: [0.31, 0.59]
    InputNumber: [0.15, 0.10]
    Transfer · naive-ui: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Cascader](naive-ui-cascader.md) |
| 0.30 | 1 | [Mention](naive-ui-mention.md) |
| 0.30 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.31 | 1 | [TimePicker](naive-ui-timepicker.md) |
| 0.32 | 1 | [AutoComplete](naive-ui-autocomplete.md) |
| 0.32 | 1 | [Select](naive-ui-select.md) |
| 0.35 | 1 | [InputNumber](naive-ui-inputnumber.md) |
| 0.37 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.37 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.40 | 1 | [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) |
| 0.41 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.41 | 1 | [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.41 | 1 | [DynamicInput](naive-ui-dynamicinput.md) |
| 0.41 | 1 | [ColorPicker](naive-ui-colorpicker.md) |
| 0.42 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.42 | 1 | [Slider](naive-ui-slider.md) |
| 0.42 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.42 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.42 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.42 | 1 | [Tabs](naive-ui-tabs.md) |
| 0.42 | 1 | [Rate](naive-ui-rate.md) |
| 0.43 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.43 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.43 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.44 | 1 | [Badge](naive-ui-badge.md) |
| 0.44 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.45 | 1 | [Calendar](naive-ui-calendar.md) |
| 0.45 | 1 | [Log](naive-ui-log.md) |
| 0.46 | 1 | [Progress](naive-ui-progress.md) |
| 0.46 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.46 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.46 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.46 | 1 | [PopselectPanel](naive-ui-popselectpanel.md) |
| 0.46 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.46 | 1 | [Split](naive-ui-split.md) |
| 0.46 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.46 | 1 | [ImagePreview](naive-ui-imagepreview.md) |
| 0.46 | 1 | [ImageGroup](naive-ui-imagegroup.md) |
| 0.47 | 1 | [Spin](naive-ui-spin.md) |
| 0.47 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |

## Where these numbers came from

- Source: `src/tree-select/src/TreeSelect.tsx`
- Read on 2026-12-02
- Fingerprint `3e5f645c7358`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
