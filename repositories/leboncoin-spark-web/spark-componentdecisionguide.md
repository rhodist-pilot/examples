---
component: leboncoin/spark-web#documentation/helpers/ComponentDecisionTree/ComponentDecisionGuide.tsx:ComponentDecisionGuide
name: ComponentDecisionGuide
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.29
dimensions:
  accessibility: 0.9444
  api-design: 0.75
  code-quality: 0.8526
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 0.2286
  performance: 0.4286
  resilience: 0
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 20
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - license-compatibility
  - pluralization
  - simple-functions
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-web#documentation/helpers/ComponentDecisionTree/ComponentGuide.tsx:ComponentGuide
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/scrollable-dialog.tsx:Example
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combinations/form.tsx:App
  - tailwindlabs/headlessui#playgrounds/react/page-examples/popover/popover.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/combobox-open-on-focus.tsx:Home
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f728ee604ba6
---

# ComponentDecisionGuide

[← all components](../../README.md) · 53.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComponentDecisionGuide
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComponentDecisionGuide"]{0.944, 1.000, 0.750, 0.071, 0.000, 0.429, 0.853, 0.297, 0.229, 0.000, 0.375, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 8 | 94% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 · 3 could not be checked | 43%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 85% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 2 | 23%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tree, components. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Translatable text | Internationalization | 29% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Complexity | Code Quality | 40% | No function in the component is too complex to follow. | The most complex function scores 22 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

30 elements, nested 9 deep: 4 interactive, 8 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                                       text from computed
├─ Card
│  └─ Card.Content
│     └─ Breadcrumb                       name "Guide navigation"  ·  text from i18n  ·  aria-label="Guide navigation"
│        └─ Fragment                      text from computed  ·  for each item
│           ├─ Breadcrumb.Separator       when i is greater than 0
│           └─ Breadcrumb.Item            text from computed
│              ├─ Breadcrumb.CurrentPage  text from prop  ·  when isCurrent is true
│              └─ Fragment                when isCurrent is false
│                 └─ Breadcrumb.Link
│                    └─ button            text from prop
└─ div                                    text from computed
   ├─ div                                 text from computed
   │  ├─ div                              text from computed  ·  when isLeaf is true
   │  │  └─ a                             when compInfo is true
   │  │     ├─ TextLink                   text from prop
   │  │     └─ div
   │  │        └─ img
   │  ├─ div                              when isLeaf is false
   │  │  ├─ p                             text from computed
   │  │  └─ div                           text from computed
   │  └─ div                              when history.length is greater than 1
   │     ├─ Button                        name "Previous"
   │     │  └─ Icon
   │     │     └─ ArrowLeft
   │     └─ Button                        name "Start over"
   │        └─ Icon
   │           └─ TrashOutline
   └─ div
      └─ ComponentDecisionTree
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ArrowLeft](spark-ui-icons-arrowleft.md) | `@spark-ui/icons` | 61.9 |
| Breadcrumb | `@spark-ui/components/breadcrumb` | _not audited_ |
| [Breadcrumb.CurrentPage](spark-ui-components-breadcrumb-currentpage.md) | `@spark-ui/components/breadcrumb` | 78.7 |
| Breadcrumb.Item | `@spark-ui/components/breadcrumb` | _not audited_ |
| [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) | `@spark-ui/components/breadcrumb` | 78.1 |
| Breadcrumb.Separator | `@spark-ui/components/breadcrumb` | _not audited_ |
| Button | `@spark-ui/components/button` | _not audited_ |
| Card | `@spark-ui/components/card` | _not audited_ |
| [Card.Content](spark-ui-components-card-content.md) | `@spark-ui/components/card` | 82.0 |
| [ComponentDecisionTree](spark-componentdecisiontree.md) | `.` | 37.9 |
| [Fragment](../sveltejs-svelte/svelte-fragment.md) | `react` | 55.4 |
| Icon | `@spark-ui/components/icon` | _not audited_ |
| TextLink | `@spark-ui/components/text-link` | _not audited_ |
| [TrashOutline](spark-ui-icons-trashoutline.md) | `@spark-ui/icons` | 61.9 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ComponentDecisionGuide
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentDecisionGuide: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentGuide: [0.82, 0.63]
    Example: [0.70, 0.85]
    App · playground-react: [0.56, 0.59]
    Home · playground-react: [0.40, 0.75]
    Home · playground-react +1 tied: [0.13, 0.10]
    Home · playground-react: [0.12, 0.10]
    Home · playground-react: [0.11, 0.80]
    Home · playground-react +1 tied: [0.08, 0.29]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [ComponentGuide](spark-componentguide.md) |
| 0.23 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.24 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-form-app.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.30 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-radio-group-radio-group-home.md) |
| 0.30 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) |
| 0.31 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.31 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.32 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.33 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.33 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.33 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.33 | 1 | [BackgroundColorPreview](spark-backgroundcolorpreview.md) |
| 0.33 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.33 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.33 | 1 | [FramerCommand](../huntabyte-bits-ui/docs-framercommand.md) |
| 0.33 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.34 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.35 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.35 | 1 | [DropdownWithinDialog](spark-dropdownwithindialog.md) |
| 0.35 | 1 | [A11yCard](spark-a11ycard.md) |
| 0.35 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.35 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.35 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.35 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.36 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.36 | 1 | [TextColorPreview](spark-textcolorpreview.md) |
| 0.36 | 1 | [RadioGroup](../tailwindlabs-headlessui/playground-vue-radiogroup.md) |
| 0.36 | 1 | [OutlineColorPreview](spark-outlinecolorpreview.md) |
| 0.36 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.36 | 1 | [RaycastCommand](../huntabyte-bits-ui/docs-raycastcommand.md) |
| 0.37 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/helpers/ComponentDecisionTree/ComponentDecisionGuide.tsx`
- Read on 2026-12-02
- Fingerprint `f728ee604ba6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
