---
component: ant-design/ant-design#components/tabs/index.tsx:Tabs
name: Tabs
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 72.18
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.7895
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.8
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/popover/PurePanel.tsx:PurePanel
  - leboncoin/spark-web#packages/components/src/link-box/LinkBoxRaised.tsx:LinkBox.Raised
  - ant-design/ant-design#components/form/FormItemInput.tsx:FormItemInput
  - ant-design/ant-design#components/menu/SubMenu.tsx:Menu.SubMenu
  - ant-design/ant-design#components/menu/MenuItem.tsx:Menu.Item
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 90b9d106140e
---

# Tabs

[← all components](../../README.md) · 72.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tabs
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Tabs"]{1.000, 0.667, 0.143, 0.500, 0.500, 0.789, 1.000, 0.800, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 79% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 80% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: addIcon, moreIcon, more, removeIcon, popupClassName. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: addIcon (slot), moreIcon (slot), removeIcon (slot). |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 34 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RcTabs
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcTabs | `@rc-component/tabs` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Tabs
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    PurePanel: [0.82, 0.65]
    LinkBox.Raised: [0.79, 0.65]
    FormItemInput: [0.63, 0.54]
    Menu.SubMenu: [0.60, 0.56]
    Menu.Item: [0.57, 0.53]
    Focusable: [0.24, 0.41]
    TableRootWrapper: [0.13, 0.39]
    NavigationRail: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [PurePanel](antd-components-popover-purepanel-purepanel.md) |
| 0.20 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.21 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.21 | 1 | [Menu.SubMenu](antd-menu-submenu.md) |
| 0.21 | 1 | [Menu.Item](antd-menu-item.md) |
| 0.22 | 1 | [Focusable](../adobe-react-spectrum/react-aria-interactions-focusable.md) |
| 0.22 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.23 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.23 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.23 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.23 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.23 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.23 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.23 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.24 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.24 | 1 | [List.Item](antd-list-item.md) |
| 0.25 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.25 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.25 | 1 | [Select](../leboncoin-spark-web/spark-ui-components-select.md) |
| 0.25 | 2 | [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md), [SubMenu](../react-component-menu/rc-component-menu-submenu.md) |
| 0.25 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.25 | 1 | [Pressable](../adobe-react-spectrum/react-aria-interactions-pressable.md) |
| 0.25 | 1 | [NzFormItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitem.md) |
| 0.25 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.25 | 1 | [Menu](../leboncoin-spark-web/spark-ui-components-menu.md) |
| 0.26 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.26 | 1 | [Alert.ErrorBoundary](antd-alert-errorboundary.md) |
| 0.26 | 1 | [Popselect](../tusen-ai-naive-ui/naive-ui-popselect.md) |
| 0.26 | 10 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md), [NzContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcontent.md), [NzFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfooter.md), [NzFormSplit](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformsplit.md) and 4 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 10. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tabs/index.tsx`
- Read on 2026-12-02
- Fingerprint `90b9d106140e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
