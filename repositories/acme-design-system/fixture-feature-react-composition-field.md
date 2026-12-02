---
component: acme/design-system#feature-react-composition/src/Field/Field.tsx:Field
name: Field
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.0.0
score: 72.47
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.5
  i18n: 1
  performance: 1
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - edge-case-coverage
  - input-documentation
  - null-tolerance
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
similar:
  - radix-ui/primitives#packages/react/accessible-icon/src/accessible-icon.tsx:AccessibleIcon
  - react-component/tree-select#es/OptionList.js:RefOptionList
  - rhodist-pilot/primitives#apps/ssr-testing/app/portal/custom-portal-container.tsx:CustomPortalContainer
  - ant-design/ant-design#components/skeleton/Node.tsx:Skeleton.Node
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/UIKit/SparkUIDivider.swift:SparkUIDivider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 474163c8dc94
---

# Field

[← all components](../../README.md) · 72.5 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Field
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Field"]{1.000, 1.000, 0.500, 0.000, 1.000, 1.000, 1.000, 1.000, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 3 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 4 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.div
├─ Primitive.label  text from prop
└─ Layout.Stack     text from prop
   └─ children      text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Layout.Stack | `@acme/layout` | _not audited_ |
| Primitive.div | `@acme/primitive` | _not audited_ |
| Primitive.label | `@acme/primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Field
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Field: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.82, 0.60]
    RefOptionList · rc-component/tree-select: [0.74, 0.47]
    CustomPortalContainer: [0.39, 0.18]
    Skeleton.Node: [0.37, 0.62]
    SparkUIDivider: [0.29, 0.70]
    ContentView: [0.29, 0.90]
    Switch: [0.13, 0.29]
    AnimatedButtons +1 tied: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.18 | 1 | [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.19 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.19 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.20 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |
| 0.20 | 1 | [ContentView](../leboncoin-spark-ios/spark-contentview.md) |
| 0.20 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.21 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.21 | 1 | [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) |
| 0.21 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.21 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.21 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.21 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.22 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.22 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.22 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.22 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |
| 0.23 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.23 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.23 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.23 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.23 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.23 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.23 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.23 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.23 | 1 | [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.23 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.23 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.23 | 1 | [LayoutChrome](../tailwindlabs-headlessui/playground-react-layoutchrome.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.23 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.23 | 1 | [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.23 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-react-composition/src/Field/Field.tsx`
- Read on 2026-12-02
- Fingerprint `474163c8dc94`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
