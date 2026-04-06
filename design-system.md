# Selar Path — 2026 Liquid Glass Design System

> Version 1.0 | April 2026
> Applies to: Flutter mobile app + Laravel admin panel

---

## Design Philosophy

The Selar Path design language is built around **Liquid Glass** — a 2026 aesthetic that places
digital interfaces inside translucent, material surfaces inspired by frosted cathedral glass,
morning light through water, and the quiet depth of sacred spaces.

**Five pillars:**
1. **Spatial depth** — every element exists in a layered Z-space, never flat
2. **Translucency as structure** — glass panels reveal depth while maintaining form
3. **Light as gesture** — specular highlights, aurora glows, and shimmer reinforce interaction
4. **Motion has mass** — spring physics, not linear tweens; everything feels weighted and alive
5. **Restraint is reverence** — minimal color, maximum clarity; gold is used sparingly and intentionally

---

## Colour System

### Semantic Tokens

```
Background Hierarchy
─────────────────────────────────────────────────
kColorBackground   #0A0714   Deep space (app root)
kColorSurface      #120E24   Elevated layer 1
kColorSurfaceHigh  #1C1638   Cards, modals, elevated cards

Brand
─────────────────────────────────────────────────
kColorPrimary      #7C5CFC   Electric indigo (primary actions)
kColorPrimaryLight #AA8FFF   Soft lavender (hover, light variant)
kColorAccent       #F5A623   Sacred gold (scripture, CTAs, answered prayer)
kColorAccentSoft   #FFC85A   Warm honey (secondary gold)

Glass Materials
─────────────────────────────────────────────────
kColorGlassFill    rgba(255,255,255, 0.07)   Panel fill
kColorGlassBorder  rgba(255,255,255, 0.16)   Visible edges
kColorGlassShimmer rgba(255,255,255, 0.10)   Specular top highlight
kColorGlassDeep    rgba(0,0,0, 0.25)         Inner shadow (bottom edge)

Text
─────────────────────────────────────────────────
kColorTextPrimary  #F2EFFF                   Headings and primary body
kColorTextSecond   rgba(242,239,255, 0.60)   Labels, secondary info
kColorTextTertiary rgba(242,239,255, 0.30)   Placeholder, very muted
kColorTextAccent   #F5A623                   Scripture references, gold labels

Semantic Status
─────────────────────────────────────────────────
kColorSuccess      #4ADE80   Answered prayers, completion
kColorWarning      #FBBF24   Moderate urgency states
kColorError        #F87171   Error states, destructive actions
kColorInfo         #60A5FA   Informational states
```

---

## Typography

### Font Loading (Flutter)

```yaml
# pubspec.yaml
fonts:
  - family: Satoshi
    fonts:
      - asset: assets/fonts/Satoshi-Variable.ttf
        style: normal
      - asset: assets/fonts/Satoshi-VariableItalic.ttf
        style: italic
  - family: Inter
    fonts:
      - asset: assets/fonts/Inter-Variable.ttf
  - family: EBGaramond
    fonts:
      - asset: assets/fonts/EBGaramond-Regular.ttf
      - asset: assets/fonts/EBGaramond-Italic.ttf
        style: italic
```

### Text Styles (Flutter ThemeData)

```dart
// lib/core/constants/typography.dart

const kTextDisplayLarge = TextStyle(
  fontFamily: 'Satoshi',
  fontSize: 40, fontWeight: FontWeight.w700,
  height: 1.1, letterSpacing: -1.0,
  color: kColorTextPrimary,
);

const kTextDisplayMedium = TextStyle(
  fontFamily: 'Satoshi',
  fontSize: 32, fontWeight: FontWeight.w700,
  height: 1.15, letterSpacing: -0.5,
  color: kColorTextPrimary,
);

const kTextDisplaySmall = TextStyle(
  fontFamily: 'Satoshi',
  fontSize: 26, fontWeight: FontWeight.w600,
  height: 1.2, letterSpacing: -0.3,
  color: kColorTextPrimary,
);

const kTextHeadlineLarge = TextStyle(
  fontFamily: 'Satoshi',
  fontSize: 22, fontWeight: FontWeight.w600,
  height: 1.25, color: kColorTextPrimary,
);

const kTextHeadlineMedium = TextStyle(
  fontFamily: 'Satoshi',
  fontSize: 18, fontWeight: FontWeight.w600,
  height: 1.3, color: kColorTextPrimary,
);

const kTextBodyLarge = TextStyle(
  fontFamily: 'Inter',
  fontSize: 15, fontWeight: FontWeight.w400,
  height: 1.6, color: kColorTextPrimary,
);

const kTextBodyMedium = TextStyle(
  fontFamily: 'Inter',
  fontSize: 14, fontWeight: FontWeight.w400,
  height: 1.6, color: kColorTextPrimary,
);

const kTextScripture = TextStyle(
  fontFamily: 'EBGaramond',
  fontSize: 17, fontWeight: FontWeight.w400,
  height: 1.75, fontStyle: FontStyle.italic,
  color: kColorTextPrimary, letterSpacing: 0.1,
);
```

---

## Spacing

Based on an 8pt grid. All spacing is a multiple of 4.

```dart
// lib/core/constants/spacing.dart
const kSpaceXxs = 4.0;
const kSpaceXs  = 8.0;
const kSpaceSm  = 12.0;
const kSpaceMd  = 16.0;
const kSpaceLg  = 24.0;
const kSpaceXl  = 32.0;
const kSpaceXxl = 48.0;
const kSpace3xl = 64.0;

// Border radius
const kRadiusXs   = 8.0;
const kRadiusSm   = 12.0;
const kRadiusMd   = 16.0;
const kRadiusLg   = 24.0;
const kRadiusXl   = 32.0;
const kRadiusFull = 999.0;
```

