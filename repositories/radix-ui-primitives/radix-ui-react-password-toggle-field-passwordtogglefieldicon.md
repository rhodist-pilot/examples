---
component: radix-ui/primitives#packages/react/password-toggle-field/src/password-toggle-field.tsx:PasswordToggleFieldIcon
name: PasswordToggleFieldIcon
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 0.2.1
score: 69.25
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.785
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5715
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - simple-functions
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - usage-examples
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/arrow/src/arrow.tsx:Arrow
  - tusen-ai/naive-ui#src/_internal/icons/Add.tsx:Add
  - tusen-ai/naive-ui#src/_internal/icons/Backward.tsx:Backward
  - tusen-ai/naive-ui#src/_internal/icons/ChevronDownFilled.tsx:ChevronDownFilled
  - tusen-ai/naive-ui#src/_internal/icons/ChevronLeft.tsx:ChevronLeft
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e7d6c388077c
---

# PasswordToggleFieldIcon

[← all components](../../README.md) · 69.3 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PasswordToggleFieldIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PasswordToggleFieldIcon"]{1.000, 1.000, 0.800, 0.143, 0.700, 0.572, 0.785, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 2 | 57%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 79% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopePasswordToggleField. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 14% | The component depends on few packages at run time. | The component declares 9 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:255` | `no-unused-vars` | error | Parameter 'onFocus' is declared but never used. Unused parameters should start with a '_'. |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:260` | `no-unused-vars` | error | Parameter 'tabIndex' is declared but never used. Unused parameters should start with a '_'. |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:459` | `no-unused-vars` | error | Parameter 'children' is declared but never used. Unused parameters should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.svg  text from computed  ·  aria-hidden="true"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.svg | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PasswordToggleFieldIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PasswordToggleFieldIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Arrow: [0.82, 0.90]
    Add +8 tied: [0.69, 0.31]
    ArrowBack +2 tied: [0.63, 0.35]
    ArrowUp +3 tied: [0.27, 0.34]
    Stackblitz: [0.23, 0.38]
    EyeOff: [0.23, 0.31]
    File: [0.22, 0.31]
    Photo: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Arrow](radix-ui-react-arrow-arrow.md) |
| 0.22 | 9 | [Add](../tusen-ai-naive-ui/naive-ui-add.md), [Backward](../tusen-ai-naive-ui/naive-ui-backward.md), [ChevronDownFilled](../tusen-ai-naive-ui/naive-ui-chevrondownfilled.md), [ChevronLeft](../tusen-ai-naive-ui/naive-ui-chevronleft.md), [ChevronRight](../tusen-ai-naive-ui/naive-ui-chevronright.md), [Forward](../tusen-ai-naive-ui/naive-ui-forward.md) and 3 more |
| 0.22 | 3 | [ArrowBack](../tusen-ai-naive-ui/naive-ui-arrowback.md), [Empty](../tusen-ai-naive-ui/naive-ui-src-internal-icons-empty-empty.md), [MinimizeIcon](../tusen-ai-naive-ui/naive-ui-minimizeicon.md) |
| 0.23 | 4 | [ArrowUp](../tusen-ai-naive-ui/naive-ui-arrowup.md), [Checkmark](../tusen-ai-naive-ui/naive-ui-checkmark.md), [MaximizeIcon](../tusen-ai-naive-ui/naive-ui-maximizeicon.md), [ResizeSmall](../tusen-ai-naive-ui/naive-ui-resizesmall.md) |
| 0.23 | 1 | [Stackblitz](../huntabyte-bits-ui/docs-stackblitz.md) |
| 0.23 | 1 | [EyeOff](../tusen-ai-naive-ui/naive-ui-eyeoff.md) |
| 0.23 | 1 | [File](../tusen-ai-naive-ui/naive-ui-file.md) |
| 0.23 | 1 | [Photo](../tusen-ai-naive-ui/naive-ui-photo.md) |
| 0.23 | 1 | [XCom](../huntabyte-bits-ui/docs-xcom.md) |
| 0.23 | 1 | [FormMessage](radix-ui-react-form-formmessage.md) |
| 0.23 | 1 | [FormLabel](radix-ui-react-form-formlabel.md) |
| 0.23 | 2 | [Claude](../huntabyte-bits-ui/docs-claude.md), [Github](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-github-github.md) |
| 0.24 | 5 | [ArrowDown](../tusen-ai-naive-ui/naive-ui-arrowdown.md), [FastBackward](../tusen-ai-naive-ui/naive-ui-fastbackward.md), [FastForward](../tusen-ai-naive-ui/naive-ui-fastforward.md), [Filter](../tusen-ai-naive-ui/naive-ui-filter.md), [More](../tusen-ai-naive-ui/naive-ui-more.md) |
| 0.24 | 9 | [AccountFill](../leboncoin-spark-web/spark-ui-icons-accountfill.md), [AccountOutline](../leboncoin-spark-web/spark-ui-icons-accountoutline.md), [Activity](../leboncoin-spark-web/spark-ui-icons-activity.md), [AddFill](../leboncoin-spark-web/spark-ui-icons-addfill.md), [AddImageFill](../leboncoin-spark-web/spark-ui-icons-addimagefill.md), [AddImageOutline](../leboncoin-spark-web/spark-ui-icons-addimageoutline.md) and 3 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/password-toggle-field/src/password-toggle-field.tsx`
- Read on 2026-12-02
- Fingerprint `e7d6c388077c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
