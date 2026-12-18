## 2026-12-18

- Phase 1: added `CorelDRAW-Compatible` as a built-in workspace in the existing `WorkspaceSwitcher` list. Switching reuses the existing workspace manager and does not change document or dock state. No CorelDRAW-specific menus, toolbars, shortcuts, property bars or panels were added.
- Audited the existing CorelDRAW-Compatible workspace implementation. The audit inventory, state trace, persistence assessment, missing behavior, and test status are in `docs/coreldraw-workspace-audit.md`.

- Phase 2: gave the CorelDRAW-Compatible workspace a distinct layout using existing infrastructure: a double-column Tools rail, rulers, Control bar/property-bar area, advanced toolbar mode, hidden Contextual Task Bar, and Properties-first right dock. Essentials and its layout remain unchanged.

- Phase 3: added a workspace-conditional Corel-style menu organization that reuses existing registered commands. The Table menu is omitted until real table operations exist, and the VectorCraft Default menu tree remains unchanged.

- Phase 4: added a Corel-compatible toolbox slot order to the existing Tools rail. It reuses existing tool IDs and behavior, adds familiar tooltip/card aliases for exact mappings, and leaves Corel-Custom unsupported tools out of the rail.

- Phase 5: added automatic activation/restoration of a dedicated Corel-compatible shortcut profile. Existing tool commands are remapped only in that profile; the default profile is restored on exit and existing keymap conflict/focus handling remains in use.

- Fixed the Phase 5 view bindings: F2 zooms in, F3 zooms out, and F4 fits all objects. Non-macOS Cut/Copy/Paste aliases are kept on Ctrl+X/C/V so they do not conflict with the F keys.
