# CorelDRAW-Compatible Workspace Audit

## Baseline and scope

The repository starts from VectorCraft v0.26.0 (`8b3e132210`). The existing implementation is commit `90df4f9dd8` (`Added CorelDRAW compatible workspace on the list`). This audit found no additional workspace implementation to preserve or replace.

## Existing workspace inventory

### WorkspaceSwitcher

The existing app-bar switcher is `WorkspaceSwitcher` in `crates/ui-egui/src/workspaces.rs`. It is shown by the application chrome and receives the live `WorkspaceSet` plus the existing Reset, New Workspace, and Manage Workspaces command rows. A selected workspace is sent through the existing `window.workspace` command, which calls `workspaces::switch`.

The switcher is also backed by the Window → Workspace item list. The same `WorkspaceSet::builtin` entries feed the switcher and menu.

### CorelDRAW-Compatible workspace

- Display name: `CorelDRAW-Compatible`
- Constant: `CORELDRAW_COMPATIBLE`
- Generated workspace ID: `coreldraw-compatible`
- Definition: one built-in entry with the Properties dock tab in front and a two-column Tools rail
- Configuration:
  - Control bar shown
  - Rulers shown
  - Advanced toolbar mode
  - Contextual Task Bar hidden
  - Properties tab active in the right dock
  - Default status and Help bar settings

The entry is now visually distinct from `Essentials` through its double-column Tools rail, rulers, Control bar/property-bar area, and Properties-first right dock. It is still not a CorelDRAW-specific menu, shortcut, or panel implementation.

### VectorCraft Default

VectorCraft Default remains the existing `Essentials` built-in workspace. It is not renamed or replaced by this implementation. Its existing layout and record configuration are unchanged.

## Selection state trace

Selecting a workspace through `WorkspaceSwitcher`:

1. Calls `window.workspace` with the selected workspace name.
2. Resolves the built-in or saved workspace.
3. Remembers the record and live dock layout of the workspace being left.
4. Calls `WorkspaceSet::select` for the target, keeping independent layout state.
5. Applies the target workspace record.
6. Reconciles the dock layout and closes stale flyouts.
7. Synchronizes workspace units with the engine session.
8. Reopens panels required by the target layout.

This path does not run document serialization, reset the active document, or call document undo/redo history operations. The switcher therefore does not introduce a document-model change. A dedicated test for selection and zoom preservation is not present; the focused test currently guards dock layout, but not selection, zoom, or history.

## UI elements affected

Workspace records and layouts affect:

- Dock/panel arrangement
- Control bar visibility and docking position
- Rulers
- Toolbar compact/advanced mode
- Contextual Task Bar visibility and hidden actions
- Status bar and Help bar
- Open panel state
- Last-used Tools flyout choices
- Custom toolbars
- Workspace-specific Stroke and Type units

The CorelDRAW-Compatible entry supplies an existing-layout configuration: `fronts = ["properties"]`, `tools_steps = 2`, Control bar enabled, rulers enabled, advanced toolbar enabled, and the Contextual Task Bar disabled. It has no Corel-specific menu or panel implementation.

## Persistence

Workspace state is part of serializable `UiState` and is saved in the application settings store. `AppSettings` serializes `UiState` plus engine preferences, and `UiState::sanitized` re-supplies built-in workspaces from code.

Built-in definitions are regenerated, while the current workspace ID, target layout, remembered layout changes, and workspace records are serialized. An unknown saved current workspace falls back to `Essentials`.

Existing tests cover a generic `UiState`/workspace JSON round trip and restored workspace layouts/records. There is no dedicated restart test for a CorelDRAW-Compatible current workspace. Persistence is structurally supported, but restart behavior for this entry has not been visually or mechanically verified end-to-end.

## Existing functionality

- Existing two-way workspace switching through the application switcher
- Existing bidirectional state for switching back to a workspace
- Independent remembered layouts and chrome values
- Reset through the existing workspace reset command
- Window → Workspace built-in item generation
- Workspace units
- Workspace JSON state serialization
- Generic workspace round-trip tests

## Missing or incomplete functionality

