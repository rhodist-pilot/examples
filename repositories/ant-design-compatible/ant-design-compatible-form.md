---
component: ant-design/compatible#es/form/Form.js:Form
name: Form
repository: ant-design/compatible
origin: installed
owner: null
ownerSource: null
version: 5.1.5
score: 63.72
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.8667
  composition: 0
  dependencies: 1
  documentation: 0.1
  i18n: null
  performance: 0.5715
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
similar:
  - leboncoin/spark-web#packages/components/src/textarea/TextareaGroup.tsx:TextareaGroup
  - ant-design/ant-design-icons#es/icons/AccountBookFilled.js:AccountBookFilled
  - ant-design/ant-design-icons#es/icons/AccountBookOutlined.js:AccountBookOutlined
  - ant-design/ant-design-icons#es/icons/AccountBookTwoTone.js:AccountBookTwoTone
  - ant-design/ant-design-icons#es/icons/AimOutlined.js:AimOutlined
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 65af7cb53f61
---

# Form

[← all components](../../README.md) · 63.7 · react · ant-design/compatible

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Form
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Form"]{1.000, 1.000, 0.100, 0.000, 0.572, 0.867, 1.000, 0.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 57%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 87% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 0 of 3 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Runtime dependencies | Performance | 14% | The component depends on few packages at run time. | The component declares 9 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 12 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 66732 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 19% | The component delivers 420.4 KB of code from outside its repository, most of it from @ant-design/cssinjs, async-validator, rc-form. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Compressed bundle size | Performance | 47% | Gzipped bundle is 10552 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

12 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/form/Form.js:1` | `no-func-assign` | error | '_typeof' is a function. |
| `es/form/Form.js:2` | `no-unused-expressions` | error | Expected expression to be used |
| `es/form/Form.js:3` | `no-unused-expressions` | error | Expected expression to be used |
| `es/form/Form.js:7` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `es/form/Form.js:8` | `no-unsafe-finally` | error | Unsafe `finally` block. |
| `es/form/Form.js:8` | `no-unsafe-finally` | error | Unsafe `finally` block. |
| `es/form/Form.js:8` | `no-unused-expressions` | error | Expected expression to be used |
| `es/form/Form.js:10` | `no-func-assign` | error | '_extends' is a function. |
| `es/form/Form.js:15` | `no-func-assign` | error | '_setPrototypeOf' is a function. |
| `es/form/Form.js:19` | `no-unused-vars` | error | Catch parameter 'e' is caught but never used. |
| `es/form/Form.js:20` | `no-func-assign` | error | '_getPrototypeOf' is a function. |
| `es/form/Form.js:39` | `no-unused-vars` | error | Variable 'FormLayouts' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Form
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Form | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Form: [0.93, 0.50] radius: 8, color: #1a7f37
    TextareaGroup: [0.82, 0.90]
    AccountBookFilled +38 tied: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [TextareaGroup](../leboncoin-spark-web/spark-ui-components-textareagroup.md) |
| 0.13 | 39 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 33 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 39. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/form/Form.js`
- Read on 2026-12-02
- Fingerprint `65af7cb53f61`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
