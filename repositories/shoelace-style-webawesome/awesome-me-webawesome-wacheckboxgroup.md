---
component: shoelace-style/webawesome#packages/webawesome/src/components/checkbox-group/checkbox-group.ts:WaCheckboxGroup
name: WaCheckboxGroup
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 75.71
dimensions:
  accessibility: 0.8
  api-design: 0.8214
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: 1
  performance: 0.1667
  resilience: 1
  security: 0.8261
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - boolean-input-hygiene
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - no-known-vulnerabilities
  - no-raw-markup
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/timeline-item/timeline-item.ts:WaTimelineItem
  - shoelace-style/webawesome#packages/webawesome/src/components/badge/badge.ts:WaBadge
  - shoelace-style/webawesome#packages/webawesome/src/components/accordion-item/accordion-item.ts:WaAccordionItem
  - shoelace-style/webawesome#packages/webawesome/src/components/card/card.ts:WaCard
  - shoelace-style/webawesome#packages/webawesome/src/components/divider/divider.ts:WaDivider
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1e6c01eb5bef
---

# WaCheckboxGroup

[← all components](../../README.md) · 75.7 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaCheckboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaCheckboxGroup"]{0.800, 1.000, 0.821, 0.286, 0.700, 0.167, 0.917, 0.500, 1.000, 1.000, 1.000, 1.000, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 82% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Boolean inputs | API Design | 50% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: withHint / withLabel. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 151014 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 28890 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
fieldset
├─ label    aria-hidden="(dynamic)"
│  └─ slot  text from prop  ·  slot: label
├─ div      name "label"  ·  role="group"  ·  aria-labelledby="label"  ·  aria-describedby="hint"
│  └─ slot  slot: default
└─ slot     text from prop  ·  slot: hint  ·  aria-hidden="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaCheckboxGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaCheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTimelineItem: [0.82, 0.48]
    WaBadge: [0.51, 0.51]
    WaAccordionItem: [0.32, 0.10]
    WaCard: [0.32, 0.19]
    WaDivider: [0.29, 0.77]
    WaCallout: [0.16, 0.31]
    WaCarouselItem: [0.13, 0.29]
    NzRibbon: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.33 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.35 | 1 | [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) |
| 0.35 | 1 | [WaCard](awesome-me-webawesome-wacard.md) |
| 0.36 | 1 | [WaDivider](awesome-me-webawesome-wadivider.md) |
| 0.37 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.38 | 1 | [WaCarouselItem](awesome-me-webawesome-wacarouselitem.md) |
| 0.39 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.39 | 1 | [WaScroller](awesome-me-webawesome-wascroller.md) |
| 0.39 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.39 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.40 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.40 | 1 | [WaTimeline](awesome-me-webawesome-watimeline.md) |
| 0.40 | 1 | [BadgeGroup](../acme-design-system/fixture-feature-react-wrapper-badgegroup.md) |
| 0.40 | 1 | [WaTag](awesome-me-webawesome-watag.md) |
| 0.40 | 1 | [ButtonGroup](../tusen-ai-naive-ui/naive-ui-buttongroup.md) |
| 0.40 | 1 | [ChipGroup](../acme-design-system/fixture-feature-vue-indirection-chipgroup.md) |
| 0.41 | 1 | [FloatButtonGroup](../tusen-ai-naive-ui/naive-ui-floatbuttongroup.md) |
| 0.41 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.41 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.41 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.41 | 1 | [WaPopup](awesome-me-webawesome-wapopup.md) |
| 0.41 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) |
| 0.42 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.42 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.42 | 1 | [NMenuOptionGroup](../tusen-ai-naive-ui/naive-ui-nmenuoptiongroup.md) |
| 0.42 | 1 | [VisuallyHidden](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.42 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.42 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.42 | 1 | [ScrollAreaDemoCustom](../huntabyte-bits-ui/docs-scrollareademocustom.md) |
| 0.42 | 1 | [WaQrCode](awesome-me-webawesome-waqrcode.md) |
| 0.42 | 1 | [ContextMenuTrigger](../huntabyte-bits-ui/bits-ui-contextmenutrigger.md) |
| 0.42 | 1 | [WaButtonGroup](awesome-me-webawesome-wabuttongroup.md) |
| 0.42 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.42 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |
| 0.43 | 1 | [MenuSubDirectionTest](../sveltejs-kit/tests-menusubdirectiontest.md) |
| 0.43 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.43 | 1 | [SliderThumb](../huntabyte-bits-ui/bits-ui-sliderthumb.md) |
| 0.43 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.43 | 1 | [DateFieldSegment](../huntabyte-bits-ui/bits-ui-datefieldsegment.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/checkbox-group/checkbox-group.ts`
- Read on 2026-12-02
- Fingerprint `1e6c01eb5bef`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
