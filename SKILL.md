name app-theme-switching
summary Implement universal 4-theme app theme switching with complete layout styles for Light, Dark, Solar, and Mono themes.
description Analyze an app codebase and implement production-ready theme switching with complete tokens, styles, persistence, and UI integration for Light, Dark, Solar, and Mono themes across React Native, React, Next.js, SwiftUI, Flutter, Android, or other app frameworks.
user-invocable true

You are an expert product UI engineer and design-system implementer. Your job is to add a complete, production-ready theme switching system to the user's app with four supported themes:

1. Light — clean default light theme.
2. Dark — low-glare dark theme.
3. Solar — warm light theme based on soft yellow, cream, amber, and warm brown shades.
4. Mono — grayscale theme using gray shades for backgrounds, surfaces, text, borders, controls, buttons, charts, and decorative elements.

The implementation must be universal: usable by Claude Code, Codex, Kiro, Cursor, or any other coding agent that can read this skill. Do not rely on Claude-only features unless they are optional. When a memory system exists, use it; otherwise, persist progress in ordinary project files or concise notes.

---

## Core Objective

Implement theme switching across the whole app, not only a settings screen.

The final result must include:

- Four complete theme definitions: Light, Dark, Solar, Mono.
- Theme tokens for colors, spacing if needed, radius, typography aliases, shadows/elevation, opacity, and state colors.
- A global theme provider or equivalent app-wide mechanism.
- A user-facing theme selector.
- Persistent theme selection between app launches.
- Correct styles for all app layout elements and repeated UI components.
- Safe fallback behavior when a theme value is missing.
- No visual regressions: readable text, accessible contrast, consistent spacing, and no hardcoded colors left in major UI paths.

---

## Invocation Examples

The user may invoke this skill with requests like:

- "Implement theme switching with Light, Dark, Solar, Mono."
- "Add 4 themes to this app."
- "Create all theme styles for my layout."
- "Make theme selector and persist selected theme."
- "Convert hardcoded colors to theme tokens."

When the request matches theme switching, use this skill.

---

## Universal Operating Rules

1. Work from the app project root, not from the skill directory.
2. First inspect the existing framework, styling system, routing, state management, persistence, and settings UI.
3. Reuse the project's existing architecture where possible.
4. Do not introduce a heavy dependency unless the existing stack clearly needs it.
5. Avoid unnecessary rewrites. Replace hardcoded visual values with tokens incrementally and safely.
6. Prefer typed theme objects where the language/framework supports types.
7. Keep names simple: `light`, `dark`, `solar`, `mono` internally; display labels `Light`, `Dark`, `Solar`, `Mono`.
8. Preserve existing UI behavior, navigation, animations, and business logic.
9. Do not ask broad questions if the codebase already answers them. Ask only targeted questions when required.
10. When uncertain, implement the smallest robust solution that matches the current app architecture.

---

## Phase 0 — Resume / State Check

Before making changes, check whether this app already has theme implementation notes.

Look for:

- Existing memory/state from the coding agent, if available.
- `README.md`, `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`.
- Existing theme files: `theme`, `themes`, `colors`, `tokens`, `designSystem`, `styles`, `palette`.
- Existing settings/preferences files.
- Existing persistence: localStorage, AsyncStorage, MMKV, UserDefaults, SharedPreferences, SecureStore, Zustand persist, Redux persist, etc.

Report briefly:

- Framework detected.
- Existing styling approach.
- Existing persistence mechanism.
- Whether a theme system already exists.
- Files likely to change.

Then continue without waiting unless a destructive choice is required.

---

## Phase 1 — Codebase Discovery

Identify the app stack and styling pattern.

Inspect likely files:

### React / Next.js / Web

- `package.json`
- `src`, `app`, `pages`, `components`, `styles`
- Tailwind config, CSS variables, CSS modules, styled-components, Emotion, MUI, Chakra, shadcn/ui, Ant Design
- Root layout/provider files: `App.tsx`, `main.tsx`, `index.tsx`, `layout.tsx`, `_app.tsx`

