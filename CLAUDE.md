# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Setup
```bash
yarn                           # Install all dependencies (yarn workspaces required)
```

### Building the Editor
```bash
yarn editor:build              # Build the web editor HTML (required before running examples)
yarn editor:dev                # Start dev server for hot reload during web editor development
```

### Running Examples
The `examplelatest/` directory contains the example app that uses the local library.
```bash
yarn examplelatest start       # Start Metro bundler
yarn examplelatest android     # Run on Android
yarn examplelatest ios         # Run on iOS
```

### Testing & Linting
```bash
yarn typecheck                 # TypeScript type checking
yarn lint                      # Run ESLint
yarn lint --fix               # Auto-fix linting errors
yarn test                      # Run Jest tests
```

### Development Mode (Hot Reload)
For web editor changes with hot reload:
1. Run `yarn editor:dev`
2. Set `DEV: true` in `useEditorBridge`:
```tsx
const editor = useEditorBridge({
  DEV: true,
  DEV_SERVER_URL: 'http://localhost:1234', // optional custom port
});
```

### Cleanup
```bash
yarn clean                     # Remove build folders (useful when switching architectures)
```

## Architecture Overview

TenTap is a React Native rich text editor built on **Tiptap** and **ProseMirror**, using a **WebView**-based architecture with a bridge communication pattern.

### Core Architecture

The editor operates through three main layers:

1. **Native Layer (React Native)**
   - `RichText.tsx`: The WebView component that renders the editor
   - `useEditorBridge.tsx`: Hook that creates the editor bridge instance
   - `Toolbar/`: Native toolbar components

2. **Bridge Layer**
   - `src/bridges/base.ts`: Base `BridgeExtension` class that defines the bridge pattern
   - `src/bridges/*.ts`: Individual bridge implementations (bold, italic, link, etc.)
   - Bridges enable communication between native and web layers

3. **Web Layer (Tiptap)**
   - `src/simpleWebEditor/Tiptap.tsx`: Tiptap editor component running in WebView
   - `src/webEditorUtils/useTenTap.tsx`: Hook that initializes Tiptap with bridge extensions
   - Built HTML output in `src/simpleWebEditor/build/editorHtml`

### Bridge Extension Pattern

The `BridgeExtension` class (`src/bridges/base.ts`) is the core abstraction for extending the editor. Each bridge can:

- **Define Tiptap extensions**: `tiptapExtension` - the Tiptap extension to use
- **Handle messages**: `onBridgeMessage` - handle messages from native to web
- **Send messages**: `onEditorMessage` - handle messages from web to native
- **Extend state**: `extendEditorState` - add custom state to the editor state object
- **Extend instance**: `extendEditorInstance` - add methods to the editor bridge
- **Add CSS**: `extendCSS` - inject custom styles

Example: The `bold.ts` bridge exports a `BoldBridge` that extends the base with Tiptap's bold extension and adds `toggleBold()` method to the editor instance.

### Communication Flow

**Native → Web**: Actions are sent via `editor.sendAction()` or `editor.[action]()`, which posts messages to the WebView. The web layer receives these in `useTenTap` via `window.addEventListener('message')`.

**Web → Native**: State updates and events are sent via `sendMessage()`, which calls `window.ReactNativeWebView.postMessage()`. The native layer receives these in `RichText.tsx`'s `onWebviewMessage`.

### Key Files

- `src/index.tsx`: Main exports - all bridges and components are exported from here
- `src/RichText/index.ts`: Internal exports for the RichText module
- `src/types/EditorBridge.ts`: Type definitions for the editor bridge interface
- `src/types/Messaging.ts`: Type definitions for message passing between native and web
- `src/RichText/EditorHelper.ts`: Helper class for imperative editor operations

### New Architecture Support

The library supports React Native's New Architecture (Fabric/TurboModules) on 0.73.5+. Some workarounds exist for Android Fabric duplicate message bug (see `useEditorBridge.tsx:106`).

### Monorepo Structure

- Root: Library package
- `examplelatest/`: Example React Native app demonstrating usage
- `website/`: Documentation site (VitePress)

## Important Notes

- **Always build the editor** before running examples: `yarn editor:build`
- **Yarn workspaces are required** - npm is not supported
- Changes to library JavaScript reflect immediately in examples without rebuild
- Native code changes require rebuilding the example app
- The `injectCSS()` method allows runtime CSS injection into the WebView
- `EditorHelper.setEditorLastInstance()` enables imperative access to the most recent editor instance
