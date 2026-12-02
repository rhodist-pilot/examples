---
component: huntabyte/bits-ui#docs/src/lib/components/toc/toc-tree.svelte:TocTree
name: TocTree
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 62.95
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7421
  resilience: 0.5
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - light-dependencies
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Color/ColorView.swift:ColorView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/ThemeView.swift:ThemeView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FileUpload/Main/View/FileUploadComponentsView.swift:FileUploadComponentsView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyView.swift:TypographyView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Dims/DimsView.swift:DimsView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3e6fb5c8573c
---

# TocTree

[← all components](../../README.md) · 63.0 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TocTree
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TocTree"]{1.000, 1.000, 0.800, 0.000, 0.000, 0.742, 0.938, 1.000, 0.000, 0.500, 0.375, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 74% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tree, level, activeUrl. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Dependency weight | Performance | 48% | The component delivers little code from outside its own repository. | The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

4 elements, nested 3 deep: 1 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul          when tree.items.length is true and level is less than 3
└─ li       when tree.items is true
   ├─ a     text from computed  ·  aria-current="(dynamic)"
   └─ Tree  when item.items.length is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Tree | `./toc-tree.svelte` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Toc](docs-toc.md) | 60.8 |

## How it compares

```mermaid
quadrantChart
    title TocTree
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TocTree: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorView: [0.82, 0.66]
    ThemeView: [0.80, 0.70]
    FileUploadComponentsView: [0.60, 0.71]
    TypographyView: [0.38, 0.79]
    DimsView +2 tied: [0.35, 0.90]
    SparkDotsIndicator: [0.26, 0.83]
    ContributorsList: [0.17, 0.53]
    BorderView: [0.08, 0.80]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [ColorView](../leboncoin-spark-ios/sparkdemo-colorview.md) |
| 0.19 | 1 | [ThemeView](../leboncoin-spark-ios/sparkdemo-themeview.md) |
| 0.22 | 1 | [FileUploadComponentsView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentsview.md) |
| 0.25 | 1 | [TypographyView](../leboncoin-spark-ios/sparkdemo-typographyview.md) |
| 0.25 | 3 | [DimsView](../leboncoin-spark-ios/sparkdemo-dimsview.md), [ElevationView](../leboncoin-spark-ios/sparkdemo-elevationview.md), [LayoutView](../leboncoin-spark-ios/sparkdemo-layoutview.md) |
| 0.27 | 1 | [SparkDotsIndicator](../leboncoin-spark-ios/sparkcomponentdotsindicator-sparkdotsindicator.md) |
| 0.28 | 1 | [ContributorsList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-contributorslist.md) |
| 0.29 | 1 | [BorderView](../leboncoin-spark-ios/sparkdemo-borderview.md) |
| 0.30 | 1 | [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) |
| 0.31 | 1 | [FeatureTogglesView](../leboncoin-spark-ios/sparkdemo-featuretogglesview.md) |
| 0.31 | 1 | [AccordionMountAnimationTest](../sveltejs-kit/tests-accordionmountanimationtest.md) |
| 0.31 | 1 | [CollapsibleMountAnimationTest](../sveltejs-kit/tests-collapsiblemountanimationtest.md) |
| 0.31 | 1 | [TooltipManyTest](../sveltejs-kit/tests-tooltipmanytest.md) |
| 0.32 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.32 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.32 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.32 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.32 | 1 | [SelectDemoTransition](docs-selectdemotransition.md) |
| 0.32 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.32 | 3 | [DateField](docs-datefield.md), [TooltipDemoSingleton](docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](docs-tooltipdemosingletonforcemount.md) |
| 0.32 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |
| 0.32 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.32 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.32 | 1 | [Projects](docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.32 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.32 | 1 | [NzListItemActions](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemactions.md) |
| 0.32 | 7 | [CalendarDemo](docs-calendardemo.md), [CalendarDemoMax](docs-calendardemomax.md), [CalendarDemoSelects](docs-calendardemoselects.md), [PaginationDemo](docs-paginationdemo.md), [PinInputDemo](docs-pininputdemo.md), [RatingGroupDemo](docs-ratinggroupdemo.md) and 1 more |
| 0.33 | 1 | [SelectDemo](docs-selectdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/toc/toc-tree.svelte`
- Read on 2026-12-02
- Fingerprint `3e6fb5c8573c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
