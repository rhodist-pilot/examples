---
component: leboncoin/spark-web#e2e/components/form/fields/DropdownMultipleField.tsx:DropdownMultipleField
name: DropdownMultipleField
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 50.76
dimensions:
  accessibility: null
  api-design: 0.7143
  code-quality: 0.9167
  composition: 0.75
  dependencies: 0.6486
  documentation: 0.0714
  i18n: 0
  performance: 0.4286
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 18
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - license-compatibility
  - null-tolerance
  - pluralization
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/components/form/fields/DropdownField.tsx:DropdownField
  - leboncoin/spark-web#e2e/components/form/fields/InputField.tsx:InputField
  - mui/base-ui#tabs/root/TabsRoot.mjs:TabsRoot
  - rhodist-pilot/primitives#apps/ssr-testing/app/radio-group/page.tsx:Page
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-preset.component.ts:NgAntdColorPreset
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 46e947bc28cd
---

# DropdownMultipleField

[← all components](../../README.md) · 50.8 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DropdownMultipleField
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownMultipleField"]{1.000, 0.714, 0.071, 0.000, 0.429, 0.917, 0.649, 0.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 | 43%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 65%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, value, onValueChange. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 19% | The component delivers 418.9 KB of code from outside its repository, most of it from downshift, @floating-ui/core, prop-types. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

20 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
FormField
├─ FormField.Label                     name "Hobbies"
├─ Dropdown
│  ├─ Dropdown.Trigger
│  │  └─ Dropdown.Value
│  └─ Dropdown.Popover
│     └─ Dropdown.Items
│        ├─ Dropdown.Item
│        │  ├─ Dropdown.ItemIndicator
│        │  └─ Dropdown.ItemText       name "Cooking"
│        ├─ Dropdown.Item
│        │  ├─ Dropdown.ItemIndicator
│        │  └─ Dropdown.ItemText       name "Gaming"
│        ├─ Dropdown.Item
│        │  ├─ Dropdown.ItemIndicator
│        │  └─ Dropdown.ItemText       name "Reading"
│        └─ Dropdown.Item
│           ├─ Dropdown.ItemIndicator
│           └─ Dropdown.ItemText       name "Sport"
└─ FormField.ErrorMessage              name "This field is invalid"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **FormField.Label** — Text written directly into the component, not through translation.
- (i) **Dropdown.ItemText** — Text written directly into the component, not through translation.
- (i) **Dropdown.ItemText** — Text written directly into the component, not through translation.
- (i) **Dropdown.ItemText** — Text written directly into the component, not through translation.
- (i) **Dropdown.ItemText** — Text written directly into the component, not through translation.
- (i) **FormField.ErrorMessage** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Dropdown | `@spark-ui/components/dropdown` | _not audited_ |
| [Dropdown.Item](spark-ui-components-dropdown-item.md) | `@spark-ui/components/dropdown` | 75.9 |
| [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) | `@spark-ui/components/dropdown` | 72.8 |
| [Dropdown.Items](spark-ui-components-dropdown-items.md) | `@spark-ui/components/dropdown` | 75.9 |
| [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) | `@spark-ui/components/dropdown` | 75.4 |
| [Dropdown.Popover](spark-ui-components-dropdown-popover.md) | `@spark-ui/components/dropdown` | 78.6 |
| [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) | `@spark-ui/components/dropdown` | 79.9 |
| [Dropdown.Value](spark-ui-components-dropdown-value.md) | `@spark-ui/components/dropdown` | 75.6 |
| FormField | `@spark-ui/components/form-field` | _not audited_ |
| [FormField.ErrorMessage](spark-ui-components-formfield-errormessage.md) | `@spark-ui/components/form-field` | 74.7 |
| [FormField.Label](spark-ui-components-formfield-label.md) | `@spark-ui/components/form-field` | 80.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title DropdownMultipleField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DropdownMultipleField: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownField: [0.82, 0.50]
    InputField: [0.35, 0.50]
    TabsRoot: [0.13, 0.82]
    Page · repo/ssr-testing: [0.13, 0.55]
    NgAntdColorPreset: [0.12, 0.90]
    Page · repo/ssr-testing: [0.11, 0.55]
    Page · repo/ssr-testing: [0.09, 0.55]
    MenuRadioGroupPlain: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.30 | 1 | [InputField](spark-inputfield.md) |
| 0.34 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.34 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.34 | 1 | [NgAntdColorPreset](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorpreset.md) |
| 0.34 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.35 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.35 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.35 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.35 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.35 | 1 | [SelectDemoCustom](../huntabyte-bits-ui/docs-selectdemocustom.md) |
| 0.36 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.36 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toast-page-page.md) |
| 0.36 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tooltip-page-page.md) |
| 0.37 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.37 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.37 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.37 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.37 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dropdown-menu-page-page.md) |
| 0.37 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.37 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-context-menu-page-page.md) |
| 0.37 | 1 | [DataAttrsTable](../huntabyte-bits-ui/docs-dataattrstable.md) |
| 0.37 | 1 | [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) |
| 0.37 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-hover-card-page-page.md) |
| 0.37 | 1 | [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) |
| 0.37 | 1 | [CssVarsTable](../huntabyte-bits-ui/docs-cssvarstable.md) |
| 0.37 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.38 | 1 | [MenubarMenuTest](../sveltejs-kit/tests-menubarmenutest.md) |
| 0.38 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.38 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.38 | 1 | [NzGraphMinimap](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphminimap.md) |
| 0.38 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.38 | 1 | [NzResizeHandles](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandles.md) |
| 0.38 | 1 | [SubCommand](../huntabyte-bits-ui/docs-subcommand.md) |
| 0.38 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.38 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.38 | 1 | [NzEmptyDefault](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzemptydefault.md) |
| 0.38 | 1 | [MenubarDemo](../huntabyte-bits-ui/docs-menubardemo.md) |
| 0.38 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/components/form/fields/DropdownMultipleField.tsx`
- Read on 2026-12-02
- Fingerprint `46e947bc28cd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
