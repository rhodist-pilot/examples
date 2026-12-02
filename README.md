---
components: 8159
pages: 8140
repositories: 88
score: 63.67
withFindings: 8158
dimensions:
  accessibility:
    mean: 0.7108
    below: 3430
    scored: 4595
  api-design:
    mean: 0.5499
    below: 5008
    scored: 8159
  code-quality:
    mean: 0.9548
    below: 262
    scored: 8159
  composition:
    mean: 0.7408
    below: 2584
    scored: 8159
  dependencies:
    mean: 0.9774
    below: 385
    scored: 8159
  documentation:
    mean: 0.1833
    below: 7895
    scored: 8159
  i18n:
    mean: 0.4129
    below: 948
    scored: 1702
  performance:
    mean: 0.6941
    below: 2091
    scored: 8159
  resilience:
    mean: 0.2015
    below: 4459
    scored: 5768
  security:
    mean: 0.9934
    below: 327
    scored: 8159
  testing:
    mean: 0.1571
    below: 6788
    scored: 8159
  token-compliance:
    mean: 0.9707
    below: 315
    scored: 8159
  versioning:
    mean: 0.8879
    below: 264
    scored: 1587
resembling:
  within: 0.1
  components: 6304
  of: 8140
closest:
  - - acme/design-system#calibration-lit/src/Button/Button.ts:Button
    - acme/design-system#calibration-webcomponents/src/Button/Button.ts:Button
  - - adobe/react-spectrum#src/PressResponder.tsx:ClearPressResponder
    - leboncoin/spark-web#packages/components/src/form-field/FormFieldProvider.tsx:FormFieldProvider
  - - adobe/react-spectrum#src/PressResponder.tsx:ClearPressResponder
    - leboncoin/spark-web#packages/components/src/radio-group/RadioGroupProvider.tsx:RadioGroupProvider
  - - angular/angular#fesm2022/testing.mjs:DirectiveTestHost
    - sveltejs/language-tools#dist/src/index.js:Src
  - - angular/components#fesm2022/table.mjs:CdkFooterRow
    - angular/components#fesm2022/table.mjs:CdkHeaderRow
  - - angular/components#fesm2022/table.mjs:CdkFooterRow
    - angular/components#fesm2022/table.mjs:CdkRow
  - - angular/components#fesm2022/table.mjs:CdkHeaderRow
    - angular/components#fesm2022/table.mjs:CdkRow
  - - ant-design/ant-design-icons#es/components/AntdIcon.js:Icon
    - ant-design/ant-design-icons#es/components/AntdIconLight.js:Icon
  - - ant-design/ant-design-icons#es/icons/AccountBookFilled.js:AccountBookFilled
    - ant-design/ant-design-icons#es/icons/AccountBookOutlined.js:AccountBookOutlined
  - - ant-design/ant-design-icons#es/icons/AccountBookFilled.js:AccountBookFilled
    - ant-design/ant-design-icons#es/icons/AccountBookTwoTone.js:AccountBookTwoTone
unreadable: 0
withheldFromComparison: 0
folded: 0
contract: 0.1.0
rhodist: source-10e23495b988
rose: 713
fell: 5602
added: 0
removed: 0
---

# Component audit

8159 components, with an average score of 63.7. 8158 have at least one finding. Scored against contract 0.1.0 on 2026-12-02.

## Since the last report

8140 components are in both reports: 713 scored higher and 5602 lower. 19 more are other versions or copies of components counted here, and are not compared on their own. The average score went from 64.5 to 63.7.

For which components changed and why, see [progress since the last report](progress.md).

## Quick wins

### Closest pairs

The pairs of components that are most alike, closest first. A smaller distance means more alike. A pair may be one component built twice, or two components that should be made more different. Rhodist can measure how alike they are, but not what each is for, so deciding which is your call. Each component's page lists every component it is close to.

