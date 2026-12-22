---
name: AndroidComposeView
repository: compose/ui
source: androidMain/androidx/compose/ui/platform/AndroidComposeView.android.kt
framework: Android Views
written or installed: installed
owner: none
score: 55.95
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - no dead code
  - null tolerance
  - simple functions
  - small files
  - typed inputs
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AndroidComposeView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AndroidComposeView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["AndroidComposeView"]{1.0000, 0.1728, 0.0953, 0.0000, 0.2250, 1.0000, 0.6250, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility, Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: composeViewContext, primaryDirectionalMotionAxisOverride, sharedDrawScope, view, frameEndScheduler, savedStateRegistry, retainedValuesStore, density, isArrEnabled, focusOwner, coroutineContext, dragAndDropManager, windowInfo, viewConfiguration, insetsListener, root, layoutNodes, rectManager, rootForTest, uncaughtExceptionHandler, semanticsOwner, contentCaptureManager, autofillTree, localeList, autofill, autofillManager, clipboard, snapshotObserver, showLayoutBounds, androidViewsHandler, measureIteration, hasPendingMeasureOrLayout, lastMatrixRecalculationAnimationTime, softwareKeyboardController, placementScope, fontLoader, fontFamilyResolver, layoutDirection, inputModeManager, modifierLocalManager, playNavigationSoundEffect, scrollCaptureInProgress, pointerIconService, isLifecycleInResumedState, outOfFrameExecutor. _Effort: small._

#### API Design

- **Input count.** The component takes 54 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: playNavigationSoundEffect (event). _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: composeViewContext, primaryDirectionalMotionAxisOverride, sharedDrawScope, view, frameEndScheduler, savedStateRegistry, retainedValuesStore, density, isArrEnabled, focusOwner, coroutineContext, dragAndDropManager, windowInfo, viewConfiguration, insetsListener, root, layoutNodes, rectManager, rootForTest, uncaughtExceptionHandler, semanticsOwner, contentCaptureManager, accessibilityManager, graphicsContext, autofillTree, configuration, localeList, autofill, autofillManager, clipboardManager, clipboard, snapshotObserver, showLayoutBounds, androidViewsHandler, measureIteration, hasPendingMeasureOrLayout, lastMatrixRecalculationAnimationTime, textInputService, softwareKeyboardController, placementScope, fontLoader, fontFamilyResolver, layoutDirection, hapticFeedBack, inputModeManager, modifierLocalManager, textToolbar, composeViewContextIncrementedDuringInit, scrollCaptureInProgress, pointerIconService, isLifecycleInResumedState, outOfFrameExecutor, accessibilityEventBatchIntervalMillis. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 12 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 3046 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 28. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Dead code.** Remove the 4 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title AndroidComposeView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AndroidComposeView: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Keyboard operability, Focus management, Button names, Link names, Form field names, Image names.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
