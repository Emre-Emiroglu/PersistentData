## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-persistent-data`): teaches AI assistants how to initialize the service, design save data that round-trips through Newtonsoft JSON, load with a first-run fallback, save at the right moments, use encrypted JSON and troubleshoot common problems
  - `SKILL.md`: rules (initialization order, missing files, Newtonsoft member rules, file names, `DeleteAll` scope, key/IV sizes), workflow, quick reference and troubleshooting table with the package's real messages
  - `references/api.md`: every type and member, file layout, what Newtonsoft saves and restores, exceptions and log messages, lifecycle, wiring with VContainer and ModelViewMediatorController models, extending without editing the package, testing
  - `references/examples.md`: complete examples (player progress without DI, VContainer application scope, MVC currency model, audio settings in their own file type, save slots, encrypted saves, inventory with versioning and migration, autosave on pause/quit, custom serializer, tests)
  - `templates/`: starting points for save data, a persistent model, a repository, a bootstrap, an AES key/IV generator and an in-memory test service
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag
- `ROADMAP.md` with planned features

### Changed
- README: usage section now shows the required `Initialize` call and where files are stored

### Fixed
- README: usage snippets called a non-existent `PersistentDataUtilities` class; the class is `PersistentDataServiceUtilities`
- README: loading a nonexistent key throws `FileNotFoundException` (it was documented as returning a default value)
- README: the encrypted serializer needs a Base64 key of 16, 24 or 32 bytes and a Base64 IV of 16 bytes (it was documented as "16-character Base64 strings")
- README: the editor window's serializer options are `Json` and `EncryptedJson`
- `.unitypackage`: the Editor and test assembly definitions now reference the Runtime assembly shipped in the package (in 1.0.0 they pointed to a missing GUID, so the editor window and the tests did not compile)

### Removed
- N/A

## [1.0.0] - 2026-01-29

### Added
- Core persistent data service with save, load, delete and deleteAll operations.
- Support for two serialization types: JSON and encrypted JSON with AES encryption.
- Static utility access via PersistentDataServiceUtilities for easy integration.
- Configuration system using ScriptableObject for customizing serializer options.
- Editor window for managing persistent data and configuration settings.
- Comprehensive logging system for tracking operations.
- Robust error handling for file operations.
- Unit tests for both edit mode and play mode validation.
- Documentation including README with usage examples.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A