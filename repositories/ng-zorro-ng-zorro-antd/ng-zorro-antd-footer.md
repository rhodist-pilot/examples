---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer.component.ts:Footer
name: Footer
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 67.03
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/a11y/pages/Collapsible.tsx:A11yCollapsible
  - leboncoin/spark-web#e2e/a11y/pages/Progress.tsx:A11yProgress
  - leboncoin/spark-web#e2e/a11y/pages/FileUpload.tsx:A11yFileUpload
  - leboncoin/spark-web#e2e/a11y/pages/Tabs.tsx:A11yTabs
  - leboncoin/spark-web#e2e/a11y/pages/TextLink.tsx:A11yTextLink
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9a27b2842975
---

# Footer

[← all components](../../README.md) · 67.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Footer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Footer"]{1.000, 1.000, 0.071, 0.000, 1.000, 0.938, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: colorHex, onColorChange. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

30 elements, nested 6 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
footer
├─ section
│  └─ section
│     ├─ div
│     │  ├─ app-footer-item     name "NG-ZORRO-MOBILE"
│     │  ├─ app-footer-item     name "Ant Design"
│     │  ├─ app-footer-item     name "Angular"
│     │  ├─ app-footer-item     name "Angular Aria"
│     │  ├─ app-footer-item     name "Angular CDK"
│     │  └─ app-footer-item     name "Angular CLI"
│     ├─ div
│     │  ├─ app-footer-item     name "Awesome Ant Design"
│     │  ├─ app-footer-item     name "Blog"
│     │  ├─ app-footer-item     name "X"
│     │  ├─ app-footer-item     name "Discord"
│     │  ├─ app-footer-item     name "知乎专栏"  ·  when language is 'zh'
│     │  └─ app-footer-item     name "Medium"
│     └─ div
│        ├─ app-footer-item     name "GitHub"
│        ├─ app-footer-item
│        ├─ app-footer-item
│        ├─ app-footer-item
│        ├─ app-footer-item
│        ├─ app-footer-item
│        ├─ app-footer-item     name "StackOverflow"
│        └─ app-footer-item
│           └─ nz-color-picker
└─ section
   └─ div                       name "Made with"
      └─ span                   name "❤"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **nz-color-picker** — Rhodist could not tell what kind of element \<nz-color-picker> is.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Footer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Footer: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yCollapsible: [0.82, 0.26]
    A11yProgress: [0.68, 0.31]
    A11yFileUpload: [0.67, 0.18]
    A11yTabs: [0.42, 0.10]
    A11yTextLink: [0.14, 0.16]
    A11yDropdown: [0.13, 0.24]
    A11yFormField: [0.08, 0.19]
    A11yAccordion: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [A11yCollapsible](../leboncoin-spark-web/spark-a11ycollapsible.md) |
| 0.25 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.25 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.27 | 1 | [A11yTabs](../leboncoin-spark-web/spark-a11ytabs.md) |
| 0.28 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |
| 0.28 | 1 | [A11yDropdown](../leboncoin-spark-web/spark-a11ydropdown.md) |
| 0.29 | 1 | [A11yFormField](../leboncoin-spark-web/spark-a11yformfield.md) |
| 0.29 | 1 | [A11yAccordion](../leboncoin-spark-web/spark-a11yaccordion.md) |
| 0.29 | 1 | [A11yCheckbox](../leboncoin-spark-web/spark-a11ycheckbox.md) |
| 0.30 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.30 | 1 | [A11yProgressTracker](../leboncoin-spark-web/spark-a11yprogresstracker.md) |
| 0.30 | 1 | [A11yLinkBox](../leboncoin-spark-web/spark-a11ylinkbox.md) |
| 0.30 | 1 | [A11yCircularMeter](../leboncoin-spark-web/spark-a11ycircularmeter.md) |
| 0.30 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.30 | 1 | [NavBottom](ng-zorro-antd-navbottom.md) |
| 0.31 | 1 | [A11yRadioGroup](../leboncoin-spark-web/spark-a11yradiogroup.md) |
| 0.31 | 1 | [A11yTag](../leboncoin-spark-web/spark-a11ytag.md) |
| 0.31 | 1 | [A11yMeter](../leboncoin-spark-web/spark-a11ymeter.md) |
| 0.31 | 1 | [A11yBreadcrumb](../leboncoin-spark-web/spark-a11ybreadcrumb.md) |
| 0.31 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.32 | 1 | [A11yInputOTP](../leboncoin-spark-web/spark-a11yinputotp.md) |
| 0.32 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.32 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.32 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.32 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.32 | 1 | [Portal](../tailwindlabs-headlessui/playground-vue-portal.md) |
| 0.32 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.32 | 1 | [A11yPagination](../leboncoin-spark-web/spark-a11ypagination.md) |
| 0.32 | 1 | [A11yKbd](../leboncoin-spark-web/spark-a11ykbd.md) |
| 0.33 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.33 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.33 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.33 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.33 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.33 | 1 | [ToolbarDemo](../huntabyte-bits-ui/docs-toolbardemo.md) |
| 0.33 | 1 | [A11yCombobox](../leboncoin-spark-web/spark-a11ycombobox.md) |
| 0.33 | 2 | [AvatarDemoLinkPreview](../huntabyte-bits-ui/docs-avatardemolinkpreview.md), [LinkPreviewDemo](../huntabyte-bits-ui/docs-linkpreviewdemo.md) |
| 0.33 | 1 | [A11yStepper](../leboncoin-spark-web/spark-a11ystepper.md) |
| 0.33 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/footer/footer.component.ts`
- Read on 2026-12-02
- Fingerprint `9a27b2842975`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