| Component | Score | Closest to | Score | Distance |
| :--- | ---: | :--- | ---: | ---: |
| [Button](repositories/acme-design-system/fixture-calibration-lit-button.md) (acme/design-system) | 95.1 | [Button](repositories/acme-design-system/fixture-calibration-webcomponents-button.md) (acme/design-system) | 95.8 | 0.00 |
| [ClearPressResponder](repositories/adobe-react-spectrum/react-aria-interactions-clearpressresponder.md) (adobe/react-spectrum) | 67.3 | [FormFieldProvider](repositories/leboncoin-spark-web/spark-ui-components-formfieldprovider.md) (leboncoin/spark-web) | 78.3 | 0.00 |
| [ClearPressResponder](repositories/adobe-react-spectrum/react-aria-interactions-clearpressresponder.md) (adobe/react-spectrum) | 67.3 | [RadioGroupProvider](repositories/leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) (leboncoin/spark-web) | 78.9 | 0.00 |
| [DirectiveTestHost](repositories/angular-angular/angular-core-directivetesthost.md) (angular/angular) | 56.7 | [Src](repositories/sveltejs-language-tools/svelte-check-src.md) (sveltejs/language-tools) | 56.6 | 0.00 |
| [CdkFooterRow](repositories/angular-components/angular-cdk-cdkfooterrow.md) (angular/components) | 63.3 | [CdkHeaderRow](repositories/angular-components/angular-cdk-cdkheaderrow.md) (angular/components) | 63.3 | 0.00 |
| [CdkFooterRow](repositories/angular-components/angular-cdk-cdkfooterrow.md) (angular/components) | 63.3 | [CdkRow](repositories/angular-components/angular-cdk-cdkrow.md) (angular/components) | 63.3 | 0.00 |
| [CdkHeaderRow](repositories/angular-components/angular-cdk-cdkheaderrow.md) (angular/components) | 63.3 | [CdkRow](repositories/angular-components/angular-cdk-cdkrow.md) (angular/components) | 63.3 | 0.00 |
| [Icon](repositories/ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md) (ant-design/ant-design-icons) | 61.6 | [Icon](repositories/ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) (ant-design/ant-design-icons) | 61.6 | 0.00 |
| [AccountBookFilled](repositories/ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) (ant-design/ant-design-icons) | 66.8 | [AccountBookOutlined](repositories/ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md) (ant-design/ant-design-icons) | 66.8 | 0.00 |
| [AccountBookFilled](repositories/ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) (ant-design/ant-design-icons) | 66.8 | [AccountBookTwoTone](repositories/ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md) (ant-design/ant-design-icons) | 66.8 | 0.00 |

**6304 of 8140 components** (77%) are within 0.10 of another component, the distance set by `catalog.neighbors.similarWithin` in the contract. Do not compare distances closely between reports: they are measured against all of the organization's components, so they shift when components are added, even when no existing component changed.

### One fix, many components

Some findings are fixed once for a whole package, and that one fix clears them from every component in it. For a package the organization installed rather than wrote, the fix may be choosing a different library, or asking its authors to make the change.

| Fix | Package | Components fixed |
| :--- | :--- | ---: |
| Changelog | `phosphor-svelte` (haruaki07/phosphor-svelte) | 3025 components |
| Tree-shakability | `phosphor-svelte` (haruaki07/phosphor-svelte) | 3025 components |
| Changelog | `@ant-design/icons` (ant-design/ant-design-icons) | 851 components |
| Usage guidance | `@ant-design/icons` (ant-design/ant-design-icons) | 851 components |
| Changelog | `@heroicons/react` (tailwindlabs/heroicons) | 460 components |
| Usage guidance | `@heroicons/react` (tailwindlabs/heroicons) | 460 components |
| Runtime dependencies | `@spark-ui/components` (leboncoin/spark-web) | 310 components |
| Peer dependencies | `@spark-ui/components` (leboncoin/spark-web) | 310 components |
| Dependency tree size | `@spark-ui/components` (leboncoin/spark-web) | 310 components |
| Tree-shakability | `@spark-ui/components` (leboncoin/spark-web) | 310 components |

## What to fix first

Components that other components are built on. Fixing one of these improves every component built on it, so they come before the lowest-scoring components.

| Component | Score | Components built on it | Findings |
| :--- | ---: | ---: | ---: |
| [Icon](repositories/leboncoin-spark-web/spark-ui-components-icon.md) | 75.6 | 32 | 11 |
| [Popover.Trigger](repositories/leboncoin-spark-web/spark-ui-components-popover-trigger.md) | 74.6 | 30 | 11 |
| [Popover.Content](repositories/leboncoin-spark-web/spark-ui-components-popover-content.md) | 77.2 | 29 | 11 |
| [Dialog.Portal](repositories/leboncoin-spark-web/spark-ui-components-dialog-portal.md) | 65.5 | 24 | 13 |
| [Select.Trigger](repositories/leboncoin-spark-web/spark-ui-components-select-trigger.md) | 74.7 | 24 | 11 |
| [Dialog.Content](repositories/leboncoin-spark-web/spark-ui-components-dialog-content.md) | 80.4 | 24 | 11 |
| [Popover.Portal](repositories/leboncoin-spark-web/spark-ui-components-popover-portal.md) | 70.5 | 23 | 11 |
| [Select.Item](repositories/leboncoin-spark-web/spark-ui-components-select-item.md) | 78.0 | 22 | 10 |
| [Dialog.Trigger](repositories/leboncoin-spark-web/spark-ui-components-dialog-trigger.md) | 79.1 | 22 | 11 |
| [BaseSparkButton](repositories/leboncoin-spark-android/spark-basesparkbutton.md) | 74.2 | 19 | 13 |

