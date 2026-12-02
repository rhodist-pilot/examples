---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/button/components/button.svelte:Button
name: Button
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 62.94
dimensions:
  accessibility: 0.5
  api-design: 0.5667
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.9341
  resilience: 0.4
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - semantic-elements
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-web#packages/components/src/stepper/StepperButton.tsx:Stepper.DecrementButton
  - leboncoin/spark-web#packages/components/src/stepper/StepperButton.tsx:Stepper.IncrementButton
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItem.tsx:Accordion.Item
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItemContent.tsx:Accordion.ItemContent
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogAction.tsx:AlertDialog.Action
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2045c98b07da
---

# Button

[← all components](../../README.md) · 62.9 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Button"]{0.500, 1.000, 0.567, 0.071, 0.000, 0.934, 1.000, 1.000, 0.400, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 57%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 93% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: href, type, children, disabled, ref. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: href, type, children, disabled, ref. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Input defaults | API Design | 40% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 40% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
svelte:element  aria-disabled="(dynamic)"  ·  role="(dynamic)"
└─ slot         slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **svelte:element** — Rhodist could not tell what kind of element \<svelte:element> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button: [0.93, 0.50] radius: 8, color: #1a7f37
    Stepper.DecrementButton +1 tied: [0.82, 0.79]
    Accordion.Item +12 tied: [0.69, 0.85]
    Hidden: [0.61, 0.63]
    Slider.Control +2 tied: [0.37, 0.69]
    Menu.CheckboxItem +1 tied: [0.30, 0.90]
    NzAvatarGroup +10 tied: [0.26, 0.74]
    NzFormItem: [0.23, 0.64]
    LoadingBarProvider: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.24 | 13 | [Accordion.Item](../leboncoin-spark-web/spark-ui-components-accordion-item.md), [Accordion.ItemContent](../leboncoin-spark-web/spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](../leboncoin-spark-web/spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](../leboncoin-spark-web/spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](../leboncoin-spark-web/spark-ui-components-alertdialog-trigger.md), [Dialog.Close](../leboncoin-spark-web/spark-ui-components-dialog-close.md) and 7 more |
| 0.24 | 1 | [Hidden](../tailwindlabs-headlessui/headlessui-vue-hidden.md) |
| 0.24 | 3 | [Slider.Control](../leboncoin-spark-web/spark-ui-components-slider-control.md), [Slider.Indicator](../leboncoin-spark-web/spark-ui-components-slider-indicator.md), [Slider.Track](../leboncoin-spark-web/spark-ui-components-slider-track.md) |
| 0.24 | 2 | [Menu.CheckboxItem](../leboncoin-spark-web/spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](../leboncoin-spark-web/spark-ui-components-menu-radioitem.md) |
| 0.24 | 11 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md), [NzContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcontent.md), [NzFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfooter.md), [NzFormSplit](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.24 | 1 | [NzFormItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitem.md) |
| 0.24 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.25 | 2 | [Meter.Label](../leboncoin-spark-web/spark-ui-components-meter-label.md), [Progress.Label](../leboncoin-spark-web/spark-ui-components-progress-label.md) |
| 0.25 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.25 | 1 | [Avatar.Image](../leboncoin-spark-web/spark-ui-components-avatar-image.md) |
| 0.25 | 1 | [PopoverOverlay](../tailwindlabs-headlessui/headlessui-vue-popoveroverlay.md) |
| 0.25 | 1 | [Collapsible.Content](../leboncoin-spark-web/spark-ui-components-collapsible-content.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/button/components/button.svelte`
- Read on 2026-12-02
- Fingerprint `2045c98b07da`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