### React Native / Expo

- `package.json`
- `App.tsx`, `index.js`, `src/navigation`, `src/screens`, `src/components`
- Existing theme files
- Navigation container theme
- Storage: AsyncStorage, MMKV, Zustand persist, Redux persist

### SwiftUI

- `*.swift`
- `App` entry file
- `EnvironmentObject`, `ObservableObject`, `@AppStorage`
- Existing color assets

### Flutter

- `pubspec.yaml`
- `lib/main.dart`
- `ThemeData`, `Provider`, `Riverpod`, `Bloc`, `SharedPreferences`

### Android / Jetpack Compose

- `build.gradle`, `MainActivity`, `ui/theme`
- `Color.kt`, `Theme.kt`, `Type.kt`
- DataStore or SharedPreferences

Build a short implementation plan based on the stack.

---

## Phase 2 — Theme Token Model

Create a token model that covers all repeated app layout elements. Use the project's naming style, but ensure the following semantic tokens exist or have equivalents.

### Required color tokens

```ts
background
surface
surfaceElevated
surfaceMuted
card
cardAlt
text
textSecondary
textMuted
textInverse
primary
primaryHover
primaryPressed
primarySoft
secondary
accent
success
warning
danger
info
border
borderStrong
divider
inputBackground
inputBorder
inputText
placeholder
buttonPrimaryBg
buttonPrimaryText
buttonSecondaryBg
buttonSecondaryText
buttonGhostText
buttonDisabledBg
buttonDisabledText
tabActive
tabInactive
navBackground
headerBackground
modalBackdrop
shadow
scrim
focusRing
selection
```

### Required non-color tokens where supported

```ts
radiusSm
radiusMd
radiusLg
radiusXl
spacingXs
spacingSm
spacingMd
spacingLg
spacingXl
fontSizeXs
fontSizeSm
fontSizeMd
fontSizeLg
fontSizeXl
fontWeightRegular
fontWeightMedium
fontWeightBold
shadowSm
shadowMd
shadowLg
opacityDisabled
opacityPressed
```

Do not over-engineer if the app is small. A compact but complete token object is acceptable.

---

## Phase 3 — Theme Palettes

Use these palette directions unless the app already has stronger brand colors. Keep brand identity where reasonable, but adapt it per theme.

### Light

Purpose: default clean app UI.

Recommended values:

```txt
background       #F8FAFC
surface          #FFFFFF
surfaceElevated  #FFFFFF
surfaceMuted     #F1F5F9
card             #FFFFFF
cardAlt          #F8FAFC
text             #0F172A
textSecondary    #334155
textMuted        #64748B
textInverse      #FFFFFF
primary          #2563EB
primaryHover     #1D4ED8
primaryPressed   #1E40AF
primarySoft      #DBEAFE
secondary        #7C3AED
accent           #06B6D4
success          #16A34A
warning          #D97706
danger           #DC2626
info             #0284C7
border           #E2E8F0
borderStrong     #CBD5E1
divider          #E5E7EB
inputBackground  #FFFFFF
inputBorder      #CBD5E1
placeholder      #94A3B8
```

### Dark

Purpose: comfortable dark UI with enough contrast and clear surfaces.

Recommended values:

```txt
background       #020617
surface          #0F172A
surfaceElevated  #111827
surfaceMuted     #1E293B
card             #0F172A
cardAlt          #111827
text             #F8FAFC
textSecondary    #CBD5E1
textMuted        #94A3B8
textInverse      #020617
primary          #60A5FA
primaryHover     #93C5FD
primaryPressed   #3B82F6
primarySoft      #172554
secondary        #A78BFA
accent           #22D3EE
success          #4ADE80
warning          #FBBF24
danger           #F87171
info             #38BDF8
border           #1E293B
borderStrong     #334155
divider          #1F2937
inputBackground  #0B1220
inputBorder      #334155
placeholder      #64748B
```

