---
component: vendor/chart-kit#dist/index.js:Sparkline
name: Sparkline
repository: vendor/chart-kit
origin: installed
owner: null
ownerSource: null
version: 3.0.1
score: 65.87
dimensions:
  accessibility: 0.8125
  api-design: 0.6
  code-quality: 0.9167
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 1
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/theming-icon.ts:ThemingIcon
  - tusen-ai/naive-ui#src/_internal/loading/src/Loading.tsx:Loading
  - tusen-ai/naive-ui#src/icon/src/Icon.ts:NIcon
  - huntabyte/bits-ui#docs/src/lib/components/demos/aspect-ratio-demo.svelte:AspectRatioDemo
  - mui/base-ui#field/root/FieldRoot.mjs:FieldRoot
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: d63c0ea9e13f
---

# Sparkline

[← all components](../../README.md) · 65.9 · react · vendor/chart-kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Sparkline
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Sparkline"]{0.813, 1.000, 0.600, 0.000, 0.000, 1.000, 0.917, 1.000, 1.000, 0.667, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 · 1 could not be checked | 81% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: values, label. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'label', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: values, label. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg          role="img"  ·  aria-label="(dynamic)"
├─ title     text from prop
└─ polyline
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **title** — Rhodist could not tell what kind of element \<title> is.
- (~) **polyline** — Rhodist could not tell what kind of element \<polyline> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Sparkline
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Sparkline: [0.93, 0.50] radius: 8, color: #1a7f37
    ThemingIcon: [0.82, 0.63]
    Loading: [0.62, 0.65]
    NIcon: [0.30, 0.17]
    AspectRatioDemo: [0.23, 0.51]
    FieldRoot: [0.17, 0.63]
    MenuItem: [0.15, 0.45]
    Ellipsis: [0.14, 0.10]
    MultipleContent: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [ThemingIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-themingicon.md) |
| 0.16 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.17 | 1 | [NIcon](../tusen-ai-naive-ui/naive-ui-nicon.md) |
| 0.18 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.18 | 1 | [FieldRoot](../mui-base-ui/base-ui-react-fieldroot.md) |
| 0.18 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.18 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.18 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.18 | 32 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 26 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 32. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/index.js`
- Read on 2026-12-02
- Fingerprint `d63c0ea9e13f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
