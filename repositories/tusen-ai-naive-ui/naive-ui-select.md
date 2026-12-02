---
component: tusen-ai/naive-ui#src/select/src/Select.tsx:Select
name: Select
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 57.88
dimensions:
  accessibility: null
  api-design: 0.6029
  code-quality: 0.7368
  composition: 1
  dependencies: 1
  documentation: 0.148
  i18n: null
  performance: 0.1818
  resilience: 0.7143
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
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
  - tusen-ai/naive-ui#src/tree-select/src/TreeSelect.tsx:TreeSelect
  - tusen-ai/naive-ui#src/cascader/src/Cascader.tsx:Cascader
  - tusen-ai/naive-ui#src/time-picker/src/TimePicker.tsx:TimePicker
  - tusen-ai/naive-ui#src/mention/src/Mention.tsx:Mention
  - tusen-ai/naive-ui#src/input-number/src/InputNumber.tsx:InputNumber
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ed9ca59a80ac
---

# Select

[← all components](../../README.md) · 57.9 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Select
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Select"]{1.000, 0.603, 0.148, 0.000, 0.182, 0.737, 1.000, 0.714, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 15%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 18%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 74% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 71% |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 56 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'action' was added shipped as a patch bump; slot 'arrow' was added shipped as a patch bump; slot 'empty' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump; slot 'header' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 120 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 242424 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 34695 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1112 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 2% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: to, bordered, clearable, clearCreatedOptionsOnClear, clearFilterAfterSelect, options, defaultValue, keyboard, value, placeholder, menuProps, multiple, size, menuSize, filterable, disabled, remote, loading, filter, placement, widthMode, tag, onCreate, fallbackOption, show, showArrow, maxTagCount, ellipsisTagPopoverProps, consistentMenuWidth, virtualScroll, labelField, valueField, childrenField, renderLabel, renderOption, renderTag, onUpdate:value, inputProps, nodeProps, ignoreComposition, showOnFocus, onUpdateValue, onBlur, onClear, onFocus, onScroll, onSearch, onUpdateShow, onUpdate:show, displayDirective, resetMenuOnOptionsChange, status, showCheckmark, scrollbarProps, items. |
| Typed inputs | API Design | 38% | Every input declares its type. | Add types to every public input. Untyped: to, bordered, options, defaultValue, value, menuProps, size, menuSize, disabled, filter, placement, onCreate, fallbackOption, show, maxTagCount, ellipsisTagPopoverProps, renderLabel, renderOption, renderTag, onUpdate:value, inputProps, nodeProps, onUpdateValue, onBlur, onClear, onFocus, onScroll, onSearch, onUpdateShow, onUpdate:show, displayDirective, status, scrollbarProps, onChange, items. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input defaults | API Design | 64% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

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
    title Select
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Select: [0.93, 0.50] radius: 8, color: #1a7f37
    TreeSelect: [0.82, 0.43]
    Cascader: [0.76, 0.44]
    TimePicker: [0.58, 0.36]
    Mention: [0.43, 0.23]
    InputNumber: [0.35, 0.10]
    AutoComplete: [0.33, 0.39]
    InputOtp: [0.17, 0.54]
    Transfer · naive-ui: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [TreeSelect](naive-ui-treeselect.md) |
| 0.33 | 1 | [Cascader](naive-ui-cascader.md) |
| 0.36 | 1 | [TimePicker](naive-ui-timepicker.md) |
| 0.38 | 1 | [Mention](naive-ui-mention.md) |
| 0.40 | 1 | [InputNumber](naive-ui-inputnumber.md) |
| 0.40 | 1 | [AutoComplete](naive-ui-autocomplete.md) |
| 0.42 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.44 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.45 | 1 | [DynamicInput](naive-ui-dynamicinput.md) |
| 0.45 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.47 | 1 | [ColorPicker](naive-ui-colorpicker.md) |
| 0.47 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.48 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.49 | 1 | [Rate](naive-ui-rate.md) |
| 0.50 | 1 | [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) |
| 0.50 | 1 | [PopselectPanel](naive-ui-popselectpanel.md) |
| 0.50 | 1 | [Slider](naive-ui-slider.md) |
| 0.51 | 1 | [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.51 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.51 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.51 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.51 | 1 | [Tabs](naive-ui-tabs.md) |
| 0.52 | 1 | [FilterMenu](naive-ui-filtermenu.md) |
| 0.52 | 1 | [CheckboxGroup](naive-ui-checkboxgroup.md) |
| 0.52 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.52 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.52 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.53 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.53 | 1 | [Selection](naive-ui-selection.md) |
| 0.53 | 1 | [Clear](naive-ui-clear.md) |
| 0.53 | 1 | [Badge](naive-ui-badge.md) |
| 0.53 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.54 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.54 | 1 | [Split](naive-ui-split.md) |
| 0.54 | 1 | [Log](naive-ui-log.md) |
| 0.54 | 1 | [ImagePreview](naive-ui-imagepreview.md) |
| 0.54 | 1 | [Pagination](naive-ui-pagination.md) |
| 0.54 | 1 | [Suffix](naive-ui-suffix.md) |
| 0.54 | 1 | [Calendar](naive-ui-calendar.md) |
| 0.54 | 1 | [Progress](naive-ui-progress.md) |

## Where these numbers came from

- Source: `src/select/src/Select.tsx`
- Read on 2026-12-02
- Fingerprint `ed9ca59a80ac`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
