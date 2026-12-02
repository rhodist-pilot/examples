---
component: ant-design/ant-design#components/input/Search.tsx:Input.Search
name: Input.Search
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 70.76
dimensions:
  accessibility: 0.5
  api-design: 0.75
  code-quality: 0.7737
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.25
  security: 1
  testing: 0.9385
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - keyboard-operability
  - null-tolerance
  - simple-functions
  - ssr-compatibility
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/menu/OverrideContext.tsx:OverrideProvider
  - ant-design/ant-design#components/dropdown/dropdown-button.tsx:Dropdown.Button
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
  - ant-design/ant-design#components/float-button/BackTop.tsx:BackTop
  - leboncoin/spark-web#packages/components/src/link-box/LinkBoxRaised.tsx:LinkBox.Raised
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8e77db98c9eb
---

# Input.Search

[← all components](../../README.md) · 70.8 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Input.Search
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Input.Search"]{0.500, 1.000, 0.750, 0.143, 0.939, 0.500, 0.774, 1.000, 1.000, 0.250, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 5 of 5 | 94% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 77% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: inputPrefixCls, onSearch, searchIcon, enterButton, loading, onPressEnter, classNames, styles. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 10% | No function in the component is too complex to follow. | The most complex function scores 28 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: searchIcon (slot), enterButton (slot). |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/input/Search.tsx:161` | `typescript/no-non-null-asserted-optional-chain` | error | Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Compact   text from prop
└─ Input
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Compact | `../space/Compact` | _not audited_ |
| [Input](antd-input.md) | `./Input` | 80.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Input.Search
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Input.Search: [0.93, 0.50] radius: 8, color: #1a7f37
    OverrideProvider: [0.82, 0.57]
    Dropdown.Button: [0.74, 0.73]
    Breadcrumb.Item: [0.73, 0.68]
    BackTop: [0.50, 0.62]
    LinkBox.Raised: [0.23, 0.86]
    CopyBtn: [0.22, 0.21]
    Affix: [0.15, 0.64]
    ComboboxList: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.35 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.35 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.37 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.39 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.39 | 1 | [CopyBtn](antd-copybtn.md) |
| 0.39 | 1 | [Affix](antd-affix.md) |
| 0.40 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.40 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.40 | 1 | [Input.Password](antd-input-password.md) |
| 0.40 | 1 | [Indicator](antd-indicator.md) |
| 0.40 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.40 | 1 | [ConfirmCancelBtn](antd-confirmcancelbtn.md) |
| 0.40 | 1 | [Button.Group](antd-button-group.md) |
| 0.41 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.41 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.41 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.41 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.41 | 1 | [ConfirmOkBtn](antd-confirmokbtn.md) |
| 0.41 | 1 | [FloatButtonGroup](antd-floatbuttongroup.md) |
| 0.41 | 1 | [PurePanel · antd](antd-components-popover-purepanel-purepanel.md) |
| 0.41 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.41 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.41 | 1 | [Tabs](antd-tabs.md) |
| 0.41 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.41 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.41 | 1 | [Menu.Item](antd-menu-item.md) |
| 0.41 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.41 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.41 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.41 | 1 | [Menu.SubMenu](antd-menu-submenu.md) |
| 0.41 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.41 | 2 | [NormalCancelBtn](antd-normalcancelbtn.md), [NormalOkBtn](antd-normalokbtn.md) |
| 0.42 | 1 | [Popover](antd-popover.md) |
| 0.42 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.42 | 1 | [Tag](antd-tag.md) |
| 0.42 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/input/Search.tsx`
- Read on 2026-12-02
- Fingerprint `8e77db98c9eb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
