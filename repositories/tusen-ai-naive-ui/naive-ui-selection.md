---
component: tusen-ai/naive-ui#src/_internal/selection/src/Selection.tsx:Selection
name: Selection
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 55.27
dimensions:
  accessibility: null
  api-design: 0.6641
  code-quality: 0.6686
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.3028
  resilience: 0.8286
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/form/src/FormItem.tsx:FormItem
  - tusen-ai/naive-ui#src/input-number/src/InputNumber.tsx:InputNumber
  - tusen-ai/naive-ui#src/input-otp/src/InputOtp.tsx:InputOtp
  - tusen-ai/naive-ui#src/legacy-transfer/src/TransferFilter.tsx:TransferFilter
  - tusen-ai/naive-ui#src/data-table/src/TableParts/ExpandTrigger.tsx:ExpandTrigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ebf97e7368cf
---

# Selection

[← all components](../../README.md) · 55.3 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Selection
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Selection"]{1.000, 0.664, 0.000, 0.000, 0.303, 0.669, 1.000, 0.829, 0.625, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 66%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 30%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 36 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, bordered, active, pattern, placeholder, selectedOption, selectedOptions, labelField, valueField, multiple, filterable, clearable, disabled, size, loading, autofocus, showArrow, inputProps, focused, renderTag, onKeydown, onClick, onBlur, onFocus, onDeleteOption, maxTagCount, ellipsisTagPopoverProps, onClear, onPatternInput, onPatternFocus, onPatternBlur, renderLabel, status, inlineThemeDisabled, ignoreComposition, onResize. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'arrow' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 53 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 166582 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 998 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Compressed bundle size | Performance | 33% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 23907 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 44% | Every input declares its type. | Add types to every public input. Untyped: bordered, selectedOption, selectedOptions, size, inputProps, renderTag, onKeydown, onClick, onBlur, onFocus, onDeleteOption, maxTagCount, ellipsisTagPopoverProps, onClear, onPatternInput, onPatternFocus, onPatternBlur, renderLabel, status, onResize. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/_internal/selection/src/Selection.tsx:27` | `no-unused-vars` | error | Identifier 'Fragment' is imported but never used. |
| `src/_internal/selection/src/Selection.tsx:609` | `vue/no-dupe-keys` | error | Duplicate key 'renderLabel'. May cause name collision in script or template tag. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div     onKeydown
├─ div  conditionally rendered
└─ div  conditionally rendered
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Selection
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Selection: [0.93, 0.50] radius: 8, color: #1a7f37
    FormItem: [0.82, 0.63]
    InputNumber: [0.39, 0.38]
    InputOtp: [0.28, 0.62]
    TransferFilter · naive-ui: [0.25, 0.71]
    ExpandTrigger: [0.24, 0.76]
    AutoComplete: [0.22, 0.53]
    Watermark: [0.16, 0.90]
    TreeSelect: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.47 | 1 | [InputNumber](naive-ui-inputnumber.md) |
| 0.47 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.47 | 1 | [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) |
| 0.47 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.47 | 1 | [AutoComplete](naive-ui-autocomplete.md) |
| 0.47 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.48 | 1 | [TreeSelect](naive-ui-treeselect.md) |
| 0.48 | 1 | [Spin](naive-ui-spin.md) |
| 0.48 | 1 | [FocusDetector](naive-ui-focusdetector.md) |
| 0.49 | 1 | [SelectMenu](naive-ui-selectmenu.md) |
| 0.49 | 1 | [Badge](naive-ui-badge.md) |
| 0.49 | 2 | [NButton](naive-ui-nbutton.md), [XButton](naive-ui-xbutton.md) |
| 0.49 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.49 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.49 | 1 | [Log](naive-ui-log.md) |
| 0.49 | 1 | [Progress](naive-ui-progress.md) |
| 0.49 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.49 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.49 | 1 | [Clear](naive-ui-clear.md) |
| 0.49 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.49 | 1 | [Suffix](naive-ui-suffix.md) |
| 0.50 | 1 | [ToggleBar](naive-ui-togglebar.md) |
| 0.50 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.50 | 1 | [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) |
| 0.50 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.50 | 1 | [Step](naive-ui-step.md) |
| 0.50 | 1 | [Col](naive-ui-col.md) |
| 0.50 | 1 | [Affix](naive-ui-affix.md) |
| 0.50 | 1 | [CascaderMenu](naive-ui-cascadermenu.md) |
| 0.51 | 1 | [Row](naive-ui-row.md) |
| 0.51 | 1 | [WaMutationObserver](../shoelace-style-webawesome/awesome-me-webawesome-wamutationobserver.md) |
| 0.51 | 1 | [Steps](naive-ui-steps.md) |
| 0.51 | 1 | [Result](naive-ui-result.md) |
| 0.51 | 1 | [Time](naive-ui-time.md) |
| 0.51 | 1 | [ToggleButton](naive-ui-togglebutton.md) |
| 0.51 | 1 | [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.51 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.51 | 1 | [ConfigProvider](naive-ui-configprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/_internal/selection/src/Selection.tsx`
- Read on 2026-12-02
- Fingerprint `ebf97e7368cf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
