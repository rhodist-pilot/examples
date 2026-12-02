---
component: NG-ZORRO/ng-zorro-antd#components/list/list-item-meta-cell.ts:NzListItemMetaDescription
name: NzListItemMetaDescription
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 74.64
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.488
  resilience: null
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/dropdown/dropdown-menu.component.ts:NzDropdownMenu
  - tusen-ai/naive-ui#src/typography/src/a.tsx:A
  - tusen-ai/naive-ui#src/input/src/InputGroup.tsx:InputGroup
  - tusen-ai/naive-ui#src/layout/src/LayoutHeader.tsx:LayoutHeader
  - tusen-ai/naive-ui#src/upload/src/UploadDragger.tsx:UploadDragger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0bae7fd9788a
---

# NzListItemMetaDescription

[← all components](../../README.md) · 74.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzListItemMetaDescription
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzListItemMetaDescription"]{1.000, 1.000, 0.000, 0.440, 0.488, 0.938, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 49%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 57001 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Compressed bundle size | Performance | 49% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 10333 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ ng-content  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzListItemMetaDescription
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzListItemMetaDescription: [0.93, 0.50] radius: 8, color: #1a7f37
    NzDropdownMenu: [0.82, 0.48]
    A +3 tied: [0.53, 0.42]
    InputGroupLabel: [0.50, 0.28]
    Steps: [0.41, 0.16]
    AlertDescription: [0.19, 0.10]
    MenuDivider: [0.10, 0.41]
    UploadFileList: [0.09, 0.35]
    DropdownRenderOption: [0.08, 0.22]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [NzDropdownMenu](ng-zorro-antd-nzdropdownmenu.md) |
| 0.07 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.07 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.08 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.10 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.11 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.11 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.12 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.12 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.12 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.12 | 1 | [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.13 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.13 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.13 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.13 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.13 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.14 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.14 | 1 | [FooterCol](ng-zorro-antd-footercol.md) |
| 0.14 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.14 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.14 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.15 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.15 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.15 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.15 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.15 | 1 | [DividerSeparatorUIView](../leboncoin-spark-ios/spark-dividerseparatoruiview.md) |
| 0.15 | 1 | [ButtonUIImageView](../leboncoin-spark-ios/spark-buttonuiimageview.md) |
| 0.16 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.16 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.16 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.16 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.16 | 1 | [RatingStarUIView](../leboncoin-spark-ios/spark-ratingstaruiview.md) |
| 0.16 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.16 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.16 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.16 | 2 | [Table · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-markdown-table-table.md), [Table · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-table-table-table.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/list-item-meta-cell.ts`
- Read on 2026-12-02
- Fingerprint `0bae7fd9788a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
