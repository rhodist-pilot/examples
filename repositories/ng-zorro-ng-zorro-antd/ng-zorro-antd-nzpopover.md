---
component: NG-ZORRO/ng-zorro-antd#components/popover/popover.ts:NzPopover
name: NzPopover
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 71.64
dimensions:
  accessibility: 0.6667
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.3648
  resilience: null
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - light-dependencies
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tooltip/tooltip.ts:NzTooltip
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-title.component.ts:NzModalTitle
  - tusen-ai/naive-ui#src/message/src/Message.tsx:Message
  - acme/design-system#feature-vue-compound/src/Tabs/Tabs.ts:Tabs
  - radix-ui/primitives#packages/react/portal/src/portal.tsx:Portal
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1da9d9ea81be
---

# NzPopover

[← all components](../../README.md) · 71.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzPopover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzPopover"]{0.667, 1.000, 1.000, 0.000, 0.400, 0.365, 0.938, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 1 of 5 | 36%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 72553 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 35% | The component delivers little code from outside its own repository. | The component delivers 181.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Compressed bundle size | Performance | 41% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 11131 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 5 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div              conditionally
├─ div
└─ div
   └─ div        role="tooltip"
      └─ div
         ├─ div  when nzTitle is true
         └─ div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzPopover
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzPopover: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTooltip: [0.82, 0.55]
    NzModalTitle: [0.54, 0.70]
    Message: [0.17, 0.12]
    Tabs: [0.13, 0.90]
    Portal: [0.09, 0.68]
    CollapseItem: [0.08, 0.28]
    InputOTP.Separator: [0.08, 0.70]
    MenuDivider: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [NzTooltip](ng-zorro-antd-nztooltip.md) |
| 0.19 | 1 | [NzModalTitle](ng-zorro-antd-nzmodaltitle.md) |
| 0.26 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.27 | 1 | [Tabs](../acme-design-system/fixture-feature-vue-compound-tabs.md) |
| 0.27 | 1 | [Portal](../radix-ui-primitives/radix-ui-react-portal-portal.md) |
| 0.27 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.28 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.28 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.28 | 1 | [NzCommentAction](ng-zorro-antd-nzcommentaction.md) |
| 0.28 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.28 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.28 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.28 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.28 | 2 | [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) |
| 0.28 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.28 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.28 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.28 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.28 | 1 | [NzDropdownMenu](ng-zorro-antd-nzdropdownmenu.md) |
| 0.28 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.28 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.29 | 1 | [NzTreeView](ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.29 | 1 | [NzListItemMetaDescription](ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.29 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.29 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.29 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.29 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.29 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.29 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.29 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.29 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.29 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.29 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.29 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.29 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.29 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/popover/popover.ts`
- Read on 2026-12-02
- Fingerprint `1da9d9ea81be`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
