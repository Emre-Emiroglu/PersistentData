# Templates

Starting points for code that uses the PersistentData package. Replace the placeholders, rename
each file to `{ClassName}.cs` (e.g. `SaveData.cs.txt` → `PlayerProgress.cs`), and move it to the
project's folder and namespace (match existing `Data/ValueObjects/`, `Models/` folders).

| Placeholder | Meaning | Example |
|---|---|---|
| `__NAMESPACE__` | The project's namespace (match neighbouring files) | `MyGame.Runtime` |
| `__DATA__` | Save-data class name, PascalCase | `PlayerProgress` |
| `__SAVE_NAME__` | File name without extension (stable, unique, no path characters) | `PlayerProgress` |
| `__FEATURE__` | ModelViewMediatorController feature name, PascalCase | `Progress` |
| `__MENU__` | Sub-menu under *Tools* for the editor helper | `MyGame` |

| File | Becomes | Notes |
|---|---|---|
| `SaveData.cs.txt` | `{Data}` | Public fields with defaults + `Version` |
| `PersistentModel.cs.txt` | `{Feature}Model : Model<{Feature}Settings>` | Needs the ModelViewMediatorController package and an existing `{Feature}Settings`; uses the static facade |
| `SaveRepository.cs.txt` | `{Data}Repository` | Plain class around an injected `IPersistentDataService`, with first-run fallback and version migration |
| `PersistentDataBootstrap.cs.txt` | `PersistentDataBootstrap` | `BeforeSceneLoad` initialization from the config asset; skip if a DI scope already calls `Initialize` |
| `EncryptionKeyGenerator.cs.txt` | `EncryptionKeyGenerator` | **Editor only** (Editor folder or Editor asmdef); generates Base64 key + IV |
| `InMemoryPersistentDataService.cs.txt` | `InMemoryPersistentDataService` | Test double for EditMode tests (test assembly) |

Use either `PersistentModel` (static facade, MVMC projects) or `SaveRepository` (DI / instance)
for one piece of data, not both.

Remember to tell the user the editor steps: open *Tools → PersistentData → PersistentDataEditor*
once to create `Assets/Resources/PersistentData/PersistentDataConfig.asset`, choose the serializer
and extension, and (for `EncryptedJson`) paste the generated key and IV.
