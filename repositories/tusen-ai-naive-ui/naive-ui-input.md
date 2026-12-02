---
component: tusen-ai/naive-ui#src/input/src/Input.tsx:Input
name: Input
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 61.97
dimensions:
  accessibility: 1
  api-design: 0.5864
  code-quality: 0.6737
  composition: 0.5
  dependencies: 1
  documentation: 0.1541
  i18n: null
  performance: 0.3795
  resilience: 0.7647
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 20
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - form-integration
  - input-defaults
  - input-documentation
  - no-direct-markup
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/input-number/src/InputNumber.tsx:InputNumber
  - tusen-ai/naive-ui#src/auto-complete/src/AutoComplete.tsx:AutoComplete
  - tusen-ai/naive-ui#src/legacy-transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/dynamic-input/src/DynamicInput.tsx:DynamicInput
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 15ba32c68f2e
---

# Input

[← all components](../../README.md) · 62.0 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Input"]{1.000, 1.000, 0.586, 0.154, 0.000, 0.380, 0.674, 1.000, 0.765, 0.500, 0.333, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 59%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 15%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 38%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 76% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 51 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Markup written around the framework | Security | 0% | The component writes content through its framework, never straight into the render tree. | Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'clear-icon' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 146 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 127173 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1445 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 4% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, type, placeholder, defaultValue, value, disabled, size, rows, round, minlength, maxlength, clearable, autosize, pair, separator, readonly, passivelyActivated, showPasswordOn, stateful, autofocus, inputProps, resizable, showCount, loading, allowInput, renderCount, onMousedown, onKeydown, onKeyup, onInput, onFocus, onBlur, onClick, onChange, onClear, countGraphemes, status, onUpdate:value, onUpdateValue, attrSize, onInputBlur, onInputFocus, onDeactivate, onActivate, onWrapperFocus, onWrapperBlur, internalDeactivateOnEnter, internalForceFocus, internalLoadingBeforeSuffix. |
| Typed inputs | API Design | 31% | Every input declares its type. | Add types to every public input. Untyped: bordered, type, placeholder, defaultValue, value, disabled, size, rows, minlength, maxlength, autosize, showPasswordOn, inputProps, allowInput, renderCount, onMousedown, onKeydown, onKeyup, onInput, onFocus, onBlur, onClick, onChange, onClear, countGraphemes, status, onUpdate:value, onUpdateValue, textDecoration, onInputBlur, onInputFocus, onDeactivate, onActivate, onWrapperFocus, onWrapperBlur. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Compressed bundle size | Performance | 54% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19590 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Input defaults | API Design | 65% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/input/src/Input.tsx:29` | `no-unused-vars` | error | Identifier 'Fragment' is imported but never used. |
| `src/input/src/Input.tsx:1140` | `jsx-a11y/no-noninteractive-tabindex` | error | `tabIndex` should only be declared on interactive elements. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

21 elements, nested 5 deep: 2 interactive, 11 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                     onFocus onBlur onKeyup onKeydown
├─ div
│  ├─ $slots.prefix
│  ├─ NScrollbar        conditionally rendered
│  ├─ div               conditionally rendered
│  │  ├─ input          onBlur onFocus
│  │  ├─ div            conditionally rendered
│  │  │  └─ span
│  │  └─ div            conditionally rendered
│  └─ $slots.suffix     conditionally rendered
├─ span                 conditionally rendered
│  └─ $slots.separator
├─ div                  conditionally rendered
│  ├─ div
│  │  ├─ input          onBlur onFocus
│  │  └─ div            conditionally rendered
│  │     └─ span
│  └─ $slots.suffix
├─ div                  conditionally rendered
├─ div                  conditionally rendered
└─ WordCount            conditionally rendered
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **$slots.prefix** — Rhodist could not tell what kind of element <$slots.prefix> is.
- (~) **$slots.suffix** — Rhodist could not tell what kind of element <$slots.suffix> is.
- (~) **$slots.separator** — Rhodist could not tell what kind of element <$slots.separator> is.
- (~) **$slots.suffix** — Rhodist could not tell what kind of element <$slots.suffix> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [NScrollbar](naive-ui-nscrollbar.md) | `../../_internal` | 63.3 |
| [WordCount](naive-ui-wordcount.md) | `./WordCount` | 70.6 |

## How it compares

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Input: [0.93, 0.50] radius: 8, color: #1a7f37
    InputNumber: [0.82, 0.10]
    AutoComplete: [0.38, 0.27]
    Transfer · naive-ui: [0.37, 0.44]
    Transfer · naive-ui: [0.26, 0.35]
    DynamicInput: [0.20, 0.36]
    TreeSelect: [0.12, 0.29]
    Mention: [0.11, 0.18]
    InputOtp: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.50 | 1 | [InputNumber](naive-ui-inputnumber.md) |
| 0.56 | 1 | [AutoComplete](naive-ui-autocomplete.md) |
| 0.56 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.58 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.59 | 1 | [DynamicInput](naive-ui-dynamicinput.md) |
| 0.60 | 1 | [TreeSelect](naive-ui-treeselect.md) |
| 0.60 | 1 | [Mention](naive-ui-mention.md) |
| 0.61 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.62 | 1 | [TimePicker](naive-ui-timepicker.md) |
| 0.62 | 1 | [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) |
| 0.62 | 1 | [Select](naive-ui-select.md) |
| 0.62 | 1 | [Cascader](naive-ui-cascader.md) |
| 0.62 | 1 | [Slider](naive-ui-slider.md) |
| 0.63 | 1 | [SelectMenu](naive-ui-selectmenu.md) |
| 0.63 | 1 | [Selection](naive-ui-selection.md) |
| 0.64 | 1 | [Switch](naive-ui-switch.md) |
| 0.64 | 1 | [Tabs](naive-ui-tabs.md) |
| 0.65 | 1 | [Rate](naive-ui-rate.md) |
| 0.65 | 1 | [TreeNodeSwitcher](naive-ui-treenodeswitcher.md) |
| 0.65 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.66 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.66 | 1 | [TreeNodeContent](naive-ui-treenodecontent.md) |
| 0.66 | 1 | [Calendar](naive-ui-calendar.md) |
| 0.66 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.66 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.66 | 1 | [Notification](naive-ui-notification.md) |
| 0.67 | 1 | [DynamicTags](naive-ui-dynamictags.md) |
| 0.67 | 1 | [Statistic](naive-ui-statistic.md) |
| 0.67 | 1 | [FilterMenu](naive-ui-filtermenu.md) |
| 0.67 | 2 | [NButton](naive-ui-nbutton.md), [XButton](naive-ui-xbutton.md) |
| 0.67 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.67 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.67 | 1 | [Checkbox](naive-ui-checkbox.md) |
| 0.67 | 1 | [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.67 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.67 | 1 | [TransferListItem](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.67 | 1 | [ButtonToggle](../leboncoin-spark-android/spark-catalog-buttontoggle.md) |
| 0.67 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.68 | 1 | [MenuOptionContent](naive-ui-menuoptioncontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/input/src/Input.tsx`
- Read on 2026-12-02
- Fingerprint `15ba32c68f2e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
