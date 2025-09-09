Here’s a concise map of how this fork adds a React-powered panel to VS Code and what to replicate in a clean VS Code repo.

  High-Level Approach

  - Add a new workbench contribution under src/vs/workbench/contrib/void.
  - Register a new View Container + View Pane in the Auxiliary Bar and mount a React component into the pane’s DOM.
  - Build the React UI to ESM bundles and import them from the contribution.
  - Wire a startup contribution and commands/menus to open and interact with the view.
  - Import the contribution from workbench.common.main.ts so it loads.

  Core Files To Create

  - src/vs/workbench/contrib/void/browser/void.contribution.ts:
      - Acts as the entrypoint; imports all other Void browser/common modules and CSS.
      - Example: import './contrib/void/browser/void.contribution.js'; is added to workbench.common.main.ts.
  - src/vs/workbench/contrib/void/browser/sidebarPane.ts:
      - Registers a new View Container and a single View Pane (ID workbench.view.void) in ViewContainerLocation.AuxiliaryBar.
      - Implements SidebarViewPane extends ViewPane and mounts React via mountSidebar(parent, accessor).
      - Auto-opens the view at startup with a small WorkbenchContribution that executes a command to open the container.
  - src/vs/workbench/contrib/void/browser/sidebarActions.ts:
      - Adds commands, keybindings, and View title menu items.
      - Key commands:
      - `void.sidebar.open` to open the container and focus chat.
      - A Ctrl/Cmd+L action (`VOID_CTRL_L_ACTION_ID`) that opens the view and adds the editor selection to chat.
      - “New Chat” and “History” view title actions with `MenuId.ViewTitle` and `when: ContextKeyExpr.equals('view',
  VOID_VIEW_ID)`.
  - src/vs/workbench/contrib/void/browser/media/void.css:
      - Styling for the panel and shared UI (scrollbars, buttons).
      - Imported inside void.contribution.ts.

  React Mounting Pattern

  - Source location: src/vs/workbench/contrib/void/browser/react/src/...
  - Build to ESM bundles: src/vs/workbench/contrib/void/browser/react/out/...
  - Import the built files from TypeScript:
      - In sidebarPane.ts: import { mountSidebar } from './react/out/sidebar-tsx/index.js'
  - Mount helper: react/src/util/mountFnGenerator.tsx:
      - Creates a React root and wires VS Code services via a ServicesAccessor.
      - Returns dispose to unmount and clean up disposables.

  React Services Bridge

  - src/vs/workbench/contrib/void/browser/react/src/util/services.tsx:
      - _registerServices(accessor) grabs all needed workbench/platform/editor services and stores them in a React-accessible
  singleton.
      - Provides React hooks to read service state and subscribe to changes (e.g., settings state, theme, chat threads, etc.).
      - This is how the React components interoperate with VS Code services without webviews.

  Settings Pane (Optional but Illustrative)

  - src/vs/workbench/contrib/void/browser/voidSettingsPane.ts:
      - Example of rendering React inside an EditorPane.
      - Registers an EditorInput and an EditorPane, mounts mountVoidSettings(...) (from react/out), and adds actions:
      - `workbench.action.toggleVoidSettings` to toggle settings via the layout control menu.
      - `workbench.action.openVoidSettings` to open via Command Palette.

  Workbench Wire‑In

  - Modify src/vs/workbench/workbench.common.main.ts:
      - Add: import './contrib/void/browser/void.contribution.js';
      - This ensures the contribution is loaded.

  Build For React

  - src/vs/workbench/contrib/void/browser/react/tsup.config.js:
      - Builds multiple entrypoints under src2/* into out/* as ESM with styles inlined (injectStyle: true).
      - Marks all bare imports as “noExternal” to bundle React and related deps into the output.
  - src/vs/workbench/contrib/void/browser/react/build.js:
      - Wrapper script for development/production builds.
      - Uses scope-tailwind to copy src→src2 with scoped CSS classes (prefix void-) and then runs tsup.
      - Watch mode spawns nodemon and tsup --watch.
  - src/vs/workbench/contrib/void/browser/react/tsconfig.json:
      - Local TS config for type-checking React TS/TSX (NodeNext, react-jsx).

  Package Scripts and Deps

  - package.json changes:
      - Scripts:
      - `buildreact`: `cd src/vs/workbench/contrib/void/browser/react && node build.js`
      - `watchreact`: same with `--watch`
  - Dependencies (subset relevant for React build):
      - `react`, `react-dom`
      - `tsup`, `tailwindcss`, `scope-tailwind`, `nodemon`
      - `@types/react`, `@types/react-dom`
  - The fork uses ESM at root ("type": "module"), consistent with current VS Code.

  Key IDs and Constants

  - View Container and View:
      - VOID_VIEW_CONTAINER_ID = 'workbench.view.void'
      - VOID_VIEW_ID = VOID_VIEW_CONTAINER_ID
  - Startup opener:
      - WorkbenchContribution SidebarStartContribution runs after restore to open the container via ICommandService.
  - Actions:
      - void.sidebar.open: opens and focuses chat.
      - VOID_CTRL_L_ACTION_ID: Ctrl/Cmd+L, opens view and sends selection.

  What You Need To Replicate In VS Code

  1. Create a new src/vs/workbench/contrib/yourname with:
      - A browser/your.contribution.ts as your entrypoint.
      - A browser/yourSidebarPane.ts that:
       - Registers a View Container in `AuxiliaryBar`.
       - Defines a `ViewPane` that mounts a React bundle with `accessor`.
       - Optionally registers a startup WorkbenchContribution to auto-open the container.
  - A browser/media/your.css and import it in your contribution.

  2. Build pipeline for React:
      - Add a browser/react/ folder with React source and the build.js + tsup.config.js approach (or any bundler producing ESM with
  CSS injected).
      - Import built files only from workbench code (e.g., ./react/out/sidebar-tsx/index.js).
  3. Wire it into VS Code:
      - Add import './contrib/yourname/browser/your.contribution.js'; to src/vs/workbench/workbench.common.main.ts.
  4. Update package.json:
      - Add react, react-dom, tsup, scope-tailwind, tailwindcss, nodemon, and scripts for building/watching the React bundles.

  Notes and Tips

  - This fork mounts React directly in workbench panes (not via Webviews). That means the React code can call VS Code services via
  ServicesAccessor; ensure you import/access services only inside instantiationService.invokeFunction(accessor => { ... }).
  - Keep the React output ESM and import by relative path from the contribution; bundler should inline styles to avoid extra
  loaders.
  - If you only need a simple React panel, you can skip the additional Void services and electron-main channels. The minimal path
  is the view container + view pane + React mount + build pipeline + workbench import.

  Want me to draft a minimal skeleton under src/vs/workbench/contrib/yourname that mirrors this pattern without the extra Void
  services?
