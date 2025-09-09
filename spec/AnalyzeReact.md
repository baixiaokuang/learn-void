# Adding a React Panel to VS Code: Analysis and Porting Guide

## Overview

**Goal**: Add a first-class React UI as a built-in VS Code panel (no webviews) by using a native workbench View Container + View Pane that mounts a React app into the pane's DOM.

**Pattern**: A new workbench contribution under `src/vs/workbench/contrib/void` registers a View Container in the Auxiliary Bar and a single View Pane that calls a mount function from a bundled React entry. React integrates with core services via a ServicesAccessor exposed at mount time.

## Key Integration Points

### Entrypoint Contribution
**File**: `src/vs/workbench/contrib/void/browser/void.contribution.ts`
- Collects and imports all Void modules (pane, actions, services, CSS, etc.)
- Imported by workbench startup so the feature loads

### View Container + View Pane
**File**: `src/vs/workbench/contrib/void/browser/sidebarPane.ts`
- Registers a container in the Auxiliary Bar with id `workbench.view.void` and a single view
- Defines a ViewPane subclass that, in `renderBody`, calls a mount function from the built React bundle (`mountSidebar`)
- The mount is performed inside `instantiationService.invokeFunction` to get a ServicesAccessor, enabling React to consume VS Code services
- Registers a small WorkbenchContribution that opens the container after restore so the panel appears on startup

### Commands, Keybindings, and View Title Menus
**File**: `src/vs/workbench/contrib/void/browser/sidebarActions.ts`
- Adds a command to open the sidebar and a Ctrl/Cmd + L action to send the current selection to chat (specific to Void)
- Also wires view title buttons (New Chat, History, Settings)
- For a minimal panel you only need an open/toggle command and optionally a keybinding and a view title button

### React Mounting Pattern
- The React source lives under `src/vs/workbench/contrib/void/browser/react/src/...` and is built into `src/vs/workbench/contrib/void/browser/react/out/...`
- Panel code imports from the built outputs (e.g., `react/out/sidebar-tsx/index.js`) and calls a mount function (`mountSidebar`) that returns a dispose function to unmount and clean up
- A helper (`mountFnGenerator`) sets up a React root and registers core services for use within React
- This avoids using webviews and lets React access VS Code services through the accessor set up at mount time

### CSS
**File**: `src/vs/workbench/contrib/void/browser/media/void.css`
- Styles used by the panel and shared UI
- Imported by the Void contribution so it loads into the workbench

## React Build Pipeline

### Build Tool
**tsup** (ESM output, styles injected into the JS bundle)

### Tailwind Scoping
`build.js` invokes `scope-tailwind` to copy `src` to `src2` with a scoped prefix (`void-`) so Tailwind classes don't leak, then runs tsup to produce `out/*.js` entries.

### Configuration Files

#### `react/tsup.config.js`
- ESM output to `out`
- `injectStyle: true`
- `noExternal` set to bundle React and other dependencies into the output
- Keeps deep VS Code imports external for efficiency

#### `react/build.js`
- Orchestrates `scope-tailwind` + `tsup` for build and watch
- In watch mode, uses `nodemon` to re-run `scope-tailwind` on changes and `tsup --watch`

#### `react/tsconfig.json`
- TypeScript config for the React subtree
- `react-jsx`, `NodeNext` module resolution

## Workbench Wiring

`workbench.common.main.ts` imports the Void contribution: `./contrib/void/browser/void.contribution.js`

**This is essential** - without this import the contribution won't run and the panel won't register.

## Package Scripts and Dependencies

### Scripts Added
- Build and watch scripts for the React subtree that run `build.js` from the React folder

### Dependencies Added
- React and React DOM for the panel UI
- tsup, tailwindcss, scope-tailwind, nodemon for the React build pipeline

## Non-Essential Void Modifications
**(Not required for a basic React panel)**

- Electron main process channel registrations and services (metrics, updates, SCM, MCP) in `src/vs/code/electron-main/app.ts`
- Product shape changes (`voidVersion`) and About dialog changes
- Extensive Void services for chat, settings, context gathering, etc.

**You do not need these to render a React panel** - they are specific to Void's feature set.

## What to Replicate in a Clean VS Code Repo (Minimal Panel)

### 1. Create a New Contribution Folder
Create `src/vs/workbench/contrib/yourname` with:

#### `your.contribution.ts`
Imports your sidebar pane, actions, and any CSS

#### `sidebarPane.ts`
- Registers a View Container in the Auxiliary Bar and a single View Pane
- In `renderBody`, mount your React entry using `instantiationService.invokeFunction(accessor => mount(parent, accessor))`
- Register a small WorkbenchContribution to open it on startup if desired

#### `sidebarActions.ts`
- Adds a command to open or toggle the panel
- Optionally add a keybinding and a view title button

#### `media/your.css`
- Styles for the panel
- Import this stylesheet from your contribution

### 2. Add a React Subtree
Create `src/vs/workbench/contrib/yourname/browser/react` with:

- **tsconfig** for JSX and NodeNext module resolution
- **tsup config** to build ESM outputs under `react/out` and inject styles
- **Simple build wrapper** that calls tsup (and watch, if needed)
  - If using Tailwind, optionally scope it first like Void does
  - Otherwise skip scoping for simplicity
- **Mount helper** that creates a React root and returns a dispose function
- **Export a `mountYourSidebar` entry** - your pane imports this built entry (from `react/out`) and calls it at render time

### 3. Wire the Contribution at Startup
In `src/vs/workbench/workbench.common.main.ts`, import your contribution:
```typescript
./contrib/yourname/browser/your.contribution.js
```

