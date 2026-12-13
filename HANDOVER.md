# Handover: Context Switcher Debugging

## Problem
Windows desktop utility for managing window contexts — currently in MVP development. Need to identify and fix issues preventing the app from working correctly.

## Constraints
- **Windows-only** — uses `win32gui` API, cannot run in WSL
- PyQt6-based GUI application
- Python 3.11+

## Map
| Path | Role |
|------|------|
| `projects/context-switcher/` | Project root |
| `main.py` | Entry point — imports and calls `src/main_window.main()` |
| `src/main_window.py` | Main UI (33KB) — PyQt6 window with list of pinned windows |
| `src/window_manager.py` | Windows API wrapper — `win32gui` enumeration and activation |
| `src/data_store.py` | JSON persistence — saves/loads pinned windows |
| `ContextSwitcher.exe` | Built executable (36MB) — built via PyInstaller/py2app |
| `README.md` | Full specification — features, tech stack, UX design |

## Deadends
- *Unknown* — awaiting details on what specifically is broken (crash? window switching not working? UI issue?)

## Progress
- **Initial commit** (Feb 20): Full MVP source code committed
  - Main window UI with pinned windows list
  - Window manager (win32gui wrapper)
  - JSON data persistence
  - App icon (octopus mascot 🐙)
- **Second commit**: Added `ContextSwitcher.exe` (36MB binary)
- **Missing components** (per README plan):
  - `src/picker_dialog.py` — window picker dialog (+ button)
  - `src/mini_widget.py` — floating mini button

## Strategy
Build a PyQt6 Windows app that:
1. Lists user-pinned windows with context notes
2. One-click to switch focus via `SetForegroundWindow()`
3. JSON persistence of pinned windows
4. Optional mini floating widget

## Next Steps
1. **Identify the bug** — What specifically isn't working?
   - App crashes on startup?
   - Window enumeration returns empty?
   - Clicking item doesn't switch to window?
   - JSON save/load fails?
2. **Run in debug mode** — `cd projects/context-switcher && uv run python main.py`
3. **Check error output** — Look for Python tracebacks
4. **Fix identified issue**
5. **Rebuild exe** if needed: `uv py2app context-switcher` or similar

## Unknowns
- What specific debugging is needed? (crash, feature broken, etc.)
- Was the app ever run successfully?
- Does the exe work on the Windows machine?

## Running the App
```bash
cd projects/context-switcher
uv run python main.py
```

## Dependencies (from pyproject.toml)
- PyQt6
- pywin32
- (see uv.lock for pinned versions)