> [!NOTE]
>
> Only components in this audit are counted. If the components that use one are in repositories the audit does not cover, they are not counted, so a low number can mean the audit is narrow rather than that few components depend on it.

## What keeps going wrong

The findings on the most components. A finding on one component is one fix. The same finding on most components usually means a missing standard or a default nobody changed, and it can be fixed once for all of them. Each count is out of the components the check applies to.

| Finding | Dimension | Components |
| :--- | :--- | ---: |
| Component description | Documentation | 7879 of 8159 |
| Usage examples | Documentation | 7748 of 8159 |
| Edge-case tests | Testing | 7743 of 8159 |
| Tests exist | Testing | 6351 of 8159 |
| Changelog | Documentation | 6020 of 8159 |
| Input documentation | Documentation | 5369 of 5821 |
| Element access | API Design | 4828 of 8159 |
| Usage guidance | Documentation | 4447 of 8159 |
| Input defaults | API Design | 4183 of 5276 |
| Typed inputs | API Design | 4109 of 5821 |

**Most widespread**: Add a description explaining what this component does, when to use it, and how it fits in the system. It is on 7879 of the 8159 components it applies to.

## Where the organization is weak

Each dimension's average score across the components it applies to. A component a dimension does not apply to is left out of that average, not counted as zero, so each row is based on a different number of components.

| Dimension | Average | Below threshold | Components |
| :--- | ---: | ---: | ---: |
| Testing | 16% | 6788 | 8159 |
| Documentation | 18% | 7895 | 8159 |
| Resilience & Error Handling | 20% | 4459 | 5768 |
| Internationalization | 41% | 948 | 1702 |
| API Design | 55% | 5008 | 8159 |
| Performance | 69% | 2091 | 8159 |
| Accessibility | 71% | 3430 | 4595 |
| Composition & Integration | 74% | 2584 | 8159 |
| Versioning & Stability | 89% | 264 | 1587 |
| Code Quality | 95% | 262 | 8159 |
| Design Token Compliance | 97% | 315 | 8159 |
| Dependencies | 98% | 385 | 8159 |
| Security | 99% | 327 | 8159 |

## What this audit could not see

Every number in this report depends on what the audit could read. If it missed components, the organization would look as if it had fewer problems than it does.

- 5 installed packages ship components in a format Rhodist cannot read yet, so none of their components are in this audit. They are listed below.
- 3638 components are not audited because the package they are in does not ship them: usually demos, examples and tests. Where they are is listed below.
- 7664 components were last read by an older version of Rhodist. They are still scored, and the next audit reads them again.
- 19 components are in use at more than one version. Each has one page, which describes the source or the newest version and lists the 19 others with their scores. Versions of one component are not compared with each other.

### What was run, and what was not

Besides reading each component's source code, the audit takes these steps. When a step did not happen, the checks that need it are left out of that component's score, neither passed nor failed, and the component's page lists them.

| Step | Not done for | Why |
| :--- | ---: | :--- |
| Read what the component renders | 84 components | Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. |
| Find where attributes set on it go | 1160 components | Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. |
| Read the code its authors wrote | — | Done for every component that needed it. |
| Lint against the contract's rules | — | Done for every component that needed it. |
| Check imports against the contract's rules | — | Done for every component that needed it. |
| Count dead code | — | Done for every component that needed it. |
| Build the component | — | Done for every component that needed it. |
| Read the installed dependencies | — | Done for every component that needed it. |
| Read everything its dependencies bring in | 5848 components | Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. |
| Check peer dependency versions | 5111 components | A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. |
| Look up security advisories | 472 components | Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. |
| Look up the newest published versions | 7175 components | The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. |

### Installed packages Rhodist cannot read yet

