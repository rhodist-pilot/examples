---
component: tusen-ai/naive-ui#src/scrollbar/src/Scrollbar.tsx:NScrollbar
name: NScrollbar
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 63.3
dimensions:
  accessibility: null
  api-design: 0.7064
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.741
  resilience: 0.7143
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.25
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - migration-tooling
  - semver-compliance
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/dropdown/src/DropdownOption.tsx:DropdownOption
  - tusen-ai/naive-ui#src/dropdown/src/DropdownGroup.tsx:DropdownGroup
  - tusen-ai/naive-ui#src/time/src/Time.ts:Time
  - react-component/listy#es/List.js:ListyWithForwardRef
  - tusen-ai/naive-ui#src/data-table/src/HeaderButton/FilterButton.tsx:FilterButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: "121983175429"
---

# NScrollbar

[← all components](../../README.md) · 63.3 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title NScrollbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NScrollbar"]{1.000, 0.706, 0.143, 0.000, 0.741, 1.000, 1.000, 0.714, 0.750, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 71% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 3 | 25%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: trigger, xScrollable, onScroll, contentClass, contentStyle, yPlacement, xPlacement. |
| Migration tooling | Versioning & Stability | 0% | A breaking change comes with a tool that migrates a consumer's code. | Provide automated migration tooling — a codemod or transform — so consumers can update mechanically rather than by hand. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: input 'size' was removed shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 29% | Every input declares its type. | Add types to every public input. Untyped: trigger, onScroll, contentStyle, yPlacement, xPlacement. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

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
NScrollbar
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [NScrollbar](naive-ui-nscrollbar.md) | `../../_internal` | 63.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Monthrange](naive-ui-monthrange.md) | 53.8 |
| [SelectMenu](naive-ui-selectmenu.md) | 55.1 |
| [Panel](naive-ui-panel.md) | 58.1 |
| [CascaderSubmenu](naive-ui-cascadersubmenu.md) | 58.2 |
| [Transfer](naive-ui-src-transfer-src-transfer-transfer.md) | 58.2 |
| [BodyWrapper](naive-ui-bodywrapper.md) | 58.3 |
| [NotificationContainer](naive-ui-notificationcontainer.md) | 59.6 |
| [FilterMenu](naive-ui-filtermenu.md) | 59.8 |
| [Month](naive-ui-month.md) | 61.9 |
| [Input](naive-ui-input.md) | 62.0 |
| [BaseAnchor](naive-ui-baseanchor.md) | 63.2 |
| [NScrollbar](naive-ui-nscrollbar.md) | 63.3 |
| [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) | 63.6 |
| [Log](naive-ui-log.md) | 63.9 |
| [TransferList](naive-ui-src-transfer-src-transferlist-transferlist.md) | 64.6 |
| [DrawerContent](naive-ui-drawercontent.md) | 64.7 |
| [LayoutSider](naive-ui-layoutsider.md) | 66.4 |

## How it compares

```mermaid
quadrantChart
    title NScrollbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NScrollbar: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownOption: [0.82, 0.20]
    DropdownGroup: [0.41, 0.38]
    Time: [0.40, 0.90]
    ListyWithForwardRef: [0.37, 0.81]
    FilterButton: [0.19, 0.27]
    LoadingBarProvider: [0.13, 0.49]
    AnchorAdapter: [0.09, 0.83]
    SelectionMenu: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.15 | 1 | [DropdownGroup](naive-ui-dropdowngroup.md) |
| 0.15 | 1 | [Time](naive-ui-time.md) |
| 0.15 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.16 | 1 | [FilterButton](naive-ui-filterbutton.md) |
| 0.17 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.17 | 1 | [AnchorAdapter](naive-ui-anchoradapter.md) |
| 0.17 | 1 | [SelectionMenu](naive-ui-selectionmenu.md) |
| 0.17 | 1 | [TsConfigProvider](naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.17 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.18 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.18 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.18 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.18 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.18 | 1 | [UploadProgress](naive-ui-uploadprogress.md) |
| 0.18 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.18 | 1 | [NzFormItemFeedbackIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.18 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.18 | 1 | [BaseAnchor](naive-ui-baseanchor.md) |
| 0.18 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.18 | 4 | [FormItemCol](naive-ui-formitemcol.md), [FormItemGridItem](naive-ui-formitemgriditem.md), [FormItemRow](naive-ui-formitemrow.md), [Tooltip](naive-ui-tooltip.md) |
| 0.19 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.19 | 1 | [ResponseGrid](../react-component-table/rc-component-table-responsegrid.md) |
| 0.19 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.19 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.19 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |
| 0.19 | 1 | [MenuItems](../tailwindlabs-headlessui/headlessui-react-menuitems.md) |
| 0.19 | 1 | [Ellipsis](naive-ui-ellipsis.md) |
| 0.19 | 1 | [Equation](naive-ui-equation.md) |
| 0.20 | 1 | [ListboxOptions](../tailwindlabs-headlessui/headlessui-react-listboxoptions.md) |
| 0.20 | 1 | [NModalEnvironment](naive-ui-nmodalenvironment.md) |
| 0.20 | 1 | [BodyCheckbox](naive-ui-bodycheckbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/scrollbar/src/Scrollbar.tsx`
- Read on 2026-12-02
- Fingerprint `121983175429`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
