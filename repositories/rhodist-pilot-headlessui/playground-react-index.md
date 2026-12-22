---
name: Index
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/suspense/portal.tsx
framework: React
written or installed: written
owner: none
score: 44.77
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - loading state handling
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Index

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Index
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Index"]{1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.2222, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MyComponentLazy"] --> c["Index"]
  p1["Portal"] --> c
  p2["Suspense"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Index
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Index: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogPortal: [0.55, 0.93]
    CursorHandle: [0.55, 0.97]
    DialogPortal: [0.55, 0.94]
    Follower: [0.55, 0.89]
    ListboxOptions: [0.55, 0.97]
    MenuItems: [0.55, 0.97]
    NavigationMenuContent: [0.55, 0.97]
    NumberFieldScrubAreaCursor: [0.55, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Follower: what it is for and what it is made of. |
| [ListboxOptions](headlessui-react-listboxoptions.md) | @headlessui/react | React | 77.7 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in ListboxOptions: what it is for and what it is made of. |
| [MenuItems](headlessui-react-menuitems.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in MenuItems: what it is for and what it is made of. |
| [NavigationMenuContent](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenucontent.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in NavigationMenuContent: what it is for and what it is made of. |
| [NumberFieldScrubAreaCursor](../mui-base-ui/base-ui-react-numberfieldscrubareacursor.md) | @base-ui/react | React | 89.3 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in NumberFieldScrubAreaCursor: what it is for and what it is made of. |