### 4. Update Package Scripts and Dependencies
- Add build and watch scripts to call the React build wrapper
- Ensure React and React DOM are available
- Ensure tsup is installed for bundling
- Tailwind and scope-tailwind are optional unless you require scoped styling

### 5. Validate Locally
- Build the React bundle (run your build script for the React subtree)
- Run VS Code's watch or build tasks
- Confirm the new container appears in the Auxiliary Bar and the React UI renders
- Use your toggle/open command to show/hide it

## Files in Void That Illustrate Each Responsibility

### Contribution Entry
- `src/vs/workbench/contrib/void/browser/void.contribution.ts`

### View Container + View Pane and Auto-open
- `src/vs/workbench/contrib/void/browser/sidebarPane.ts`

### Commands, Keybindings, and View Title Menus
- `src/vs/workbench/contrib/void/browser/sidebarActions.ts`

### React Bundle and Mounting Pattern
- `src/vs/workbench/contrib/void/browser/react/src/util/mountFnGenerator.tsx` (React root + disposal + service registration)
- `src/vs/workbench/contrib/void/browser/react/src/sidebar-tsx/index.tsx` (exposes mount function used by sidebar)
- `src/vs/workbench/contrib/void/browser/react/tsup.config.js` and `build.js` (bundling and Tailwind scoping)
- `src/vs/workbench/contrib/void/browser/react/tsconfig.json` (JSX + NodeNext)

### Styles Imported into Workbench
- `src/vs/workbench/contrib/void/browser/media/void.css` (imported by `void.contribution.ts`)

### Workbench Startup Import
- `src/vs/workbench/workbench.common.main.ts` (imports the Void contribution)

### Package Scripts and Dependencies
- `package.json` contains `buildreact` and `watchreact` scripts for the Void React subtree and includes React, tsup, Tailwind, and related tooling

## Minimal Skeleton Included in This Repo

A minimal example has been added under `src/vs/workbench/contrib/yourname` showing the smallest viable setup:

### Core Files
- **`your.contribution.ts`**: imports sidebar, actions, and styles
- **`sidebarPane.ts`**: registers a container and a single pane, mounts a React bundle, and auto-opens after restore
- **`sidebarActions.ts`**: toggle command and sample keybinding
- **`media/your.css`**: minimal styles

### React Subtree
- **tsup config, build wrapper**: simple build setup
- **Simple Sidebar component**: basic React component
- **Mount helper**: creates a React root and returns a dispose function
- The pane imports from `react/out` and calls the exported mount function

### Wiring
- `workbench.common.main.ts` is wired to import the minimal contribution
- `package.json` has scripts to build or watch the React bundle

## Implementation Summary (What Was Added)

### New Contribution Entry and View Files
- `src/vs/workbench/contrib/yourname/browser/your.contribution.ts`
- `src/vs/workbench/contrib/yourname/browser/sidebarPane.ts`
- `src/vs/workbench/contrib/yourname/browser/sidebarActions.ts`
- `src/vs/workbench/contrib/yourname/browser/media/your.css`

### React Subtree for the Minimal Panel
- `src/vs/workbench/contrib/yourname/browser/react/tsconfig.json`
- `src/vs/workbench/contrib/yourname/browser/react/tsup.config.js`
- `src/vs/workbench/contrib/yourname/browser/react/build.js`
- `src/vs/workbench/contrib/yourname/browser/react/src/your-sidebar/Sidebar.tsx`
- `src/vs/workbench/contrib/yourname/browser/react/src/your-sidebar/index.tsx`
- `src/vs/workbench/contrib/yourname/browser/react/src/util/mount.tsx`

### Workbench Wiring and Scripts
- `src/vs/workbench/workbench.common.main.ts` now imports the yourname contribution
- `package.json` includes scripts to build and watch the yourname React bundle

## Build and Run (Minimal Yourname Panel)

1. Build the React bundle for yourname using the `buildreact-yourname` script
2. For development, start `watchreact-yourname` in a terminal to watch and rebuild the bundle on changes
3. Run or watch the VS Code workbench as you normally do
4. Verify the new panel appears in the Auxiliary Bar after restore
5. Use the **Yourname: Toggle Panel** command (Ctrl/Cmd + Shift + Y) to show or hide it

## Key IDs and Behavior

- **View Container ID**: `workbench.view.yourname`
- The container is registered in the Auxiliary Bar and contains a single view that renders the React component
- A WorkbenchContribution opens the container after restore to make the panel visible automatically

## Important Notes

- **No webviews are used** - React renders directly into the workbench view's DOM
- This enables access to VS Code services through the ServicesAccessor at mount time if you choose to extend the minimal example
- The minimal setup avoids Tailwind and complex service integrations for clarity
- If you adopt Tailwind, consider scoping styles to prevent leakage

## Porting Checklist (Minimal Panel)

- [ ] Create a new contrib folder with your contribution entry, pane, actions, and styles
- [ ] Add a React subtree that builds to ESM outputs and injects styles; export a mount function
- [ ] Import the built entry in the pane and mount it via `instantiationService.invokeFunction` to access services if needed
- [ ] Import your contribution in `workbench.common.main.ts`
- [ ] Add scripts and dependencies for React and your bundler
- [ ] Build the React bundle, run VS Code, and verify the panel appears and renders

## Final Guidance

- This approach avoids webviews and keeps the React UI fully inside the workbench, enabling direct access to VS Code services
- If you do not need service access, you can still follow the same mounting pattern and keep your React app self-contained
- Electron main changes, IPC channels, and the expanded Void services are **not required** for a simple panel - only include them if your feature needs them
- If you adopt Tailwind, consider scoping it (as Void does) so styles do not bleed into the workbench
- Otherwise, keep your CSS conservative and namespaced
