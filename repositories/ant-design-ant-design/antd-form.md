---
component: ant-design/ant-design#components/form/Form.tsx:Form
name: Form
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 75.67
dimensions:
  accessibility: null
  api-design: 0.7009
  code-quality: 0.9073
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.2632
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/segmented/index.tsx:Segmented
  - ant-design/ant-design#components/listy/index.tsx:Listy
  - ant-design/ant-design#components/typography/Base/index.tsx:Base
  - ant-design/ant-design#components/form/FormItem/index.tsx:Form.Item
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e35ead702fdf
---

# Form

[← all components](../../README.md) · 75.7 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Form
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Form"]{1.000, 0.701, 0.143, 0.920, 0.500, 0.907, 1.000, 0.263, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 70% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 91% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 26%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, prefixCls, colon, name, layout, labelAlign, labelWrap, labelCol, wrapperCol, form, feedbackIcons, size, disabled, scrollToFirstError, requiredMark, rootClassName, variant, tooltip. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 11% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 26% | Every optional input can be left out without breaking the component. | Add defensive access for the 14 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/form/Form.tsx:217` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: '__INTERNAL__.itemRef' |
| `components/form/Form.tsx:237` | `react/exhaustive-deps` | error | React hook useMemo depends on `mergedTooltip`, which changes every render |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 7 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VariantContext.Provider
└─ DisabledContextProvider
   └─ SizeContext.Provider
      └─ FormProvider
         └─ FormContext.Provider
            └─ NoFormStyle
               └─ FieldForm
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [DisabledContextProvider](antd-disabledcontextprovider.md) | `../config-provider/DisabledContext` | 79.6 |
| FieldForm | `@rc-component/form` | _not audited_ |
| FormContext.Provider | `./context` | _not audited_ |
| FormProvider | `./context` | _not audited_ |
| [NoFormStyle](antd-noformstyle.md) | `./context` | 78.7 |
| SizeContext.Provider | `../config-provider/SizeContext` | _not audited_ |
| VariantContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Form: [0.93, 0.50] radius: 8, color: #1a7f37
    Segmented: [0.82, 0.48]
    Listy: [0.57, 0.38]
    Base: [0.32, 0.10]
    Form.Item: [0.19, 0.13]
    Collapse: [0.15, 0.52]
    NzBadge: [0.11, 0.41]
    NzGraphEdge: [0.08, 0.38]
    Skeleton: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Segmented](antd-segmented.md) |
| 0.31 | 1 | [Listy](antd-listy.md) |
| 0.32 | 1 | [Base](antd-base.md) |
| 0.33 | 1 | [Form.Item](antd-form-item.md) |
| 0.33 | 1 | [Collapse](antd-collapse.md) |
| 0.33 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.33 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.33 | 1 | [Skeleton](antd-skeleton.md) |
| 0.34 | 1 | [Tooltip · antd](antd-tooltip.md) |
| 0.34 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.34 | 1 | [Image](antd-image.md) |
| 0.34 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.35 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.35 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.35 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.36 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.36 | 1 | [Tree](antd-tree.md) |
| 0.36 | 1 | [Menubar · @radix-ui/react-menubar](../radix-ui-primitives/radix-ui-react-menubar-menubar.md) |
| 0.36 | 1 | [NzBadgeSup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) |
| 0.36 | 1 | [Popover](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.36 | 1 | [Drawer](antd-drawer.md) |
| 0.37 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.37 | 1 | [NzTreeNodeSwitcher](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeswitcher.md) |
| 0.37 | 1 | [List](antd-list.md) |
| 0.37 | 1 | [ConfigProvider](antd-configprovider.md) |
| 0.37 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.37 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.37 | 1 | [NzStatistic](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatistic.md) |
| 0.37 | 1 | [PurePanel](antd-components-modal-purepanel-purepanel.md) |
| 0.37 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.37 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.37 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.37 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.37 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.37 | 1 | [NzGraphNode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphnode.md) |
| 0.37 | 1 | [Toolbar](../radix-ui-primitives/radix-ui-react-toolbar-toolbar.md) |
| 0.37 | 1 | [Row](antd-components-grid-row-row.md) |
| 0.38 | 1 | [Menubar · @base-ui/react](../mui-base-ui/base-ui-react-menubar.md) |
| 0.38 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.38 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |

## Where these numbers came from

- Source: `components/form/Form.tsx`
- Read on 2026-12-02
- Fingerprint `e35ead702fdf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
