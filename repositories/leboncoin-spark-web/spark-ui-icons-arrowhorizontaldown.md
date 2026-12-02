---
component: leboncoin/spark-web#packages/icons/src/icons/ArrowHorizontalDown.tsx:ArrowHorizontalDown
name: ArrowHorizontalDown
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 61.91
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: null
  performance: 1
  resilience: null
  security: 0.8261
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - no-raw-markup
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/icons/src/icons/AccountFill.tsx:AccountFill
  - leboncoin/spark-web#packages/icons/src/icons/AccountOutline.tsx:AccountOutline
  - leboncoin/spark-web#packages/icons/src/icons/Activity.tsx:Activity
  - leboncoin/spark-web#packages/icons/src/icons/AddFill.tsx:AddFill
  - leboncoin/spark-web#packages/icons/src/icons/AddImageFill.tsx:AddImageFill
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f69b7e2e6dae
---

# ArrowHorizontalDown

[← all components](../../README.md) · 61.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ArrowHorizontalDown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["ArrowHorizontalDown"]{1.000, 0.500, 0.100, 0.000, 1.000, 1.000, 1.000, 0.375, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 4 of 4 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | 77.3 |
| [Select.Trigger](spark-ui-components-select-trigger.md) | 77.5 |
| [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) | 81.2 |
| [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) | 81.5 |

## Measures the same as

Rhodist measured this component as identical to at least 6 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [AccountFill](spark-ui-icons-accountfill.md) | identical |
| [AccountOutline](spark-ui-icons-accountoutline.md) | identical |
| [Activity](spark-ui-icons-activity.md) | identical |
| [AddFill](spark-ui-icons-addfill.md) | identical |
| [AddImageFill](spark-ui-icons-addimagefill.md) | identical |
| [AddImageOutline](spark-ui-icons-addimageoutline.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ArrowHorizontalDown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ArrowHorizontalDown +40 identical: [0.93, 0.50] radius: 8, color: #1a7f37
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 40 | [AccountFill](spark-ui-icons-accountfill.md), [AccountOutline](spark-ui-icons-accountoutline.md), [Activity](spark-ui-icons-activity.md), [AddFill](spark-ui-icons-addfill.md), [AddImageFill](spark-ui-icons-addimagefill.md), [AddImageOutline](spark-ui-icons-addimageoutline.md) and 34 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 40. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/icons/src/icons/ArrowHorizontalDown.tsx`
- Read on 2026-12-02
- Fingerprint `f69b7e2e6dae`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
