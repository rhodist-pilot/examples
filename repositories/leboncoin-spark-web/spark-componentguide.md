---
component: leboncoin/spark-web#documentation/helpers/ComponentDecisionTree/ComponentGuide.tsx:ComponentGuide
name: ComponentGuide
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 54.55
dimensions:
  accessibility: 0.8816
  api-design: 0.75
  code-quality: 0.8842
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 0.15
  performance: 0.873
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
  - leboncoin/spark-web#documentation/helpers/ComponentDecisionTree/ComponentDecisionGuide.tsx:ComponentDecisionGuide
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/scrollable-dialog.tsx:Example
  - tailwindlabs/headlessui#playgrounds/react/page-examples/popover/popover.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/scrollable-page-with-dialog.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/combobox-open-on-focus.tsx:Home
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ca08da436bb6
---

# ComponentGuide

[← all components](../../README.md) · 54.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComponentGuide
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ComponentGuide"]{0.882, 1.000, 0.750, 0.071, 0.000, 0.873, 0.884, 0.297, 0.150, 0.000, 0.375, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 88% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 87% |
| Code Quality | 0.08 | 70% | 6 of 8 | 88% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 2 | 15%, below threshold |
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
| Translatable text | Internationalization | 19% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Keyboard operability | Accessibility | 25% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

19 elements, nested 4 deep: 4 interactive, 9 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div              text from computed
├─ nav           name "Guide navigation"  ·  text from i18n  ·  when history.length is greater than 1  ·  aria-label="Guide navigation"
│  └─ span       text from computed  ·  for each item
│     ├─ span    name "›"  ·  when i is greater than 0  ·  aria-hidden="true"
│     ├─ span    text from prop  ·  when isCurrent is true
│     └─ button  text from prop  ·  when isCurrent is false
├─ div           text from computed  ·  when isLeaf is true
│  ├─ div
│  │  ├─ p       name "Recommended component"
│  │  └─ p       text from computed
│  ├─ TextLink   name "View"  ·  when compInfo is true
│  └─ div
│     ├─ Button  name "← Back"
│     └─ Button  name "Start over"
└─ div           text from computed  ·  when isLeaf is false
   ├─ p          text from computed
   ├─ div        text from computed
   └─ div        when history.length is greater than 1
      └─ Button  name "← Back"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **TextLink** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button | `@spark-ui/components/button` | _not audited_ |
| TextLink | `@spark-ui/components/text-link` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ComponentGuide
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentGuide: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentDecisionGuide: [0.82, 0.40]
    Example: [0.78, 0.67]
    Home · playground-react: [0.52, 0.59]
    Home · playground-react: [0.33, 0.36]
    Home · playground-react +1 tied: [0.14, 0.10]
    Home · playground-react: [0.13, 0.10]
    App · playground-react: [0.11, 0.47]
    Home · playground-react +1 tied: [0.08, 0.24]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [ComponentDecisionGuide](spark-componentdecisionguide.md) |
| 0.22 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.25 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) |
| 0.31 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.31 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-form-app.md) |
| 0.31 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.32 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.33 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.33 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.33 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.33 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.33 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.33 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.34 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.34 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.34 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.34 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-radio-group-radio-group-home.md) |
| 0.34 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.34 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.35 | 1 | [BackgroundColorPreview](spark-backgroundcolorpreview.md) |
| 0.35 | 1 | [DropdownWithinDialog](spark-dropdownwithindialog.md) |
| 0.35 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.35 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) |
| 0.36 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.36 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.36 | 1 | [FramerCommand](../huntabyte-bits-ui/docs-framercommand.md) |
| 0.36 | 1 | [TextColorPreview](spark-textcolorpreview.md) |
| 0.37 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) |
| 0.37 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/helpers/ComponentDecisionTree/ComponentGuide.tsx`
- Read on 2026-12-02
- Fingerprint `ca08da436bb6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
