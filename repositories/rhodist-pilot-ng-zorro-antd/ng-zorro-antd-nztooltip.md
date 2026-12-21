---
name: NzTooltip
repository: rhodist-pilot/ng-zorro-antd
source: components/tooltip/tooltip.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 76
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
rhodist version: source-42e1f44fabbe
---

# NzTooltip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTooltip
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTooltip"]{1.0000, 1.0000, 0.0000, 0.4800, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 62435 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10101 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTooltip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogPortal: [0.55, 0.41]
    Announce: [0.55, 0.54]
    ComboboxOptions: [0.55, 0.43]
    ContextMenuPortal: [0.55, 0.37]
    CursorHandle: [0.55, 0.48]
    DialogPortal: [0.55, 0.42]
    DndContext: [0.55, 0.23]
    DragOverlay: [0.55, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Announce: what it is for. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-react-comboboxoptions.md) | @headlessui/react | React | 71.6 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ComboboxOptions: what it is for. |
| [ContextMenuPortal](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuportal.md) | @radix-ui/react-context-menu | React | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ContextMenuPortal: what it is for. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) | @dnd-kit/core | React | 60.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in DndContext: what it is for. |
| [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) | @dnd-kit/core | React | 63.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in DragOverlay: what it is for. |
