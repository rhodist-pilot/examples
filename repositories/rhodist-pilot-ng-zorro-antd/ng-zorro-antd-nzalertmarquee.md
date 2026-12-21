---
name: NzAlertMarquee
repository: rhodist-pilot/ng-zorro-antd
source: components/alert/alert-marquee.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 83.2
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzAlertMarquee

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzAlertMarquee
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzAlertMarquee"]{1.0000, 1.0000, 1.0000, 0.0000, 0.7000, 0.5952, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzPauseOnHover, nzSpeed. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzAlertMarquee
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzAlertMarquee: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel.Slide: [0.48, 0.46]
    DrawerViewport: [0.48, 0.49]
    Logo: [0.48, 0.32]
    WaTooltip: [0.48, 0.31]
    AlertDialog.Overlay: [0.46, 0.36]
    Avatar.Placeholder: [0.46, 0.47]
    CollapsibleContent: [0.46, 0.41]
    ComboboxArrow: [0.46, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Carousel.Slide](../rhodist-pilot-spark-web/spark-ui-components-carousel-slide.md) | @spark-ui/components | React | 81.0 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) | @base-ui/react | React | 82.4 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [Logo](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) | docs | Svelte | 72.5 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [WaTooltip](../rhodist-pilot-webawesome/awesome-me-webawesome-watooltip.md) | @awesome.me/webawesome | Lit | 71.6 | Both can be hidden and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in AlertDialog.Overlay: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in Avatar.Placeholder: what it is for and what it is made of. |
| [CollapsibleContent](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsiblecontent.md) | @radix-ui/react-collapsible | React | 78.0 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in CollapsibleContent: what it is for and what it is made of. |
| [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md) | @base-ui/react | React | 83.7 | Both can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxArrow: what it is for and what it is made of. |
