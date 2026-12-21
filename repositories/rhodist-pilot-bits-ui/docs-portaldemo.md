---
name: PortalDemo
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/portal-demo.svelte
framework: Svelte
written or installed: written
owner: none
score: 61.5
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PortalDemo

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PortalDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["PortalDemo"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BitsConfig"] --> c["PortalDemo"]
  p1["Portal"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PortalDemo
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PortalDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    ExposedDropdownMenuBox: [0.55, 0.94]
    NavigationMenuContent: [0.55, 0.92]
    Notifications: [0.55, 0.72]
    Scrim: [0.55, 0.55]
    AlertDialogPortal: [0.53, 0.66]
    CursorHandle: [0.53, 0.72]
    DialogPortal: [0.53, 0.66]
    Follower: [0.53, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ExposedDropdownMenuBox](../compose-material3/material3-exposeddropdownmenubox.md) | material3 | Jetpack Compose | 87.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in ExposedDropdownMenuBox: what it is for and what it is made of. |
| [NavigationMenuContent](../mui-base-ui/base-ui-react-navigationmenucontent.md) | @base-ui/react | React | 86.9 | Both can appear elsewhere on the page and appear only sometimes. | Not found in NavigationMenuContent: what it is for and what it is made of. |
| [Notifications](../react-component-notification/rc-component-notification-notifications.md) | @rc-component/notification | React | 74.4 | Both can appear elsewhere on the page and appear only sometimes. | Not found in Notifications: what it is for and what it is made of. |
| [Scrim](../compose-material3/material3-commonmain-androidx-compose-material3-modalbottomsheet-scrim.md) | material3 | Jetpack Compose | 64.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in Scrim: what it is for and what it is made of. |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page and appear only sometimes. | Only AlertDialogPortal can show content. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page and appear only sometimes. | Only CursorHandle can show content. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page and appear only sometimes. | Only DialogPortal can show content. Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page and appear only sometimes. | Only Follower can show content. Not found in Follower: what it is for and what it is made of. |