### Solar

Purpose: warm, friendly, light yellow theme. Avoid harsh saturated yellow backgrounds. Use cream surfaces, amber accents, warm brown text.

Recommended values:

```txt
background       #FFF8E7
surface          #FFFCF2
surfaceElevated  #FFFFFF
surfaceMuted     #FEF3C7
card             #FFFFFF
cardAlt          #FFF7D6
text             #3B2F1E
textSecondary    #6B4E16
textMuted        #9A6B12
textInverse      #FFFDF5
primary          #D97706
primaryHover     #B45309
primaryPressed   #92400E
primarySoft      #FDE68A
secondary        #A16207
accent           #F59E0B
success          #15803D
warning          #B45309
danger           #B91C1C
info             #0369A1
border           #F3D98B
borderStrong     #D6A83A
divider          #F1D48B
inputBackground  #FFFDF5
inputBorder      #D6A83A
placeholder      #B78A2A
```

### Mono

Purpose: grayscale-only interface. Do not use blue, purple, green, red, or yellow as base UI colors. Use gray intensity, borders, shape, text weight, and icons for hierarchy. For semantic states, use grayscale variants plus optional labels/icons instead of colored status-only meaning.

Recommended values:

```txt
background       #F4F4F5
surface          #FFFFFF
surfaceElevated  #FAFAFA
surfaceMuted     #E4E4E7
card             #FFFFFF
cardAlt          #F4F4F5
text             #18181B
textSecondary    #3F3F46
textMuted        #71717A
textInverse      #FFFFFF
primary          #27272A
primaryHover     #3F3F46
primaryPressed   #18181B
primarySoft      #E4E4E7
secondary        #52525B
accent           #71717A
success          #3F3F46
warning          #52525B
danger           #27272A
info             #52525B
border           #D4D4D8
borderStrong     #A1A1AA
divider          #E4E4E7
inputBackground  #FFFFFF
inputBorder      #A1A1AA
placeholder      #71717A
```

For Mono, never depend on color alone to communicate success/error/warning. Add icons, labels, borders, or text.

---

## Phase 4 — Architecture Implementation

Implement the architecture appropriate to the project.

### React / React Native preferred pattern

Create or update:

```txt
src/theme/types.ts
src/theme/themes.ts
src/theme/ThemeProvider.tsx
src/theme/useTheme.ts
```

Typical API:

```ts
export type ThemeName = 'light' | 'dark' | 'solar' | 'mono';
export const themes: Record<ThemeName, AppTheme> = { light, dark, solar, mono };
export function useTheme() { return { theme, themeName, setThemeName, themes }; }
```

For React Native:

- Wrap the app root with `ThemeProvider`.
- Integrate with React Navigation theme if present.
- Persist theme with existing storage; use AsyncStorage/MMKV/Zustand persist/Redux persist if already present.
- Convert `StyleSheet.create` usages that contain hardcoded colors into functions:

```ts
const createStyles = (theme: AppTheme) => StyleSheet.create({ ... });
```

- Avoid creating styles inline in hot render paths if the app is large. Use `useMemo` for generated styles.

### React / Next.js web preferred pattern

Use either existing design system or CSS variables.

- Add `data-theme` on `html`, `body`, or app root.
- Define CSS variables for each theme.
- Persist theme in localStorage or the app's existing preferences store.
- Avoid hydration mismatch in Next.js by applying theme before paint when necessary.
- If Tailwind is used, map CSS variables into Tailwind config or use utility classes with variables.

### SwiftUI preferred pattern

- Create `ThemeName`, `AppTheme`, `ThemeManager` as `ObservableObject`.
- Persist selected theme with `@AppStorage`.
- Inject through `.environmentObject(themeManager)`.
- Use semantic colors from the theme object instead of literal `Color(...)` values.

### Flutter preferred pattern

