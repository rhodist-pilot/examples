---
component: NG-ZORRO/ng-zorro-antd#components/float-button/float-button-content.component.ts:NzFloatButtonContent
name: NzFloatButtonContent
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 74.61
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4755
  resilience: 1
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/card/card-meta.component.ts:NzCardMeta
  - ant-design/ant-design#components/grid/row.tsx:Row
  - ant-design/ant-design#components/typography/Text.tsx:Typography.Text
  - NG-ZORRO/ng-zorro-antd#components/tabs/tab-add-button.component.ts:NzTabAddButton
  - NG-ZORRO/ng-zorro-antd#components/tabs/tab-close-button.component.ts:NzTabCloseButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: aa7f117fc4c4
---

# NzFloatButtonContent

[← all components](../../README.md) · 74.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzFloatButtonContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzFloatButtonContent"]{1.000, 1.000, 0.000, 0.400, 0.475, 0.938, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 48%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBadge, nzIcon, nzDescription, nzShape. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 61693 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Compressed bundle size | Performance | 45% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 10749 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 4 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-badge          when nzBadge is true
div               conditionally
└─ div
   ├─ div         when nzIcon is true
   │  └─ nz-icon
   ├─ div         when nzDescription is true and nzShape is 'square'
   └─ div         when nzDescription is false and nzIcon is false
      └─ nz-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-badge** — Rhodist could not tell what kind of element \<nz-badge> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzFloatButtonContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzFloatButtonContent: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCardMeta: [0.82, 0.55]
    Row: [0.30, 0.58]
    Typography.Text: [0.29, 0.50]
    NzTabAddButton +1 tied: [0.19, 0.61]
    NzTableTitleFooter: [0.17, 0.55]
    NzOptionItemGroup: [0.14, 0.58]
    NzFormItemFeedbackIcon: [0.09, 0.53]
    App: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.19 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.19 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.21 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.21 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.21 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.22 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.22 | 1 | [App](../tailwindlabs-headlessui/playground-vue-app.md) |
| 0.23 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.23 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.23 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.23 | 1 | [RatingStarView](../leboncoin-spark-ios/sparkcomponentrating-ratingstarview.md) |
| 0.23 | 1 | [Header](../tusen-ai-naive-ui/naive-ui-header.md) |
| 0.23 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.23 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.23 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.23 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.23 | 1 | [FloatingProvider](../tailwindlabs-headlessui/headlessui-react-floatingprovider.md) |
| 0.23 | 1 | [Skeleton.Circle](../leboncoin-spark-web/spark-ui-components-skeleton-circle.md) |
| 0.23 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.23 | 1 | [NzGraphMinimap](ng-zorro-antd-nzgraphminimap.md) |
| 0.23 | 1 | [NzTreeVirtualScrollView](ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.24 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.24 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.24 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.24 | 1 | [NzListEmpty](ng-zorro-antd-nzlistempty.md) |
| 0.24 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.24 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.24 | 4 | [Menu.Group](../leboncoin-spark-web/spark-ui-components-menu-group.md), [Menu.Portal](../leboncoin-spark-web/spark-ui-components-menu-portal.md), [Menu.Positioner](../leboncoin-spark-web/spark-ui-components-menu-positioner.md), [Menu.RadioGroup](../leboncoin-spark-web/spark-ui-components-menu-radiogroup.md) |
| 0.24 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.24 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/float-button/float-button-content.component.ts`
- Read on 2026-12-02
- Fingerprint `aa7f117fc4c4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
