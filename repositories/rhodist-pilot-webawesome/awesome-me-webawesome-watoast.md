---
name: WaToast
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/toast/toast.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 72.02
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no direct markup
  - no known vulnerabilities
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# WaToast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaToast
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaToast"]{1.0000, 1.0000, 0.2857, 0.7000, 0.1667, 0.9167, 0.5000, 0.5000, 0.6250, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 161721 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 32847 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.4 KB of code from outside its repository, most of it from @shoelace-style/localize, nanoid. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Security

- **Markup written around the framework.** Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaToast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaToast: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.52, 0.47]
    AlertDialogFlowRow: [0.52, 0.34]
    ContextMenuArea: [0.52, 0.77]
    HandlePopup: [0.52, 0.51]
    NodeResizeControl: [0.52, 0.35]
    Panel: [0.52, 0.45]
    ProvideBothDefaultProviders: [0.52, 0.56]
    SearchBar: [0.52, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](../compose-material3/material3-alertdialogcontent.md) | material3 | Jetpack Compose | 70.3 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogFlowRow](../compose-material3/material3-alertdialogflowrow.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ContextMenuArea](../compose-foundation/foundation-compose-foundation-contextmenu-contextmenuarea-a766ac9f-contextmenuarea.md) | foundation | Jetpack Compose | 88.1 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [HandlePopup](../compose-foundation/foundation-handlepopup.md) | foundation | Jetpack Compose | 72.6 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) | @xyflow/react | React | 62.9 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [Panel](../xyflow-xyflow/xyflow-react-panel.md) | @xyflow/react | React | 68.8 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [ProvideBothDefaultProviders](../compose-foundation/foundation-providebothdefaultproviders.md) | foundation | Jetpack Compose | 75.4 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
| [SearchBar](../compose-material3/material3-searchbar.md) | material3 | Jetpack Compose | 76.0 | Both can appear elsewhere on the page and show content, and have room for content. | Not found in either: what it is for. |