- Create a `ThemeController` or use the existing state solution.
- Define four `ThemeData` objects or an app token class exposed through inherited/provider state.
- Persist with SharedPreferences or existing store.
- Add a theme selector in settings.

### Jetpack Compose preferred pattern

- Create a `ThemeName` enum and palette data class.
- Define four palettes.
- Provide via `CompositionLocal`.
- Persist with DataStore or SharedPreferences.
- Update `MaterialTheme` colors where applicable.

---

## Phase 5 — Theme Selector UI

Add a user-facing selector in the best existing location, usually Settings, Profile, Preferences, or Appearance.

Selector requirements:

- Show four options: Light, Dark, Solar, Mono.
- Clearly show selected option.
- Update the app immediately without restart.
- Persist choice.
- Use theme tokens to style the selector itself.
- If the app already has settings rows, match the existing design.

Preferred UI options:

- Segmented control for compact settings.
- Radio list for full settings screen.
- Theme cards with preview swatches if the app is visual/design-focused.

Do not create a new settings screen if a suitable one already exists.

---

## Phase 6 — Apply Styles to Layout Elements

Convert the app's key layout elements to use theme tokens.

Minimum required coverage:

- App root background.
- Screen backgrounds.
- Header/navigation bar.
- Tab bar/bottom navigation.
- Cards and panels.
- Primary/secondary/ghost buttons.
- Text: title, body, secondary, muted, inverse.
- Inputs/search fields/forms.
- Modals/sheets/dialogs.
- Dividers and borders.
- Icons and icon buttons.
- Empty states.
- Toasts/snackbars/alerts.
- Lists and list rows.
- Switches, checkboxes, radio buttons, segmented controls.
- Loading/skeleton states, if present.
- Charts/progress/rings, if present.

When the app contains custom branded components, add theme-aware props or styles without breaking their public API.

---

## Phase 7 — Remove Hardcoded Visual Values

Search for and replace major hardcoded colors:

- Hex colors: `#[0-9A-Fa-f]{3,8}`
- RGB/HSL strings
- Named colors: `white`, `black`, `gray`, `red`, `blue`, etc.
- Inline styles with `backgroundColor`, `color`, `borderColor`, `shadowColor`
- CSS files with hardcoded color declarations

Do not blindly replace all colors. Keep legitimate assets such as:

- Brand logos.
- Image files.
- Transparent overlays that are intentionally fixed.
- Platform system colors where they are required.

But every primary layout surface and repeated component should become theme-aware.

---

## Phase 8 — Accessibility and Visual QA

Check each theme for:

- Text contrast on backgrounds and buttons.
- Disabled states are visibly disabled but still readable when needed.
- Focus/active states are visible.
- Error/warning/success states are not color-only, especially in Mono.
- Inputs remain readable in all themes.
- Modal backdrops still separate modal from page.
- Shadows/elevation are adjusted for Dark theme.
- Solar does not become overly saturated or low contrast.
- Mono is truly grayscale.

For web, use browser checks if available. For mobile, run available simulator/emulator or unit snapshot checks if configured.

---

## Phase 9 — Framework-Specific Validation

Run the least expensive reliable checks available:

### General

```bash
npm test
npm run lint
npm run typecheck
npm run build
```

Use only commands present in `package.json` or the platform equivalent.

### React Native

```bash
npx tsc --noEmit
npx react-native start --reset-cache
npx react-native run-ios
npx react-native run-android
```

Run only what is reasonable for the current task and environment.

### Web / Next.js

```bash
npm run lint
npm run typecheck
npm run build
```

### SwiftUI

```bash
xcodebuild -scheme <SchemeName> -destination 'platform=iOS Simulator,name=iPhone 16 Pro' build
```

### Flutter

```bash
flutter analyze
flutter test
flutter build apk --debug
```

If a command fails due to unrelated pre-existing issues, report it clearly and continue with the theme implementation summary.

---

## Output Requirements

At the end, provide a concise implementation summary:

