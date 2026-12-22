---
name: NzPopover
repository: rhodist-pilot/ng-zorro-antd
source: components/popover/popover.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 77.56
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzPopover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPopover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzPopover"]{1.0000, 1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 72553 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 181.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11131 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzPopover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPopover: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogPortal: [0.55, 0.39]
    CursorHandle: [0.55, 0.45]
    DialogPortal: [0.55, 0.39]
    Follower: [0.55, 0.34]
    ListboxOptions: [0.55, 0.50]
    MenuItems: [0.55, 0.49]
    NavigationMenuContent: [0.55, 0.44]
    NumberFieldScrubAreaCursor: [0.55, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Follower: what it is for and what it is made of. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-react-listboxoptions.md) | @headlessui/react | React | 77.7 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in ListboxOptions: what it is for and what it is made of. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-react-menuitems.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in MenuItems: what it is for and what it is made of. |
| [NavigationMenuContent](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenucontent.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in NavigationMenuContent: what it is for and what it is made of. |
| [NumberFieldScrubAreaCursor](../mui-base-ui/base-ui-react-numberfieldscrubareacursor.md) | @base-ui/react | React | 89.3 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for. Not found in NumberFieldScrubAreaCursor: what it is for and what it is made of. |
