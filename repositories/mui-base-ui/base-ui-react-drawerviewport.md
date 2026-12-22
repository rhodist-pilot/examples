---
name: DrawerViewport
repository: mui/base-ui
source: drawer/viewport/DrawerViewport.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.43
findings:
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DrawerViewport

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DrawerViewport
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DrawerViewport"]{1.0000, 0.8333, 0.8571, 0.8572, 0.5200, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 180. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 828 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 91362 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11507 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DialogViewport"] --> c["DrawerViewport"]
  p1["DrawerViewportContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DrawerViewport
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DrawerViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel.Slide: [0.48, 0.48]
    Logo: [0.48, 0.33]
    NzAlertMarquee: [0.48, 0.51]
    WaTooltip: [0.48, 0.32]
    AlertDialog.Overlay: [0.46, 0.37]
    Avatar.Placeholder: [0.46, 0.48]
    CollapsibleContent: [0.46, 0.43]
    ComboboxArrow: [0.46, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Carousel.Slide](../rhodist-pilot-spark-web/spark-ui-components-carousel-slide.md) | @spark-ui/components | React | 81.0 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [Logo](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) | docs | Svelte | 72.5 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [NzAlertMarquee](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) | ng-zorro-antd | Angular | 83.2 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [WaTooltip](../rhodist-pilot-webawesome/awesome-me-webawesome-watooltip.md) | @awesome.me/webawesome | Lit | 71.6 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in AlertDialog.Overlay: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in Avatar.Placeholder: what it is for and what it is made of. |
| [CollapsibleContent](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsiblecontent.md) | @radix-ui/react-collapsible | React | 78.0 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in CollapsibleContent: what it is for and what it is made of. |
| [ComboboxArrow](base-ui-react-comboboxarrow.md) | @base-ui/react | React | 84.6 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxArrow: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
