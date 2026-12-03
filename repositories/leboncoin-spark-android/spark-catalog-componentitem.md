---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/ComponentItem.kt:ComponentItem
name: ComponentItem
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 65.79
dimensions:
  accessibility: null
  api-design: 0.9286
  code-quality: 0.9942
  composition: 0.75
  dependencies: 1
  documentation: 0.5
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - locale-aware-formatting
  - test-existence
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/RebrandedButtonsConfigurator.kt:ConfiguredRebrandedButton
  - shoelace-style/webawesome#packages/webawesome/src/components/format-bytes/format-bytes.ts:WaFormatBytes
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:Chip
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipDashed.kt:ChipDashed
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/RepeatableIconButton.kt:RepeatOnLongPress
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 247818607d46
---

# ComponentItem

[← all components](../../README.md) · 65.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ComponentItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ComponentItem"]{1.000, 0.929, 0.500, 0.000, 0.333, 0.994, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 93% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 99% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: component, onClick, isWidthExpanded, modifier, origin, countIndicator. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComponentItemWidthPreview](spark-catalog-componentitemwidthpreview.md) | 70.5 |

## How it compares

```mermaid
quadrantChart
    title ComponentItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredRebrandedButton: [0.82, 0.55]
    WaFormatBytes: [0.44, 0.56]
    Chip: [0.41, 0.90]
    ChipDashed: [0.36, 0.85]
    RepeatOnLongPress: [0.19, 0.59]
    Badge: [0.16, 0.78]
    RatingSimpleLarge: [0.13, 0.85]
    WaFormatNumber: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [ConfiguredRebrandedButton](spark-catalog-configuredrebrandedbutton.md) |
| 0.26 | 1 | [WaFormatBytes](../shoelace-style-webawesome/awesome-me-webawesome-waformatbytes.md) |
| 0.26 | 1 | [Chip](spark-chip.md) |
| 0.26 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.27 | 1 | [RepeatOnLongPress](spark-repeatonlongpress.md) |
| 0.27 | 1 | [Badge](spark-badge.md) |
| 0.27 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.27 | 1 | [WaFormatNumber](../shoelace-style-webawesome/awesome-me-webawesome-waformatnumber.md) |
| 0.27 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.28 | 1 | [ConfiguredCard](spark-catalog-configuredcard.md) |
| 0.28 | 1 | [Horizontal](spark-horizontal.md) |
| 0.28 | 1 | [CheckboxCardImageContentExample](spark-catalog-checkboxcardimagecontentexample.md) |
| 0.29 | 1 | [ButtonGroup](spark-catalog-buttongroup.md) |
| 0.29 | 1 | [ConfiguratorComponentScreen](spark-catalog-configuratorcomponentscreen.md) |
| 0.29 | 1 | [BadgeIntentPreview](spark-badgeintentpreview.md) |
| 0.29 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.29 | 1 | [NavHostSpark](spark-catalog-navhostspark.md) |
| 0.29 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.29 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.29 | 2 | [MainButton](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-mainbutton.md), [SupportButton](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) |
| 0.29 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.29 | 1 | [Spacer](spark-core-spacer.md) |
| 0.29 | 1 | [Progressbar](spark-progressbar.md) |
| 0.29 | 1 | [Vertical](spark-vertical.md) |
| 0.29 | 5 | [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md), [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md), [DialogClose](../mui-base-ui/base-ui-react-dialogclose.md), [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md), [PopoverClose](../mui-base-ui/base-ui-react-popoverclose.md) |
| 0.29 | 9 | [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md), [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md), [DialogBackdrop](../mui-base-ui/base-ui-react-dialogbackdrop.md), [DrawerBackdrop](../mui-base-ui/base-ui-react-drawerbackdrop.md), [ListboxSeparator](../mui-base-ui/base-ui-react-listboxseparator.md), [MenuCheckboxItemIndicator](../mui-base-ui/base-ui-react-menucheckboxitemindicator.md) and 3 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/ComponentItem.kt`
- Read on 2026-12-02
- Fingerprint `247818607d46`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
