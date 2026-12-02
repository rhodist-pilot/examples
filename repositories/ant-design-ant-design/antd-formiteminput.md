---
component: ant-design/ant-design#components/form/FormItemInput.tsx:FormItemInput
name: FormItemInput
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.57
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.8421
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.2857
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - simple-functions
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/menu/SubMenu.tsx:Menu.SubMenu
  - ant-design/ant-design#components/menu/MenuItem.tsx:Menu.Item
  - ant-design/ant-design#components/tree/utils/iconUtil.tsx:SwitcherIconCom
  - tailwindlabs/headlessui#packages/@headlessui-react/src/internal/portal-force-root.tsx:ForcePortalRoot
  - ant-design/ant-design#components/locale/index.tsx:LocaleProvider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 76e53e7131c2
---

# FormItemInput

[← all components](../../README.md) · 73.6 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FormItemInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FormItemInput"]{1.000, 0.500, 0.143, 0.920, 0.500, 0.842, 1.000, 1.000, 0.286, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 84% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 29%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: labelCol, wrapperCol, extra, status, help, fieldId, label. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: extra (slot), help (slot), label (slot). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 20% | No function in the component is too complex to follow. | The most complex function scores 26 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Missing optional inputs | Resilience & Error Handling | 29% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/form/FormItemInput.tsx:69` | `unicorn/no-useless-fallback-in-spread` | error | Empty fallbacks in spreads are unnecessary |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
FormContext.Provider
└─ Col                text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Col](antd-col.md) | `../grid/col` | 77.1 |
| FormContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ItemHolder](antd-itemholder.md) | 51.3 |

## How it compares

```mermaid
quadrantChart
    title FormItemInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FormItemInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.SubMenu: [0.82, 0.53]
    Menu.Item: [0.78, 0.50]
    SwitcherIconCom: [0.47, 0.10]
    ForcePortalRoot: [0.27, 0.34]
    LocaleProvider: [0.25, 0.42]
    FormItemLabel: [0.15, 0.52]
    SizeContextProvider: [0.09, 0.70]
    DirectionProvider +1 tied: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Menu.SubMenu](antd-menu-submenu.md) |
| 0.15 | 1 | [Menu.Item](antd-menu-item.md) |
| 0.17 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.18 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.19 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.19 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.20 | 1 | [SizeContextProvider](antd-sizecontextprovider.md) |
| 0.20 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.21 | 1 | [Tabs](antd-tabs.md) |
| 0.21 | 1 | [Alert.ErrorBoundary](antd-alert-errorboundary.md) |
| 0.21 | 2 | [DialogProvider](../leboncoin-spark-web/spark-ui-components-dialogprovider.md), [DrawerProvider](../leboncoin-spark-web/spark-ui-components-drawerprovider.md) |
| 0.21 | 1 | [PurePanel](antd-components-popover-purepanel-purepanel.md) |
| 0.21 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.22 | 1 | [MotionContent](antd-motioncontent.md) |
| 0.22 | 1 | [DisabledContextProvider](antd-disabledcontextprovider.md) |
| 0.22 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.22 | 1 | [MotionWrapper](antd-motionwrapper.md) |
| 0.22 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.23 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.23 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.23 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.23 | 1 | [ChipContent](../leboncoin-spark-android/spark-chipcontent.md) |
| 0.23 | 1 | [SparkTenantTheme](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.23 | 1 | [SparkButtonImage](../leboncoin-spark-ios/sparkcomponentbutton-sparkbuttonimage.md) |
| 0.23 | 2 | [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md), [SubMenu](../react-component-menu/rc-component-menu-submenu.md) |
| 0.23 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/form/FormItemInput.tsx`
- Read on 2026-12-02
- Fingerprint `76e53e7131c2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