Each depends on a framework Rhodist supports, so it probably contains components, but the version your projects load is in a format Rhodist cannot read yet. If one matters to you, tell the Rhodist team: this list is how we decide what to support next.

| Package | Version | Format | Installed by |
| :--- | :--- | :--- | :--- |
| `@angular-devkit/build-angular` | 22.3.0 | CommonJS | rhodist-pilot/ng-zorro-antd |
| `@testing-library/vue` | 8.0.0 | CommonJS | rhodist-pilot/headlessui |
| `ng-packagr` | 22.3.0 | CommonJS | rhodist-pilot/ng-zorro-antd |
| `react-countup` | 6.5.3 | CommonJS | rhodist-pilot/ant-design |
| `react-test-renderer` | 19.3.0 | CommonJS | rhodist-pilot/primitives |

### Components their package does not ship

Nothing a package's users can import reaches these, so they are not audited. If a directory here holds components your users do use, tell the Rhodist team.

| Repository | Components | Where |
| :--- | ---: | :--- |
| rhodist-pilot/ant-design | 1185 | `components/table/demo` (55), `components/form/demo` (45), `components/select/demo` (36), `components/date-picker/demo` (34), `components/input/demo` (31), and 82 more |
| rhodist-pilot/known-components | 2 | `feature-unshipped-demo/src/Tag/demo` (2) |
| rhodist-pilot/naive-ui | 1723 | `src/data-table/demos/zhCN` (53), `src/data-table/demos/enUS` (40), `src/select/demos/zhCN` (35), `src/date-picker/demos/zhCN` (29), `src/date-picker/demos/enUS` (27), and 196 more |
| rhodist-pilot/ng-zorro-antd | 723 | `components/table/demo` (29), `components/cascader/demo` (25), `components/select/demo` (24), `components/date-picker/demo` (19), `components/form/demo` (19), and 73 more |
| rhodist-pilot/spark-web | 5 | `packages/components/src/menu` (2), `packages/components/src/card` (1), `packages/components/src/table` (1), `packages/components/src/tabs` (1) |

## About the contract

Who changed the contract, when, and why: [contract history](contract-history.md).

**Checks that may not fit this organization**: when 90% or more of the components a check applies to fail it, the check is more likely wrong for this organization than all of those components are. Compare these with how your teams work. If one does not fit, lower its weight, change its dimension's threshold, or turn it off in the contract.

- Component description (`component-description`, Documentation): 7879 of 8159
- Usage examples (`usage-examples`, Documentation): 7748 of 8159
- Edge-case tests (`edge-case-coverage`, Testing): 7743 of 8159
- Input documentation (`input-documentation`, Documentation): 5369 of 5821
- Labels from the page (`labels-from-page`, Accessibility): 3113 of 3231
- Error containment (`error-containment`, Resilience & Error Handling): 658 of 720
- Pluralization (`pluralization`, Internationalization): 407 of 415
- Empty state (`empty-state-handling`, Resilience & Error Handling): 381 of 421
- Loading state (`loading-state-handling`, Resilience & Error Handling): 357 of 375
- Focus management (`focus-management`, Accessibility): 42 of 45

## Every component, by repository

All 8159 components have a page, listed by repository.

