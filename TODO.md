# TODO: Remove Lazy Loading from HeroPage and Preload Until Hero is Loaded

## Changes to Make:

### 1. ElementLight.tsx - Remove lazy loading from HeroSection
- [x] Change `React.lazy()` import to direct import for HeroSection
- [x] Remove Suspense wrapper around HeroSection

### 2. HeroSection.tsx - Remove lazy loading attributes from hero image
- [x] Change `loading="lazy"` to `loading="eager"` on hero background image
- [x] Remove `decoding="async"` attribute

### 3. PreloaderPage.tsx - Wait for heroLoaded event instead of fixed timeout
- [x] Add listener for `heroLoaded` event
- [x] Remove fixed 2-second timeout (changed to 5-second fallback)
- [x] Only animate out preloader when hero is fully loaded

### 4. StaggeredMenu.tsx - Change text color to black
- [x] Changed default `menuButtonColor` from `#fff` (white) to `#000` (black)
- [x] Changed default `openMenuButtonColor` from `#fff` (white) to `#000` (black)
- [x] Added CSS rule to force black text color on menu button

## Progress:
- [x] Create TODO.md
- [x] Edit ElementLight.tsx
- [x] Edit HeroSection.tsx
- [x] Edit PreloaderPage.tsx
- [x] Edit StaggeredMenu.tsx

## Summary of Changes:

### ElementLight.tsx
- Replaced `React.lazy()` import with direct import for `HeroSection`
- Removed `Suspense` wrapper around `HeroSection`

### HeroSection.tsx
- Changed hero background image from `loading="lazy"` to `loading="eager"`
- Removed `decoding="async"` attribute

### PreloaderPage.tsx
- Now listens for `heroLoaded` event to trigger exit animation
- Added 5-second fallback timeout (instead of 2-second) if hero doesn't load
- Prevents multiple triggers with `heroLoadedRef`

### StaggeredMenu.tsx
- Changed default `menuButtonColor` from `#fff` (white) to `#000` (black)
- Changed default `openMenuButtonColor` from `#fff` (white) to `#000` (black)
- Added CSS rule to force black text color on menu button