---

## Glass Component Library

### 1. `GlassCard` — Standard content container

```
╔════════════════════════════════╗  ← specular top edge (16% white)
║   BackdropFilter blur: 24      ║
║   Fill: 7% white               ║
║   Border: 16% white            ║
║   Shadow: 30% black, 24dp blur ║
╚════════════════════════════════╝  ← deep shadow bottom
```

Variants:
- **Standard** — default fill + border
- **Gold** — gold-tinted border (`kColorAccent` 40% opacity), gold gradient
- **Indigo** — solid gradient (`#7C5CFC` → `#5B3DE8`), used for primary CTAs
- **Danger** — red border tint, used for destructive confirmation dialogs

### 2. `GlassBottomSheet` — Draggable action sheet

```dart
showModalBottomSheet(
  context: context,
  backgroundColor: Colors.transparent,
  isScrollControlled: true,
  builder: (_) => DraggableScrollableSheet(
    initialChildSize: 0.5,
    maxChildSize: 0.92,
    builder: (_, controller) => GlassCard(
      radius: 32,
      child: ...,
    ),
  ),
);
```

### 3. `GlassAppBar` — Transparent blur navigation bar

```dart
SliverAppBar(
  backgroundColor: Colors.transparent,
  flexibleSpace: ClipRect(
    child: BackdropFilter(
      filter: ImageFilter.blur(sigmaX: 20, sigmaY: 20),
      child: Container(
        color: kColorBackground.withOpacity(0.6),
        child: ...,
      ),
    ),
  ),
)
```

### 4. `GlassFAB` — Floating action button

```dart
FloatingActionButton(
  backgroundColor: kColorPrimary,
  child: const Icon(PhosphorIcons.plus_bold),
  onPressed: ...,
)
// Wrapped with glow shadow: kColorPrimary 40% opacity, 24dp blur
```

---

## Aurora Background System

### Animated Mesh Aurora (Flutter)

Three overlapping radial gradients animated with `AnimationController`.

```
Layer 1: Indigo aurora — top-left, moves right and down
Layer 2: Gold accent — bottom-right, very subtle (10% opacity)
Layer 3: Dark base — center fill, static
```

Animation: `12s` cycle, `reverse: true`. Uses `Tween<double>` on gradient center positions.

### Static Aurora (CSS / Admin)

```css
body {
  background-color: #0A0714;
  background-image:
    radial-gradient(ellipse 80% 55% at 5%  5%,  rgba(124, 92, 252, 0.22) 0%, transparent 55%),
    radial-gradient(ellipse 50% 60% at 95% 90%, rgba(245, 166, 35,  0.08) 0%, transparent 55%),
    radial-gradient(ellipse 70% 70% at 45% 90%, rgba(28,  22,  56,  0.70) 0%, transparent 70%);
}
```

---

## Animation System

### Curve Reference

| Name | `Curves.*` | Use |
|------|-----------|-----|
| Enter | `easeOutBack` | Elements arriving on screen |
| Exit | `easeInCubic` | Elements leaving |
| Spring | `elasticOut` | Bounce-back effects |
| Smooth | `easeInOutCubic` | Value changes (progress, counters) |
| Fade | `easeInOut` | Pure opacity transitions |

### Duration Reference

| Name | Duration | Use |
|------|----------|-----|
| Fast | 150ms | Micro: button press, icon swap |
| Normal | 320ms | Most UI transitions |
| Deliberate | 480ms | Screen-level navigation |
| Slow | 600ms | Hero transitions, celebratory moments |

### Haptics

```dart
// On significant UI events
HapticFeedback.lightImpact();    // Button taps
HapticFeedback.mediumImpact();   // Card dismissal, step completion
HapticFeedback.heavyImpact();    // Session complete, prayer answered
HapticFeedback.selectionClick(); // Toggle/option selection
```

---

## Icon System

Primary icon library: `phosphor_flutter`

| Context | Weight | Size |
|---------|--------|------|
| Navigation tab | `regular` | 24dp |
| Active navigation | `fill` | 24dp |
| Action buttons | `bold` | 20dp |
| Feature icons | `regular` | 32dp |
| Decorative / hero | `thin` | 48–64dp |
| Inline body icons | `regular` | 16dp |

Icon colour rules:
- Default: `kColorTextSecond` (60% white)
- Active/selected: `kColorPrimary`
- Spiritual/scripture: `kColorAccent` (gold)
- Destructive: `kColorError`

---

## Layout Patterns

### Mobile

- **Single-column scroll** with `CustomScrollView` + Slivers
- **Bottom navigation** with glass blur bar (4 tabs: Home, Prayer, Journal, Settings)
- **Bento cards** on dashboard: asymmetric grid using `Column` + `Row`+ `Expanded`
- **Safe area** always respected; use `SafeArea` or `MediaQuery.padding`

### Web Admin

- **Sidebar layout** — glass panel left nav, content right
- **Bento grid** dashboard with `grid-cols-12` responsive layout
- **Sticky topbar** with blur + search + user menu
- **Responsive breakpoints**: mobile 375px, tablet 768px, desktop 1280px

---

## Accessibility Requirements

- All text: contrast ratio ≥ 4.5:1 against direct background
- Touch targets: ≥ 48×48dp (mobile), ≥ 44×44px (web)
- All interactive widgets: `Semantics` widget or `semanticLabel`
- Animations: check `MediaQuery.of(context).accessibilityFeatures.reduceMotion`
  - When true: skip Aurora animation, reduce transition to simple fade

```dart
final reduceMotion = MediaQuery.of(context).accessibilityFeatures.reduceMotion;
final curve = reduceMotion ? Curves.linear : kCurveEnter;
final duration = reduceMotion ? Duration.zero : kDurationNormal;
```
