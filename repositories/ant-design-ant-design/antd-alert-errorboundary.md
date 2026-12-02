---
component: ant-design/ant-design#components/alert/ErrorBoundary.tsx:Alert.ErrorBoundary
name: Alert.ErrorBoundary
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 59.24
dimensions:
  accessibility: null
  api-design: 0.5417
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.2
  security: 1
  testing: 0.88
  token-compliance: 0.2743
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - style-overrides
  - theme-compatibility
  - typography-tokens
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/menu/SubMenu.tsx:Menu.SubMenu
  - ant-design/ant-design#components/menu/MenuItem.tsx:Menu.Item
  - ant-design/ant-design#components/form/FormItemInput.tsx:FormItemInput
  - tailwindlabs/headlessui#packages/@headlessui-react/src/internal/portal-force-root.tsx:ForcePortalRoot
  - ant-design/ant-design#components/popover/PurePanel.tsx:PurePanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7526e7b4bc7d
---

# Alert.ErrorBoundary

[← all components](../../README.md) · 59.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Alert.ErrorBoundary
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Alert.ErrorBoundary"]{0.274, 0.542, 0.143, 0.880, 0.500, 1.000, 1.000, 0.200, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 2 of 5 | 54%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, message, description, children, id. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input naming | API Design | 25% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: title (slot), message (slot), description (slot). |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Alert
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Alert](antd-alert.md) | `./Alert` | 71.0 |

## How it compares

```mermaid
quadrantChart
    title Alert.ErrorBoundary
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Alert.ErrorBoundary: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.SubMenu: [0.82, 0.82]
    Menu.Item: [0.80, 0.80]
    FormItemInput: [0.53, 0.80]
    ForcePortalRoot: [0.43, 0.70]
    PurePanel: [0.13, 0.90]
    LinkBox.Raised: [0.12, 0.89]
    MotionContent: [0.08, 0.44]
    DialogProvider +1 tied: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [Menu.SubMenu](antd-menu-submenu.md) |
| 0.19 | 1 | [Menu.Item](antd-menu-item.md) |
| 0.21 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.22 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.24 | 1 | [PurePanel](antd-components-popover-purepanel-purepanel.md) |
| 0.24 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.25 | 1 | [MotionContent](antd-motioncontent.md) |
| 0.25 | 2 | [DialogProvider](../leboncoin-spark-web/spark-ui-components-dialogprovider.md), [DrawerProvider](../leboncoin-spark-web/spark-ui-components-drawerprovider.md) |
| 0.25 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.25 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.25 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.25 | 1 | [SizeContextProvider](antd-sizecontextprovider.md) |
| 0.25 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.25 | 1 | [DisabledContextProvider](antd-disabledcontextprovider.md) |
| 0.25 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.25 | 1 | [SparkButtonImage](../leboncoin-spark-ios/sparkcomponentbutton-sparkbuttonimage.md) |
| 0.25 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.25 | 1 | [SparkTenantTheme](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.26 | 1 | [MotionWrapper](antd-motionwrapper.md) |
| 0.26 | 1 | [Tabs](antd-tabs.md) |
| 0.26 | 2 | [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md), [SubMenu](../react-component-menu/rc-component-menu-submenu.md) |
| 0.26 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.26 | 1 | [FloatingLayer](../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.26 | 1 | [Slider.Value](../leboncoin-spark-web/spark-ui-components-slider-value.md) |
| 0.26 | 1 | [ReversibleHStack](../leboncoin-spark-ios/sparkcommon-reversiblehstack.md) |
| 0.27 | 1 | [Popselect](../tusen-ai-naive-ui/naive-ui-popselect.md) |
| 0.27 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/alert/ErrorBoundary.tsx`
- Read on 2026-12-02
- Fingerprint `7526e7b4bc7d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
