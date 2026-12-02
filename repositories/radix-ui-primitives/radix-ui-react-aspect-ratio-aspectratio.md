---
component: radix-ui/primitives#packages/react/aspect-ratio/src/aspect-ratio.tsx:AspectRatio
name: AspectRatio
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 68.46
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.7
  token-compliance: 0.4
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-defaults
  - input-documentation
  - spacing-tokens
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingDisplay.kt:RatingDisplay
  - tusen-ai/naive-ui#src/menu/src/MenuDivider.tsx:MenuDivider
  - tusen-ai/naive-ui#src/dropdown/src/DropdownRenderOption.tsx:DropdownRenderOption
  - tailwindlabs/headlessui#playgrounds/vue/src/KeyCaster.vue:KeyCaster
  - radix-ui/primitives#packages/react/separator/src/separator.tsx:Separator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e1a04cce0412
---

# AspectRatio

[← all components](../../README.md) · 68.5 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AspectRatio
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AspectRatio"]{0.400, 0.800, 0.071, 0.700, 1.000, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ratio. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div               3 styles, 2 hardcoded
└─ Primitive.div  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (~) **Primitive.div** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.div | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title AspectRatio
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AspectRatio: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingDisplay: [0.82, 0.55]
    MenuDivider: [0.70, 0.53]
    DropdownRenderOption: [0.69, 0.27]
    KeyCaster: [0.62, 0.48]
    Separator: [0.26, 0.90]
    CascaderSubmenu: [0.25, 0.26]
    DropdownDivider: [0.19, 0.52]
    PopperAnchor: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [RatingDisplay](../leboncoin-spark-android/spark-ratingdisplay.md) |
| 0.18 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.18 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.18 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.19 | 1 | [Separator](radix-ui-react-separator-separator.md) |
| 0.19 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.19 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.19 | 1 | [PopperAnchor](radix-ui-react-popper-popperanchor.md) |
| 0.20 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.20 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.20 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.20 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.20 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.21 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.21 | 1 | [RatingInputSample](../leboncoin-spark-android/spark-catalog-ratinginputsample.md) |
| 0.21 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.21 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.21 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.21 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.21 | 2 | [ButtonSample](../leboncoin-spark-android/spark-buttonsample.md), [RatingsScenario](../leboncoin-spark-android/spark-catalog-ratingsscenario.md) |
| 0.21 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.21 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.21 | 1 | [AllComponentsShowcase](../leboncoin-spark-android/catalog-allcomponentsshowcase.md) |
| 0.21 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.21 | 1 | [RatingFull](../leboncoin-spark-android/spark-catalog-ratingfull.md) |
| 0.21 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.21 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.21 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.21 | 1 | [DismissableLayerBranch](radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.21 | 1 | [RatingDisplaySample](../leboncoin-spark-android/spark-catalog-ratingdisplaysample.md) |
| 0.22 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-password-toggle-field-page-page.md) |
| 0.22 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.22 | 1 | [PopperContent](radix-ui-react-popper-poppercontent.md) |
| 0.22 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/aspect-ratio/src/aspect-ratio.tsx`
- Read on 2026-12-02
- Fingerprint `e1a04cce0412`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
