---
component: tusen-ai/naive-ui#src/color-picker/src/ColorInputUnit.tsx:ColorInputUnit
name: ColorInputUnit
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 60.49
dimensions:
  accessibility: null
  api-design: 0.7143
  code-quality: 0.9368
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.3702
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/equation/src/Equation.tsx:Equation
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu-inline-child.component.ts:NzSubmenuInlineChild
  - tusen-ai/naive-ui#src/dropdown/src/DropdownGroup.tsx:DropdownGroup
  - tusen-ai/naive-ui#src/dropdown/src/DropdownOption.tsx:DropdownOption
  - tusen-ai/naive-ui#src/data-table/src/TableParts/SelectionMenu.tsx:SelectionMenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3ab4ad7fba78
---

# ColorInputUnit

[← all components](../../README.md) · 60.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ColorInputUnit
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ColorInputUnit"]{1.000, 0.714, 0.143, 0.000, 0.370, 0.937, 1.000, 0.667, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 37%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: label, value, showAlpha, onUpdateValue. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'onUpdateValue', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 131324 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: value, onUpdateValue. |
| Compressed bundle size | Performance | 52% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 20112 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NInput
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NInput | `../../input` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ColorInputUnit
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ColorInputUnit: [0.93, 0.50] radius: 8, color: #1a7f37
    Equation: [0.82, 0.54]
    NzSubmenuInlineChild: [0.33, 0.90]
    DropdownGroup: [0.22, 0.53]
    DropdownOption: [0.20, 0.46]
    SelectionMenu: [0.15, 0.63]
    ListyWithForwardRef: [0.09, 0.71]
    FilterButton: [0.08, 0.49]
    AnchorAdapter: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [Equation](naive-ui-equation.md) |
| 0.17 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.18 | 1 | [DropdownGroup](naive-ui-dropdowngroup.md) |
| 0.18 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.19 | 1 | [SelectionMenu](naive-ui-selectionmenu.md) |
| 0.19 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.19 | 1 | [FilterButton](naive-ui-filterbutton.md) |
| 0.19 | 1 | [AnchorAdapter](naive-ui-anchoradapter.md) |
| 0.19 | 1 | [TsConfigProvider](naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.19 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.20 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.20 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.20 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.20 | 4 | [FormItemCol](naive-ui-formitemcol.md), [FormItemGridItem](naive-ui-formitemgriditem.md), [FormItemRow](naive-ui-formitemrow.md), [Tooltip](naive-ui-tooltip.md) |
| 0.20 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-react-radiogroupoption.md) |
| 0.20 | 1 | [BaseAnchor](naive-ui-baseanchor.md) |
| 0.20 | 1 | [NavigationMenuItem](../mui-base-ui/base-ui-react-navigationmenuitem.md) |
| 0.20 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.20 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.20 | 1 | [NzFormItemFeedbackIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.20 | 1 | [UploadProgress](naive-ui-uploadprogress.md) |
| 0.20 | 1 | [SliderTooltip](../ant-design-ant-design/antd-slidertooltip.md) |
| 0.20 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.20 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.21 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.21 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.21 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.21 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |
| 0.21 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.21 | 1 | [NModalEnvironment](naive-ui-nmodalenvironment.md) |
| 0.21 | 1 | [Menu.Separator](../leboncoin-spark-web/spark-ui-components-menu-separator.md) |
| 0.21 | 1 | [Time](naive-ui-time.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/color-picker/src/ColorInputUnit.tsx`
- Read on 2026-12-02
- Fingerprint `3ab4ad7fba78`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