| Repository | Components | Average score | With findings |
| :--- | ---: | ---: | ---: |
| [acme/design-system](repositories/acme-design-system/README.md) | 54 | 79.5 | 54 |
| [acme/gauges](repositories/acme-gauges/README.md) | 2 | 73.2 | 2 |
| [acme/ios](repositories/acme-ios/README.md) | 2 | 67.5 | 2 |
| [acme/storefront](repositories/acme-storefront/README.md) | 6 | 61.9 | 6 |
| [acme/ui-components](repositories/acme-ui-components/README.md) | 3 | 93.0 | 2 |
| [AcmeKit](repositories/acmekit/README.md) | 1 | 65.8 | 1 |
| [adobe/react-spectrum](repositories/adobe-react-spectrum/README.md) | 6 | 68.2 | 6 |
| [angular/angular](repositories/angular-angular/README.md) | 2 | 60.6 | 2 |
| [angular/components](repositories/angular-components/README.md) | 9 | 58.7 | 9 |
| [ankeetmaini/react-infinite-scroll-component](repositories/ankeetmaini-react-infinite-scroll-component/README.md) | 1 | 55.7 | 1 |
| [ankurk91/vue-flatpickr-component](repositories/ankurk91-vue-flatpickr-component/README.md) | 1 | 64.7 | 1 |
| [ant-design/ant-design](repositories/ant-design-ant-design/README.md) | 229 | 70.7 | 229 |
| [ant-design/ant-design-icons](repositories/ant-design-ant-design-icons/README.md) | 851 | 66.8 | 851 |
| [ant-design/antd-style](repositories/ant-design-antd-style/README.md) | 2 | 61.2 | 2 |
| [ant-design/antd-token-previewer](repositories/ant-design-antd-token-previewer/README.md) | 1 | 61.7 | 1 |
| [ant-design/compatible](repositories/ant-design-compatible/README.md) | 1 | 63.7 | 1 |
| [ant-design/x](repositories/ant-design-x/README.md) | 32 | 61.5 | 32 |
| [clauderic/dnd-kit](repositories/clauderic-dnd-kit/README.md) | 2 | 55.3 | 2 |
| [coderhaoxin/react-flatpickr](repositories/coderhaoxin-react-flatpickr/README.md) | 1 | 64.9 | 1 |
| [codesandbox/sandpack](repositories/codesandbox-sandpack/README.md) | 12 | 54.6 | 12 |
| [floating-ui/floating-ui](repositories/floating-ui-floating-ui/README.md) | 6 | 58.5 | 6 |
| [framer/motion](repositories/framer-motion/README.md) | 2 | 68.3 | 2 |
| [haruaki07/phosphor-svelte](repositories/haruaki07-phosphor-svelte/README.md) | 3025 | 57.5 | 3025 |
| [huntabyte/bits-ui](repositories/huntabyte-bits-ui/README.md) | 496 | 60.2 | 496 |
| [justin-chu/react-fast-marquee](repositories/justin-chu-react-fast-marquee/README.md) | 1 | 66.1 | 1 |
| [leboncoin/spark-android](repositories/leboncoin-spark-android/README.md) | 495 | 69.9 | 495 |
| [leboncoin/spark-ios](repositories/leboncoin-spark-ios/README.md) | 223 | 74.6 | 223 |
| [leboncoin/spark-web](repositories/leboncoin-spark-web/README.md) | 582 | 67.7 | 582 |
| [mui/base-ui](repositories/mui-base-ui/README.md) | 213 | 64.3 | 213 |
| [nanxiaobei/antd-img-crop](repositories/nanxiaobei-antd-img-crop/README.md) | 1 | 56.1 | 1 |
| [NG-ZORRO/ng-zorro-antd](repositories/ng-zorro-ng-zorro-antd/README.md) | 260 | 70.2 | 260 |
| [radix-ui/primitives](repositories/radix-ui-primitives/README.md) | 230 | 68.0 | 230 |
| [react-component/cascader](repositories/react-component-cascader/README.md) | 3 | 66.3 | 3 |
| [react-component/checkbox](repositories/react-component-checkbox/README.md) | 1 | 71.5 | 1 |
| [react-component/collapse](repositories/react-component-collapse/README.md) | 3 | 59.7 | 3 |
| [react-component/color-picker](repositories/react-component-color-picker/README.md) | 2 | 63.5 | 2 |
| [react-component/dialog](repositories/react-component-dialog/README.md) | 3 | 57.1 | 3 |
| [react-component/drawer](repositories/react-component-drawer/README.md) | 1 | 57.6 | 1 |
| [react-component/dropdown](repositories/react-component-dropdown/README.md) | 2 | 64.5 | 2 |
| [react-component/field-form](repositories/react-component-field-form/README.md) | 1 | 70.4 | 1 |
| [react-component/input](repositories/react-component-input/README.md) | 4 | 65.8 | 4 |
| [react-component/input-number](repositories/react-component-input-number/README.md) | 1 | 68.8 | 1 |
| [react-component/listy](repositories/react-component-listy/README.md) | 4 | 60.6 | 4 |
| [react-component/mentions](repositories/react-component-mentions/README.md) | 1 | 60.6 | 1 |
| [react-component/menu](repositories/react-component-menu/README.md) | 5 | 65.2 | 5 |
| [react-component/notification](repositories/react-component-notification/README.md) | 3 | 65.3 | 3 |
| [react-component/progress](repositories/react-component-progress/README.md) | 1 | 61.8 | 1 |
| [react-component/qrcode](repositories/react-component-qrcode/README.md) | 2 | 65.1 | 2 |
| [react-component/rate](repositories/react-component-rate/README.md) | 2 | 63.5 | 2 |
| [react-component/resize-observer](repositories/react-component-resize-observer/README.md) | 2 | 58.6 | 2 |
| [react-component/segmented](repositories/react-component-segmented/README.md) | 1 | 68.3 | 1 |
| [react-component/select](repositories/react-component-select/README.md) | 9 | 61.2 | 9 |
| [react-component/slider](repositories/react-component-slider/README.md) | 3 | 59.6 | 3 |
| [react-component/steps](repositories/react-component-steps/README.md) | 1 | 63.7 | 1 |
| [react-component/switch](repositories/react-component-switch/README.md) | 1 | 72.5 | 1 |
| [react-component/table](repositories/react-component-table/README.md) | 6 | 57.0 | 6 |
| [react-component/tabs](repositories/react-component-tabs/README.md) | 6 | 63.0 | 6 |
| [react-component/tooltip](repositories/react-component-tooltip/README.md) | 1 | 69.1 | 1 |
| [react-component/tour](repositories/react-component-tour/README.md) | 1 | 60.5 | 1 |
| [react-component/tree](repositories/react-component-tree/README.md) | 4 | 59.5 | 4 |
| [react-component/tree-select](repositories/react-component-tree-select/README.md) | 2 | 65.9 | 2 |
| [react-component/trigger](repositories/react-component-trigger/README.md) | 2 | 57.6 | 2 |
| [react-component/upload](repositories/react-component-upload/README.md) | 2 | 63.6 | 2 |
| [react-component/util](repositories/react-component-util/README.md) | 2 | 63.1 | 2 |
| [react-component/virtual-list](repositories/react-component-virtual-list/README.md) | 4 | 62.7 | 4 |
| [react-grid-layout/react-draggable](repositories/react-grid-layout-react-draggable/README.md) | 1 | 50.5 | 1 |
| [rhodist-pilot/known-components](repositories/rhodist-pilot-known-components/README.md) | 1 | 33.4 | 1 |
| [rhodist-pilot/primitives](repositories/rhodist-pilot-primitives/README.md) | 59 | 53.9 | 59 |
| [shoelace-style/webawesome](repositories/shoelace-style-webawesome/README.md) | 83 | 76.4 | 83 |
| [storybookjs/storybook](repositories/storybookjs-storybook/README.md) | 5 | 55.1 | 5 |
| [svecosystem/mode-watcher](repositories/svecosystem-mode-watcher/README.md) | 3 | 65.5 | 3 |
| [sveltejs/kit](repositories/sveltejs-kit/README.md) | 165 | 70.6 | 165 |
| [sveltejs/language-tools](repositories/sveltejs-language-tools/README.md) | 1 | 56.6 | 1 |
| [sveltejs/svelte](repositories/sveltejs-svelte/README.md) | 11 | 53.2 | 11 |
| [tailwindlabs/headlessui](repositories/tailwindlabs-headlessui/README.md) | 185 | 64.5 | 185 |
| [tailwindlabs/heroicons](repositories/tailwindlabs-heroicons/README.md) | 460 | 71.9 | 460 |
| [theKashey/react-remove-scroll](repositories/thekashey-react-remove-scroll/README.md) | 4 | 74.6 | 4 |
| [timolins/react-hot-toast](repositories/timolins-react-hot-toast/README.md) | 3 | 57.5 | 3 |
| [tusen-ai/naive-ui](repositories/tusen-ai-naive-ui/README.md) | 284 | 62.9 | 284 |
| [umijs/dumi](repositories/umijs-dumi/README.md) | 2 | 60.4 | 2 |
| [vendor/chart-kit](repositories/vendor-chart-kit/README.md) | 2 | 67.4 | 2 |
| [vendor/ui-kit](repositories/vendor-ui-kit/README.md) | 2 | 66.9 | 2 |
| [vercel/next.js](repositories/vercel-next-js/README.md) | 24 | 53.4 | 24 |
| [vitejs/vite-plugin-vue](repositories/vitejs-vite-plugin-vue/README.md) | 2 | 55.6 | 2 |
| [vuejs/router](repositories/vuejs-router/README.md) | 4 | 64.3 | 4 |
| [vuejs/test-utils](repositories/vuejs-test-utils/README.md) | 3 | 57.5 | 3 |
| [wobsoriano/svelte-sonner](repositories/wobsoriano-svelte-sonner/README.md) | 9 | 66.1 | 9 |
| [xyflow/xyflow](repositories/xyflow-xyflow/README.md) | 8 | 55.1 | 8 |
