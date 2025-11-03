# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an educational interactive comic book reader web application focused on medical and scientific topics (CAR-T therapy, neuroscience, leukemia). Built with Vue 3, TypeScript, Vuetify 3, and Vite.

The application displays a bookcase interface where users can select comics to preview, read, and learn about characters. Comics are configured centrally with metadata including cover images, pages, descriptions, and character information.

## Development Commands

```bash
# Install dependencies
npm install

# Start development server (runs on http://localhost:3000)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run tests
npm run test
```

## Architecture

### Entry Point and Setup
- `src/main.ts` - Application bootstrap, registers Vue Router and Vuetify plugin
- `src/router.ts` - Vue Router configuration (single home route with catch-all redirect)
- `src/plugins/` - Plugin registration (Vuetify configuration with theme and icon setup)

### Core Components
- `src/App.vue` - Root component with AppBar and router-view
- `src/views/Home.vue` - Main bookcase view with comic selection grid, animated stars, and theme-aware background
- `src/components/AppBar.vue` - Navigation bar
- `src/components/Preview.vue` - Comic preview dialog with description and action buttons
- `src/components/Reader.vue` - Full-screen comic page reader
- `src/components/MeetCharacters.vue` - Character information display

### Configuration
- `src/config/comics.ts` - Central configuration for all comics (comicsConfig array)
  - Each comic has: id, cover, label, comics (page paths), description, characterFiles, characterDescriptions
  - All asset paths reference `/public` directory (e.g., "/comics-1/pages/Page1.svg")

### Asset Organization
- `public/` - Static assets served directly
  - `comics-{1-6}/` - Comic-specific folders (covers, pages, characters)
  - `animations/` - Star animations and effects
  - `audio/` - Sound effects (button clicks use `/audio/17.m4a`)
- `src/assets/` - Build-time assets (background images imported in components)
- `Image Projects/` - Source design files (PSDs, raw images) not used in runtime

### Styling and Theming
- Vuetify 3 with custom light/dark themes (src/plugins/vuetify.ts)
- Custom colors: stJudeRed variants, custom primary/success/error colors
- Material Design Icons (MDI-SVG) for icons
- Custom SCSS settings at `src/styles/settings.scss`
- Component-scoped styles in Vue SFCs
- Heavy use of CSS animations (star rotations, shooting stars, pulsing effects)

### Path Aliases
- `@/` - Resolves to `src/` directory (configured in vite.config.ts and tsconfig.json)

## Key Patterns

### Comics Configuration
Adding a new comic requires:
1. Place assets in `public/comics-{N}/` directory structure
2. Add entry to comicsConfig array in `src/config/comics.ts`
3. Include: id, cover path, label, comics array (page paths), description, characterFiles, characterDescriptions

### Audio Playback
Audio files play on interactions (e.g., book selection in Home.vue:71-74). Handle playback failures gracefully with try-catch.

### Theme-Aware Assets
Components use `useTheme()` from Vuetify to conditionally load light/dark assets (see Home.vue:78-83 for background image switching).

### Dialog Management
Modal dialogs use v-model:dialog pattern for two-way binding. Parent component controls visibility with boolean refs (previewDialog, readerDialog, charactersDialog in Home.vue).

## TypeScript Configuration
- Strict mode enabled
- No unused locals or parameters allowed
- Path alias `@/*` maps to `src/*`
- Vue TSC used for type checking Vue components

## Build Configuration
- Vite 7 with Vue 3 plugin
- Vuetify plugin with auto-import and custom SCSS
- Dev server on port 3000
- Manual code splitting available via rollupOptions
