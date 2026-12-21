---
name: SiteHeader
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/site-header.svelte
framework: Svelte
written or installed: written
owner: none
score: 59.17
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - link name
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SiteHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SiteHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["SiteHeader"]{0.6923, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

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

#### Accessibility

- **Link names.** Give every link a name assistive technology can announce, one that says where it goes: visible text, a labeling attribute, or a labeling relationship. _Effort: small._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 362.5 KB of code from outside its repository, most of it from tailwind-variants, tailwind-merge, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button.Root"] --> c["SiteHeader"]
  p1["Github"] --> c
  p2["LightSwitch"] --> c
  p3["Logo"] --> c
  p4["MobileNav"] --> c
  p5["Search"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SiteHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SiteHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    MobileNav: [0.57, 0.41]
    A11yTextLink: [0.55, 0.42]
    NzBreadCrumb: [0.50, 0.81]
    Footer: [0.48, 0.63]
    A11yCard: [0.48, 0.51]
    NzCodeBox: [0.43, 0.53]
    MobileLink: [0.42, 0.67]
    Page: [0.42, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MobileNav](docs-mobilenav.md) | docs | Svelte | 53.5 | Both have a link that can be pressed, show content and go somewhere, and have a heading that can show content. | Only this one has text that can show content, and has a link in a region and a heading in a region. Only MobileNav has a heading, a link and text. Not found in MobileNav: what it is for. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have text in a region. | Only this one has a link that can be pressed, has a heading that can show content, and has a link in a region. Only A11yTextLink has a link in text and text in a link. |
| [NzBreadCrumb](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbreadcrumb.md) | ng-zorro-antd | Angular | 77.7 | Both have a link that can be pressed, show content and go somewhere, and have text that can show content. | Only this one has a heading that can show content, and has a link in a region and a heading in a region. Only NzBreadCrumb has a link in text, room for content in text and text. Not found in NzBreadCrumb: what it is for. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both have a link that can show content and go somewhere, have text that can show content, and have text in a region. | Only this one has a link that can be pressed, has a heading that can show content, and has an icon that can draw a picture. Only Footer can carry a label, and has a link that can open somewhere else. |
| [A11yCard](../rhodist-pilot-spark-web/spark-a11ycard.md) | spark | React | 59.7 | Both are regions. Both have a link that can show content and go somewhere, and have a link in a region and text in a region. | Only this one has a link that can be pressed, has a heading that can show content, and has text that can show content. Only A11yCard has a link in text, a button in a region and text in a link. |
| [NzCodeBox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both are regions. Both can be pressed, have a link that can go somewhere, have text that can show content, and have a link in a region. | Only this one has room for content in a link. Only NzCodeBox can show an image or media, has a link that can open somewhere else, and has text that can be pressed. |
| [MobileLink](docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | This one is a region and MobileLink is a link. Only this one has a heading that can show content, has text that can show content, and has a link in a region. |
| [Page](../rhodist-pilot-headlessui/playground-react-page.md) | playground-react | React | 44.8 | Both have a link that can be pressed, show content and go somewhere, and have a heading that can show content. | This one is a region and Page is text. Only this one has text that can show content, and has a link in a region and a heading in a region. Only Page has a link that can react to hover, and has a heading in a list item and a link in a list item. |
