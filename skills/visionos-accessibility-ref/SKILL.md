---
name: visionos-accessibility-ref
description: >
  Comprehensive reference for visionOS accessibility. Covers VoiceOver in spatial contexts,
  RealityKit AccessibilityComponent (full API), all AccessibilityEvents, SwiftUI accessibility
  modifiers (30+ modifiers), input accessibility (Pointer Control, Dwell Control, Switch Control,
  Voice Control), visual accessibility (Reduce Motion, Dynamic Type, contrast), motion comfort,
  hearing accessibility, cognitive accessibility, ergonomics guidelines, and XCTest accessibility
  audits. Activate when working with accessibility, VoiceOver, assistive technologies, or
  inclusive design on visionOS / Apple Vision Pro.
user-invocable: true
---

# visionOS Accessibility -- API Reference

Platform: visionOS 1.0+

WWDC Sessions: 23-10034 "Create accessible spatial experiences", 24-10073 "Catch up on accessibility in SwiftUI", 23-10036 "Accessibility in SwiftUI", 23-10073 "Design for spatial input", 23-10078 "Design considerations for vision and motion", 23-10076 "Design for spatial user interfaces", 23-10035 "Perform accessibility audits for your app"

---

## 1. VoiceOver in visionOS

VoiceOver renders speech from the **3D world position** of the focused element. Users orient toward the sound source to locate UI in space. Place entities correctly and set `isAccessibilityElement = true` -- the system handles spatial audio automatically.

**Key concepts:**
- **Direct Gesture Mode** (left index triple-pinch and hold): passes gestures through to the app when VoiceOver is active. Essential for immersive games and custom gesture-heavy experiences.
- **Announcements**: use `AccessibilityNotification.Announcement(_).post()` for spatial context ("8 clouds in front of you"), room transitions, and state changes.
- **Announcement Priority**: `.high` (uninterruptible), `.default` (interruptible), `.low` (queued).

See [api-reference.md](api-reference.md) sections 4-5 for full gesture table and announcement API.

---

## 5. Input Accessibility

**Every visionOS app must support ALL of these:** Hands (eye + pinch), Bluetooth accessories, Tap-and-drag, Dwell Control, Switch Control, Voice Control.

- **Eye tracking**: primary targeting; apps never receive raw eye data; minimum **60pt** interactive target
- **Pointer Control**: alternative focus sources (head, wrist, index finger). Use world anchors, not camera-anchored content. `HoverEffectComponent` works with all modes.
- **Dwell Control**: eyes-only interaction; supports tap, scroll, long press, drag. Apps MUST work with just these four gestures.
- **Switch Control**: fully supported; camera position modifiers for spatial movement via keyboard. Works with adaptive switches, game controllers, sounds.
- **Voice Control**: labels must be concise and unique. Use `accessibilityInputLabels` for alternative phrasings.

See [api-reference.md](api-reference.md) section 7 for Pointer Control mode table.

---

## 6. Visual Accessibility

### 6.1 Reduce Motion

Respect `@Environment(\.accessibilityReduceMotion)`. Use crossfade/opacity instead of movement animations.

**Motion types to avoid:** rapid movement, bouncing/wave-like, zooming, multi-axis, spinning/rotating, oscillations near 0.2 Hz, head-locked moving content.

### 6.2 Head-Anchored Content

Check `@Environment(\.accessibilityPrefersHeadAnchorAlternative)`. When enabled, use world-anchored alternatives. When disabled, prefer lazy-follow over rigid head-lock.

### 6.3 Dynamic Type

- visionOS uses **Medium** for body (not Regular), **Bold** for titles (not Semibold)
- Increased letter tracking for distance readability
- Must support all sizes including largest accessibility sizes. Use `ViewThatFits` and `@ScaledMetric`.

### 6.4 Contrast & Depth

- Minimum **4:1** contrast ratio. White text on glass by default.
- All visual depth cues must agree -- conflicting cues cause severe discomfort.
- Slow brightness transitions from dark to bright scenes.

### 6.5 Hearing Accessibility

- **Pop-on captions only** (NOT roll-up -- causes reading fatigue/nausea)
- Represent ALL audio: speech, music, sound effects
- Indicate audio source directionality

See [api-reference.md](api-reference.md) section 6 for all environment values and section 9 for hearing APIs.

---

## 7. Cognitive Accessibility

**Guided Access on visionOS:**
- Restricts system to single app, backgrounds other apps
- Removes ornamental UI, suppresses hardware button events

**Best practices:**
- Use standard Apple UI frameworks for familiar interactions
- Avoid complex hand gestures
- Allow people to take their time -- no artificial time pressure
- Immersive content can promote focus (benefit for cognitive accessibility)

---

## 8. Ergonomics Guidelines (HIG)

| Guideline | Value |
|-----------|-------|
| Minimum tap target | **60pt** (size + spacing combined) |
| Content placement | Center, slightly below line of sight |
| Aspect ratio | Wider ratios preferred |
| Interactive depth | Keep interactive content at **same depth** |
| Shape preference | Round shapes for eye targeting |
| Hover effects | **Required** for all interactive elements |
| Dynamic scaling | Recommended: `.defaultWorldScalingBehavior(.dynamic)` |
| RealityKit hover | Add `HoverEffectComponent` to interactive entities |

**Eye effort zones:**

| Position | Comfort |
|----------|---------|
| Center, slightly below | Most comfortable (optimal for extended reading) |
| Downward / left / right | Comfortable |
| Upward | Fatiguing |
| Diagonal | Most fatiguing |

---

## 9. Testing

Use `performAccessibilityAudit()` (Xcode 15+) on every screen. Use `automationElements` for UI tests vs `accessibilityElements` for VoiceOver.

**Testing Checklist:**
1. Audit every screen with `performAccessibilityAudit()`
2. Test with VoiceOver end-to-end (standard + Direct Gesture Mode)
3. Test at largest Dynamic Type size
4. Test with Reduce Motion and Increase Contrast enabled
5. Test with Pointer Control (head/wrist modes) and Dwell Control
6. Verify all interactive elements have hover effects
7. Verify all 3D entities have AccessibilityComponent when interactive
8. Verify minimum 60pt tap targets

See [api-reference.md](api-reference.md) section 8 for XCTest audit API and audit types.

---

## 10. Critical Rules

1. **Every interactive element needs a hover effect** -- system enforces for standard controls; add manually for custom views and RealityKit entities
2. **60pt minimum tap target** -- non-negotiable on visionOS
3. **Never rely solely on eye tracking** -- always support alternative input methods
4. **AccessibilityComponent is required** for interactive RealityKit entities -- use modern API, not deprecated Entity properties
5. **Reduce Motion must be respected** -- oscillations near 0.2 Hz cause vestibular discomfort
6. **Apps never get raw eye data** -- use hover effects, not gaze tracking
7. **Spatial audio cues help VoiceOver users** -- 3D position of elements matters
8. **Dynamic Type must work at all sizes** -- use `ViewThatFits` and `@ScaledMetric`
9. **White on glass** is the default readable combination -- test contrast on all backgrounds
10. **Direct Gesture mode** (triple-pinch) enables VoiceOver users to use custom gestures
11. **Support increment/decrement** for slider-like 3D controls via AccessibilityComponent.SupportedActions
12. **Pop-on captions only** -- roll-up captions cause reading fatigue in spatial computing


---

## Supporting Reference Files

- See [api-reference.md](api-reference.md) for full API signatures, modifier tables, event types, environment values, and availability summary
- See [examples.md](examples.md) for complete code examples and patterns
