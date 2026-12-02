---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/nav-bottom/nav-bottom.component.ts:NavBottom
name: NavBottom
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 65.75
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: 1
  performance: 0.9812
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - loading-state-handling
  - ssr-compatibility
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/a11y/pages/Kbd.tsx:A11yKbd
  - leboncoin/spark-web#e2e/a11y/pages/Tag.tsx:A11yTag
  - leboncoin/spark-web#e2e/a11y/pages/Switch.tsx:A11ySwitch
  - leboncoin/spark-web#e2e/a11y/pages/Checkbox.tsx:A11yCheckbox
  - leboncoin/spark-web#e2e/a11y/pages/Badge.tsx:A11yBadge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0942a737b282
---

# NavBottom

[← all components](../../README.md) · 65.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NavBottom
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavBottom"]{1.000, 1.000, 0.100, 0.000, 0.981, 0.900, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 98% |
| Code Quality | 0.08 | 70% | 6 of 7 | 90% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `scripts/site/doc/app/nav-bottom/nav-bottom.component.ts:45` | `no-unused-vars` | error | Parameter '_' is declared but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
├─ a           text from prop  ·  when index is greater than 1
│  ├─ nz-icon
│  └─ nz-icon
└─ a           text from prop  ·  when index is less than list.length - 1
   ├─ nz-icon
   └─ nz-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NavBottom
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NavBottom: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yKbd: [0.82, 0.14]
    A11yTag: [0.80, 0.14]
    A11ySwitch: [0.73, 0.29]
    A11yCheckbox: [0.40, 0.13]
    A11yBadge: [0.28, 0.17]
    A11yChip: [0.22, 0.10]
    A11yDivider: [0.20, 0.13]
    A11yToast: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [A11yKbd](../leboncoin-spark-web/spark-a11ykbd.md) |
| 0.19 | 1 | [A11yTag](../leboncoin-spark-web/spark-a11ytag.md) |
| 0.19 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.21 | 1 | [A11yCheckbox](../leboncoin-spark-web/spark-a11ycheckbox.md) |
| 0.21 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.22 | 1 | [A11yChip](../leboncoin-spark-web/spark-a11ychip.md) |
| 0.22 | 1 | [A11yDivider](../leboncoin-spark-web/spark-a11ydivider.md) |
| 0.22 | 1 | [A11yToast](../leboncoin-spark-web/spark-a11ytoast.md) |
| 0.23 | 1 | [A11ySpinner](../leboncoin-spark-web/spark-a11yspinner.md) |
| 0.23 | 1 | [A11ySkeleton](../leboncoin-spark-web/spark-a11yskeleton.md) |
| 0.23 | 1 | [A11yStepper](../leboncoin-spark-web/spark-a11ystepper.md) |
| 0.23 | 1 | [A11yPagination](../leboncoin-spark-web/spark-a11ypagination.md) |
| 0.23 | 1 | [A11yFormField](../leboncoin-spark-web/spark-a11yformfield.md) |
| 0.23 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.23 | 1 | [A11yBreadcrumb](../leboncoin-spark-web/spark-a11ybreadcrumb.md) |
| 0.23 | 1 | [Card](../tusen-ai-naive-ui/naive-ui-card.md) |
| 0.24 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.24 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.24 | 1 | [Card.Type](../leboncoin-spark-web/spark-ui-components-card-type.md) |
| 0.24 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.25 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.25 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.25 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.25 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.25 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.25 | 1 | [A11yRatingDisplay](../leboncoin-spark-web/spark-a11yratingdisplay.md) |
| 0.25 | 1 | [A11yIcon](../leboncoin-spark-web/spark-a11yicon.md) |
| 0.25 | 1 | [A11yAvatar](../leboncoin-spark-web/spark-a11yavatar.md) |
| 0.25 | 4 | [Menu.Group](../leboncoin-spark-web/spark-ui-components-menu-group.md), [Menu.Portal](../leboncoin-spark-web/spark-ui-components-menu-portal.md), [Menu.Positioner](../leboncoin-spark-web/spark-ui-components-menu-positioner.md), [Menu.RadioGroup](../leboncoin-spark-web/spark-ui-components-menu-radiogroup.md) |
| 0.26 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.26 | 1 | [PageHeader](../huntabyte-bits-ui/docs-pageheader.md) |
| 0.26 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.26 | 1 | [A11ySlider](../leboncoin-spark-web/spark-a11yslider.md) |
| 0.26 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.26 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.26 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.26 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/nav-bottom/nav-bottom.component.ts`
- Read on 2026-12-02
- Fingerprint `0942a737b282`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