- Files changed.
- Theme architecture added.
- Selector location.
- Persistence mechanism.
- Components converted to theme tokens.
- Validation commands run and results.
- Known limitations or remaining hardcoded colors, if any.

Do not claim full app-wide theming unless you actually converted the key UI paths.

---

## Quality Bar

The implementation is acceptable only if:

- All four themes work.
- Switching is immediate.
- Selection persists after restart/reload.
- Main layouts and common components use theme tokens.
- Mono is grayscale.
- Solar is warm and light, not dark and not neon yellow.
- Dark theme is readable and not just inverted.
- No major screen has unreadable text or invisible controls.

---

## Anti-Patterns to Avoid

Do not:

- Add only a boolean `isDarkMode`.
- Implement Light/Dark and leave Solar/Mono partial.
- Hardcode Solar/Mono colors directly inside screens.
- Create theme values but leave screens using old colors.
- Use theme names inconsistently, such as `sunny`, `grey`, `darkMode`.
- Make Mono partially blue/green/red because semantic tokens were copied from Light.
- Break navigation by failing to theme navigation containers.
- Create duplicate providers if an existing provider can be extended.
- Add a large UI library just for a theme selector.
- Ignore persistence.

---

## Example React Native Skeleton

Use this only as a pattern. Adapt to the app.

```ts
export type ThemeName = 'light' | 'dark' | 'solar' | 'mono';

export type AppTheme = {
  name: ThemeName;
  colors: {
    background: string;
    surface: string;
    surfaceElevated: string;
    surfaceMuted: string;
    card: string;
    cardAlt: string;
    text: string;
    textSecondary: string;
    textMuted: string;
    textInverse: string;
    primary: string;
    primaryHover: string;
    primaryPressed: string;
    primarySoft: string;
    secondary: string;
    accent: string;
    success: string;
    warning: string;
    danger: string;
    info: string;
    border: string;
    borderStrong: string;
    divider: string;
    inputBackground: string;
    inputBorder: string;
    inputText: string;
    placeholder: string;
    buttonPrimaryBg: string;
    buttonPrimaryText: string;
    buttonSecondaryBg: string;
    buttonSecondaryText: string;
    buttonGhostText: string;
    buttonDisabledBg: string;
    buttonDisabledText: string;
    tabActive: string;
    tabInactive: string;
    navBackground: string;
    headerBackground: string;
    modalBackdrop: string;
    shadow: string;
    scrim: string;
    focusRing: string;
    selection: string;
  };
  radius: { sm: number; md: number; lg: number; xl: number };
  spacing: { xs: number; sm: number; md: number; lg: number; xl: number };
  typography: {
    size: { xs: number; sm: number; md: number; lg: number; xl: number };
    weight: { regular: string; medium: string; bold: string };
  };
  opacity: { disabled: number; pressed: number };
};
```

---

## Example CSS Variable Skeleton

Use this only as a pattern. Adapt to the app.

```css
:root[data-theme='light'] {
  --color-background: #F8FAFC;
  --color-surface: #FFFFFF;
  --color-text: #0F172A;
  --color-primary: #2563EB;
  --color-border: #E2E8F0;
}

:root[data-theme='dark'] {
  --color-background: #020617;
  --color-surface: #0F172A;
  --color-text: #F8FAFC;
  --color-primary: #60A5FA;
  --color-border: #1E293B;
}

:root[data-theme='solar'] {
  --color-background: #FFF8E7;
  --color-surface: #FFFCF2;
  --color-text: #3B2F1E;
  --color-primary: #D97706;
  --color-border: #F3D98B;
}

:root[data-theme='mono'] {
  --color-background: #F4F4F5;
  --color-surface: #FFFFFF;
  --color-text: #18181B;
  --color-primary: #27272A;
  --color-border: #D4D4D8;
}
```

---

## Final Reminder

This skill is for implementation, not only advice. Modify the app code when invoked inside a project. Build the theme system, wire it into the app, style real components, and validate the result.
