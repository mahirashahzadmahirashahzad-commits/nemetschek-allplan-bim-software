<div align="center">

# Nemetschek Allplan BIM Architectural Design Suite — Windows Desktop Client

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://mahirashahzadmahirashahzad-commits.github.io/nemetschek-allplan-bim-software/)

[![lic](https://img.shields.io/badge/lic-ofl--1.1-2f81f7?style=flat-square&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/powershell--7-5%2B-54aeff?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-production-2ea44f?style=flat-square&labelColor=0d1117)]() [![system](https://img.shields.io/badge/system-windows_10_%2F_11-0969da?style=flat-square&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/installs-3.4k-1f6feb?style=flat-square&labelColor=0d1117)]()

</div>

---

Nemetschek Allplan is a BIM authoring environment for Windows 10 and 11 that unifies 2D drafting, parametric 3D building modeling, and model-derived documentation within a single project database. The platform ships with IFC 2x3/4 exchange, DWG/DXF round-trip mapping, quantity takeoff and reporting, structural analysis modules, and a Python-based automation layer for extending model geometry and report data. Configuration is driven through documented paths under ProgramData and AppData, while command-line flags support scripted project opens, imports, exports, and batch execution. This README details system requirements, feature scope, configuration settings, format behavior, keyboard workflows, and diagnostics for common viewport, licensing, and import issues.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Parametric building modeling** — authors walls, slabs, columns, and openings as intelligent objects that propagate changes across every linked plan, section, and schedule.
- **Model-derived documentation** — generates floor plans, sections, elevations, and sheet layouts directly from the building model, keeping drawings consistent with the underlying geometry.
- **IFC data exchange** — imports and exports IFC 2x3 and IFC 4 for coordination with structural and MEP consultants, preserving BIM properties and object classifications.
- **PythonParts automation** — executes Python scripts that create or modify model geometry, apply attribute rules, and generate report data within the project environment.
- **Quantity takeoff and reporting** — extracts areas, volumes, and element schedules from model attributes into configurable report layouts for cost estimation and documentation.
- **DWG/DXF round-trip** — imports and exports AutoCAD drawings with layer and attribute mapping profiles to support handover to CAD-only workflows.
- **Bimplus cloud synchronization** — publishes model snapshots to the Nemetschek cloud for multi-discipline review, issue tracking, and coordination across teams.
- **Workgroup data service** — stores projects on a shared Allplan Server for concurrent team access with element-level edit serialization.
- **Structural analysis integration** — prepares and exports analytical models and load data for structural verification workflows.
- **Configurable workspace and toolbars** — per-user settings, custom PythonParts libraries, and symbol collections stored in versioned profile directories.

## How It Works

Nemetschek Allplan operates as a unified desktop authoring environment in which every drawing, schedule, and report is derived from a single building information model rather than maintained as disconnected files. The application launches into a project workspace backed by a local or server-hosted project database, and all subsequent edits are written transactionally to that database so that linked views remain consistent.

**Model-first authoring.** Walls, slabs, columns, openings, and other building elements are created as parametric objects with embedded attributes. Each object carries geometry, material assignment, layer membership, and classification data. Because plans, sections, and elevations are generated as views of the model rather than as independent drawings, a geometry change propagates to every derived view on the next recalculation, which is triggered manually or on demand via the view refresh command.

**Documentation derivation.** The layout editor assembles plan views, sections, details, and schedules onto printable sheets. Viewports on a layout reference model views by identifier, so sheet content stays synchronized with the model. Annotation, dimensioning, and labeling tools attach to model geometry and update when the underlying element changes, which keeps construction documentation aligned with design revisions.

**Data exchange pipeline.** Import and export run through dedicated format modules. IFC 2x3 and IFC 4 translators map native element types and property sets to the corresponding IFC entities, preserving BIM attributes for coordination with structural and MEP consultants. DWG and DXF translators apply configurable layer and attribute mapping profiles so that CAD-only recipients receive drawings with the expected layer structure. Each translation writes a trace log to the local log directory for diagnostics.

**Automation layer.** The PythonParts runtime executes Python scripts inside the application process, giving scripts direct access to the model API. Scripts can generate or modify geometry, read and write element attributes, and populate report data. Scripts are loaded from a user library directory and can be invoked interactively, bound to toolbar commands, or executed at launch through the command-line interface for batch processing.

**Quantity takeoff and reporting.** The report engine queries model attributes and element classifications to extract areas, volumes, counts, and schedules. Report definitions are stored as reusable layouts, and output can be rendered to the layout editor or exported as tabular data. Because reports read from the live model, quantities refresh automatically as the design evolves.

**Multi-user coordination.** In Workgroup deployments, project data resides on a shared server component that serializes element-level edits, allowing concurrent drafting within the same project without overwriting. Published model snapshots can be pushed to the cloud coordination service for multi-discipline review and issue tracking, while the desktop client retains full authoring capability against the local or server project database.

**Licensing and session behavior.** At startup the application shell initializes the license client, which checks out entitlements from a configured license server or cloud service before unlocking licensed modules. Optional modules are gated at runtime, so the same installation can serve different capability sets depending on the entitlements checked out for the current user.

## Compatibility

Nemetschek Allplan is validated on 64-bit Windows 10 (21H2 or newer) and Windows 11 (23H2 or newer). The desktop client, the PythonParts runtime, the IFC and DWG/DXF exchange modules, and the Nemetschek license client all run natively on these platforms; no additional runtimes or compatibility layers are required beyond the redistributables bundled with the installer. 32-bit operating systems, Windows 7, and Windows 8.1 are not supported by the current release and receive no compatibility updates.

Hardware compatibility is driven primarily by the OpenGL and DirectX viewport backends. Allplan requires an OpenGL 4.3 capable GPU with at least 1920x1080 display resolution; a dedicated GPU with 4 GB VRAM and 2560x1440 resolution is recommended for models above 500 MB. The `GraphicsEngine` setting switches between the OpenGL and DirectX rendering paths, so driver-level incompatibilities can be mitigated without changing hardware. Models are stored on an SSD, with a separate project drive recommended for multi-project teams. 32 GB of RAM is recommended when working with large coordination models, while 16 GB is sufficient for single-discipline drafting.

Exchange compatibility spans the common BIM and CAD formats: IFC 4 and IFC 2x3 import and export (tested up to 1.5 GB and 1 GB respectively), DWG  import and export at sheet level, and DXF R12 for geometry-only exchange. The Bimplus publish path supports model snapshots up to 2 GB for multi-discipline review. Format support depends on the licensed modules, so the IFC and DWG/DXF modules must be active for their respective workflows.

Deployment compatibility covers both single-user and Workgroup configurations. Single-user installations keep the project database in a local data folder, while Workgroup installations connect to an Allplan Server instance for concurrent access; the license client checks out entitlements from either the server or the Nemetschek cloud service. Firewall rules must permit TCP port  between workstations and the license server. The `LicenseServerTimeout` setting accommodates slower network links.

Nemetschek Allplan interoperates with external engineering tooling through IFC and PythonParts: structural analysis workflows consume exported IFC models, and PythonParts can reach file-based data sources and HTTP services subject to workstation permissions. Compatibility with third-party structural and MEP applications is bounded by the exchange formats listed above rather than by direct integrations.

## Configuration Reference

Installation paths, project database locations, and runtime preferences are resolved from a layered set of configuration scopes: machine-wide defaults under `%PROGRAMDATA%`, per-user overrides under `%APPDATA%`, and transient session state under `%LOCALAPPDATA%`. The tables below document the storage locations, tunable settings, exchange-format behavior, input bindings, and non-interactive launch flags that govern a Nemetschek Allplan deployment.

### Configuration Paths

| Path | Purpose |
|------|---------|
| `%PROGRAMDATA%\Nemetschek\Allplan\\` | Machine-wide installation data, module registration records, and shared server connection profiles |
| `%APPDATA%\Nemetschek\Allplan\\` | Per-user preferences, toolbar arrangements, workspace layout, and the recent project list |
| `%LOCALAPPDATA%\Nemetschek\Allplan\\Log\` | Application logs, diagnostic dumps, and import/export trace files |
| `%APPDATA%\Nemetschek\Allplan\\Usr\` | User-authored PythonParts, SmartParts libraries, and custom symbol collections |
| `%PROGRAMDATA%\Nemetschek\License\` | License client cache and activation records |
| `%LOCALAPPDATA%\Nemetschek\Allplan\\Cache\` | Local view cache and temporary model preview data |

### Tunable Settings

| Setting | Default | Notes |
|---------|---------|-------|
| `AutoSaveInterval` | 10 min | Adjust under Options, General, Save; shorten for extended modeling sessions |
| `UndoSteps` | 50 | Raise to 100 for heavy detailing work at the cost of additional RAM |
| `GraphicsEngine` | OpenGL | Switch to the DirectX fallback if viewport rendering artifacts appear |
| `SystemLanguage` | Windows locale | Set explicitly to prevent mixed-language dialogs after updates |
| `UpdateChannel` | Stable | Switch to Beta only on non-production workstations |
| `LogLevel` | Info | Set to Debug for import/export diagnostics, then revert |
| `LicenseServerTimeout` | 30 s | Increase on slow networks with Allplan Server deployments |

### Exchange Format Behavior

| Format | Direction | Max tested model size | Geometry fidelity | When to pick |
|--------|-----------|----------------------|-------------------|--------------|
| IFC 4 | Import and export | 1.5 GB | High, preserves BIM properties | Coordination with structural and MEP consultants |
| IFC 2x3 | Import and export | 1 GB | High, widest compatibility | Legacy partner workflows |
| DWG  | Import and export | 200 MB per sheet | Medium, 2D-focused | Handover to CAD-only drafters |
| DXF R12 | Import and export | 50 MB | Low, geometry only | Simple layout exchange |
| Bimplus | Publish | 2 GB | High, cloud model | Multi-discipline review and issue tracking |

### Keyboard Bindings

| Action | Shortcut |
|--------|----------|
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Undo | `Ctrl+Z` |
| Redo | `Ctrl+Y` |
| Switch to plan view | `F2` |
| Switch to isometric view | `F3` |
| Toggle object snap | `F11` |
| Open layer manager | `Ctrl+L` |
| Open report editor | `Ctrl+R` |
| Recalculate all views | `F5` |

### Non-Interactive Launch Flags

| Flag | Argument | Purpose |
|------|----------|---------|
| `-project` | `path\project.als` | Open a specific project file at launch |
| `-pythonscript` | `path\script.py` | Execute a Python script against the opened project |
| `-import` | `file.ifc` | Import the given file into the active project |
| `-export` | `file.dwg` | Export the active project to the given format |
| `-batch` | none | Run without the interactive shell, exit on completion |
| `-license` | `server:port` | Override the configured license server |
| `-log` | `debug` | Set log verbosity for the session |
| `-norestore` | none | Skip workspace restoration on startup |

```
Allplan.exe -project "D:\Projects\Tower\Tower.als" -pythonscript "D:\Scripts\update_walls.py" -batch -log debug
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | Project could not be opened |
| 2 | Python script raised an exception |
| 3 | License check failed |
| 4 | Import or export failed |

## FAQ

### Are project data and configuration portable between workstations?

Project folders can be relocated or archived as a unit, and per-user settings under `%APPDATA%\Nemetschek\Allplan\\` can be copied to reproduce a workspace layout. For team deployments, keep shared module registration and server connection profiles under `%PROGRAMDATA%\Nemetschek\Allplan\\` so every workstation resolves the same paths.

### Can PythonParts reach external data sources such as spreadsheets or web services?

Yes. The PythonParts runtime exposes a full Python interpreter, so scripts can use standard libraries for file parsing, HTTP requests, and database connectivity. Access is bounded by the workstation's file and network permissions, and long-running calls should be wrapped so the modeling session is not blocked.

### How are concurrent edits coordinated in multi-user projects?

Workgroup deployments route edits through the Allplan Server data service, which serializes changes at the element level so drafters can share a project without overwriting one another. Cloud-side review and issue tracking are handled separately through Bimplus publication, which keeps coordination state distinct from the authoring database.

### What determines whether a module is available in the interface?

Module availability is resolved at startup from the license client cache and the shared installation data. If an optional module such as Bridge, Engineering, or Precast does not appear, verify that its registration is present under `%PROGRAMDATA%\Nemetschek\Allplan\\` and that the corresponding entitlement is checked out.

### How should large IFC exchanges be scoped to avoid memory pressure?

Prefer IFC 4 for coordination where all parties support it, and fall back to IFC 2x3 for legacy partners. For models above roughly 1 GB, split exports by discipline or storey, enable Debug logging to capture failing entity identifiers, and import into a clean test project first to separate size limits from model corruption.

### Can command-line execution run unattended for scheduled jobs?

The `-batch` flag suppresses the interactive shell and exits on completion, which makes scripted imports, exports, and Python-driven updates suitable for scheduled tasks. Combine it with `-log` to capture diagnostics per run and inspect the exit code to detect project, script, license, or exchange failures.

## License

Nemetschek Allplan is distributed under a commercial, seat-based license model administered through the Nemetschek License Service. Each installation activates against a named-user or network seat, and the activation record is cached locally under `%PROGRAMDATA%\Nemetschek\License\`. Perpetual seats and subscription seats are both supported; subscription seats renew on a fixed term and must revalidate against the license service before the term expires.

Licensed capabilities are gated per module rather than per binary. The base architecture seat unlocks 2D drafting, 3D building modeling, derived documentation, and DWG/DXF round-trip. The IFC import-export module, the Report and layout editor, and optional engineering disciplines (Bridge, Engineering, Precast) each carry their own entitlement and are enabled only when the corresponding module key is present in the activation record. PythonParts and SmartParts runtime execution is included with every seat; custom automation scripts authored by the licensee remain the licensee's property.

Network deployments under Allplan Server use floating seats: the client checks out a seat at launch and returns it on exit, with `LicenseServerTimeout` governing how long a client waits for a checkout on congested links. Concurrent use beyond the checked-out seat count is refused rather than queued. Standalone workstations use node-locked activation tied to the machine fingerprint and require re-activation after significant hardware changes.

Redistribution, sublicensing, reverse engineering, and decoupling of modules from their entitlement records are prohibited. Model data authored in Allplan, including IFC exports and report outputs, remains the licensee's own; the license imposes no claim on project content. Third-party libraries bundled with the installer are governed by their respective notices, which ship alongside the application in the installation's notices directory. Feature availability on any given workstation therefore reflects both the installed release year and the set of module keys activated for that seat.