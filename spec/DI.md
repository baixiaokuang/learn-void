**What It Is**
- A scaffold/example for wiring a workbench “contribution” and/or DI “service” into the app (VS Code–style platform). It shows how to define a service token, register an action, and register a startup contribution.

**Key Elements**
- Service token: `IDummyService` interface with `_serviceBrand` and `createDecorator('DummyService')` to identify it in DI.
- Sample action: `void.dummy` (`Action2`) with F1 visibility, title “dummy: Init”, and keybinding `Ctrl/Cmd+0`. In `run`, it resolves `IDummyService` via `accessor.get(...)` and logs.
- Contribution/service class: `DummyService` extends `Disposable`, implements both `IWorkbenchContribution` and `IDummyService`. It DI-injects `ICodeEditorService` (unused, just as an example).

**Registration**
- `registerSingleton(IDummyService, DummyService, InstantiationType.Eager)`: binds the DI service token to `DummyService` (eager = instantiate early).
- `registerWorkbenchContribution2(DummyService.ID, DummyService, WorkbenchPhase.BlockRestore)`: registers `DummyService` to be constructed during early workbench startup (“mounts on start”).

**Behavior**
- With both registrations kept, two instances can be created: one for the DI singleton and another for the workbench contribution. The action retrieves the DI service instance when invoked and logs “Hi <undefined>”.

**How To Customize**
- Rename `DummyService`/`IDummyService`/string IDs to your feature-specific names; ensure the ID strings are unique.
- Implement real logic in `DummyService` and/or the action `run(...)`.
- Decide between patterns:
  - Only a DI service: keep `registerSingleton(...)`, remove workbench contribution.
  - Only a contribution: keep `registerWorkbenchContribution2(...)`, remove service registration and interface.
  - If you intentionally want both, be aware of multiple instances.

**Notes**
- `_serviceBrand: undefined` is the platform’s nominal-typing pattern for services.
- `KeybindingWeight.VoidExtension` sets keybinding precedence relative to others.