- No CorelDRAW-specific menu bar arrangement or menu commands
- No CorelDRAW-specific shortcut bindings
- No additional property-bar controls beyond the existing Control bar
- No additional Corel-specific docker/panel implementation
- No dedicated CorelDRAW persistence/restart test
- No dedicated test that selection, zoom, undo, and redo remain unchanged
- No CorelDRAW compatibility claim is currently implemented or justified

## Duplications and placeholders

No duplicate workspace manager or selector was found. The existing implementation reuses `WorkspaceSet`, `WorkspaceRecord`, `WorkspaceSwitcher`, and `window.workspace`.

The CorelDRAW entry is a workspace-layout configuration, not a duplicate implementation. It reuses `WorkspaceSet`, `WorkspaceRecord`, `builtin_workspace`, the existing Tools rail, Control bar, rulers, and Properties dock. It does not duplicate graphics operations or add a parallel application command system.

## Test status

- `cargo test -p vectorcraft-ui-egui 'workspaces::tests::coreldraw_workspace_switches_both_directions_and_changes_layout'`: passed
- `cargo test -p vectorcraft-ui-egui 'workspaces::tests::painting_shows_tools_in_two_columns_and_essentials_keeps_its_own'`: passed
- `cargo test -p vectorcraft-ui-egui 'menus::tests::coreldraw_menu_tree_reuses_registered_commands_and_omits_table'`: passed
- `cargo test -p vectorcraft-ui-egui 'edit_toolbar::tests'`: 42 passed
- `cargo test -p vectorcraft-ui-egui 'workspaces::tests::save_apply_round_trip'`: passed
- Full application restart/visual smoke test: not run in this audit

## Stabilization assessment

Phase 2 extends the existing built-in item with a visibly distinct layout: double-column Tools, rulers, Control bar, advanced toolbar, hidden Contextual Task Bar, and Properties-first dock. The implementation reuses the existing workspace manager and preserves Essentials. It should not be described as CorelDRAW-compatible UI yet; menus, Corel-specific shortcuts, and additional property/docker controls remain future work.

## Phase 3 menu audit

When `CorelDRAW-Compatible` is active, the menu tree uses the existing command model under a Corel-style organization:

- File, Edit, View, Layout, Object, Effects, Bitmaps, Text, Tools, Window, and Help
- Existing File, Edit, View, Object, Effect, Type, Window, and Help command sections are reused
- Layout uses existing document setup, artboard, ruler, grid, and guide commands
- Bitmaps uses existing crop, rasterize, edit-original, and Image Trace commands
- Tools uses existing toolbar, Control, Properties, shortcut, preferences, and custom-toolbar commands
- Table is omitted because no real table command implementation is present

The default workspace keeps the original VectorCraft menu titles and tree. Workspace selection remains the only trigger: `Listed::of` carries the active workspace name into menu-tree construction, and the menu model rebuild already includes the active workspace name in its state key.

## Phase 4 toolbox audit

When `CorelDRAW-Compatible` is active, the existing Tools rail uses a workspace-specific slot order. It includes existing Pick/Selection, Shape/Direct Selection, Freehand/Pencil, Bezier/Pen, Rectangle, Ellipse, Polygon, Text/Type, Zoom, Hand, and existing shape/fill/paint tools in real flyout groups.

The aliases are tooltip/card labels only. They do not replace tool IDs, shortcuts, icons, or engine behavior. CorelDRAW-specific labels are not applied to unsupported tools. In particular, no fake Crop or Interactive Fill tool is added; those operations remain absent from the Corel toolbox unless a real existing tool is mapped.

## Phase 5 shortcut audit

Entering `CorelDRAW-Compatible` activates a dedicated shortcut set containing existing tool command bindings:

- Selection: V
- Direct Selection: A
- Pencil: N
- Pen: P
- Rectangle: M
- Ellipse: L
- Polygon: Y
- Type: T
- Zoom: Z
- Zoom In: F2
- Zoom Out: F3
- Fit All in Window: F4

On non-macOS systems, Cut/Copy/Paste keep their primary Ctrl+X/C/V bindings while the F2/F3/F4 aliases remain available to the view commands.

Leaving CorelDRAW-Compatible restores the shortcut set that was active before entry. Switching workspaces does not rewrite the default shortcut set. The existing keymap preserves text-field typing behavior and canvas/system shortcut scopes. The existing `shortcuts.conflicts` engine is used to report conflicts after activation where a drawn keymap is available.
