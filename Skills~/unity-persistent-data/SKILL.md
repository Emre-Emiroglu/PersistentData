---
name: unity-persistent-data
description: Save, load and delete game data in a Unity project that uses the PersistentData package (com.emreemiroglu.persistentdata), a file-based save system that writes plain or AES-encrypted JSON (Newtonsoft) to Application.persistentDataPath. Use whenever the user wants to add a save system or save/load player progress, currency, inventory, settings/options, level index, tutorial flags or save slots, persist an MVC/MVMC Model's state in LoadData/SaveData, initialize the service at startup (bootstrap, VContainer LifetimeScope, RuntimeInitializeOnLoadMethod), switch between JSON and encrypted JSON, generate or configure the AES Key/IV, set up the PersistentDataConfig asset or the Tools/PersistentData editor window, delete saves or reset progress, save on pause/quit, version or migrate save data, write a custom ISerializer, or write tests for code that saves data. Also use when debugging NullReferenceException from PersistentDataServiceUtilities.Save/Load, "[PersistentData] Config is null. Initialization aborted.", FileNotFoundException "File '...' not found.", IOException "already exists and overwrite is false.", CryptographicException (invalid key/IV size, padding is invalid), FormatException on a Base64 string, JsonSerializationException / JsonReaderException ("Self referencing loop detected", "Could not create an instance of type", "Unexpected character encountered"), values that come back as defaults after loading, or CS0104 'JsonSerializer' is an ambiguous reference, and when the code references PersistentDataServiceUtilities, PersistentDataService, IPersistentDataService, ISerializer, JsonSerializer, EncryptedJsonSerializer, SerializerType, PersistentDataConfig, PersistentDataEditor or the PersistentData.Runtime namespace.
---

# Unity PersistentData

PersistentData (`com.emreemiroglu.persistentdata`, Unity 6000.2+) saves any object that
Newtonsoft.Json can serialize to **one file per name** in `Application.persistentDataPath`:
`{persistentDataPath}/{name}.{fileExtension}`. Everything lives in the namespace
`PersistentData.Runtime` (assembly `PersistentData.Runtime`); the editor window is in
`PersistentData.Editor`. It depends on `com.unity.nuget.newtonsoft-json` (3.2.1).

| Type | Kind | Responsibility |
|---|---|---|
| `PersistentDataServiceUtilities` | `static class` | Global access point: `Initialize(...)`, then `Save` / `Load` / `Delete` / `DeleteAll` |
| `IPersistentDataService` | interface | `Save<T>(name, data, overwrite = true)`, `Load<T>(name)`, `Delete(name)`, `DeleteAll()` |
| `PersistentDataService` | `sealed class` | File implementation: `new PersistentDataService(ISerializer, fileExtension)` |
| `ISerializer` | interface | `string Serialize<T>(T)`, `T Deserialize<T>(string)` |
| `JsonSerializer` | `sealed class` | Plain JSON (`JsonConvert` default settings) |
| `EncryptedJsonSerializer` | `sealed class` | JSON → AES (CBC/PKCS7) → Base64; ctor takes Base64 key and IV |
| `SerializerType` | `enum` | `Json = 0`, `EncryptedJson = 1` |
| `PersistentDataConfig` | `ScriptableObject` | `SerializerType`, `FileExtension` (default `"dat"`), `Key`, `Iv` |
| `PersistentDataEditor` | `EditorWindow` | *Tools → PersistentData → PersistentDataEditor*: edits the config, Initialize, open folder, delete all |

```
 startup: PersistentDataServiceUtilities.Initialize()          (reads Resources/PersistentData/PersistentDataConfig)
      or  PersistentDataServiceUtilities.Initialize(type, ext, key, iv)
                │
                ▼
 Save("progress", data) ─► ISerializer.Serialize ─► File.WriteAllText(persistentDataPath/progress.dat)
 Load<T>("progress")    ◄─ ISerializer.Deserialize ◄─ File.ReadAllText (FileNotFoundException if missing)
```

Your job with this skill: initialize the service exactly once at startup, design save-data
types that Newtonsoft round-trips correctly, load with a first-run fallback, save at the right
moments, and tell the user which editor steps remain (config asset, key/IV).

## Hard rules

1. **Check installation and assembly references first.**
   - Installed? Look for `com.emreemiroglu.persistentdata` in `Packages/manifest.json` (or
     `packages-lock.json`), or for the package files under `Assets/` if it was imported as a
     `.unitypackage` (then `com.unity.nuget.newtonsoft-json` must be installed separately). If missing,
     tell the user to add it via *Package Manager → Add package from git URL* →
     `https://github.com/Emre-Emiroglu/PersistentData.git`.
   - Assembly `PersistentData.Runtime` is auto-referenced, so `Assembly-CSharp` sees it. Code in its
     **own asmdef** must list `"PersistentData.Runtime"` in `references`, otherwise
     `CS0246 ... 'PersistentData' could not be found`. Asmdefs with `overrideReferences: true`
     (test assemblies) that use `[JsonProperty]` etc. also need `"Newtonsoft.Json.dll"` in `precompiledReferences`.
   - Add `using PersistentData.Runtime;`.
2. **Never edit the package.** It is read-only under `Packages/` / `Library/PackageCache/`. Need
   `Exists`, `TryLoad`, atomic writes or other settings? Wrap `IPersistentDataService` or implement
   `ISerializer` in the project (see `references/api.md#extending-without-editing-the-package`).
3. **Initialize before the first `Save`/`Load`, once, on the main thread.** The static
   `PersistentDataServiceUtilities` holds a private service that is `null` until `Initialize` runs:
   any `Save`/`Load`/`Delete`/`DeleteAll` before that throws **`NullReferenceException`** (also the
   editor window's *Delete All Saved Data* button before *Initialize*). Call it in the earliest
   bootstrap: the root/application `LifetimeScope` (`Configure`, before models are resolved), a
   `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]` method, or the
   bootstrap scene's `Awake`. The `PersistentDataService` constructor reads
   `Application.persistentDataPath`, so never initialize from a field initializer, a
   `MonoBehaviour`/`ScriptableObject` constructor or a background thread.
4. **`Initialize()` without arguments needs the config asset at exactly
   `Resources/PersistentData/PersistentDataConfig`** (any `Resources` folder; the editor window
   creates `Assets/Resources/PersistentData/PersistentDataConfig.asset`). If it is missing it only
   logs `[PersistentData] Config is null. Initialization aborted.` and keeps the previous (possibly
   null) service — it does **not** throw. Calling `Initialize` again replaces the service.
5. **`Load<T>` of a name that was never saved throws `FileNotFoundException`** — it never returns a
   default. There is no `Exists`. Use the first-run pattern: set defaults, then
   `try { LoadData(); } catch (FileNotFoundException) { SaveData(); }`. Catch other exceptions
   (corrupted file, wrong key) separately and **don't overwrite the file blindly** — that silently
   wipes the player's progress. `Delete(name)` of a missing file throws `FileNotFoundException` too.
6. **Design save types for Newtonsoft, not for Unity's serializer.** Saved: public fields and
   public properties (including getter-only ones). Restored: public fields, properties with a
   **public** setter, and constructor parameters whose names match members. `private` fields
   (even with `[SerializeField]`) and `private set` properties are **not** restored unless marked
   `[JsonProperty]`. Unity types such as `Vector3`/`Quaternion`/`Color` throw
   `Self referencing loop detected for property 'normalized'` — store floats or a small DTO.
   Interface/abstract members fail on load (`Could not create an instance of type ...`). Never
   save `UnityEngine.Object`s (GameObjects, ScriptableObjects, sprites) — save ids instead.
   Missing JSON members keep the value from the constructor/initializer, so adding fields later is safe.
7. **Names are file names.** `name` becomes `{name}.{fileExtension}` directly: no extension in the
   name, no invalid path characters, unique per data type, stable across versions (renaming a
   field used in `nameof(...)` renames the file and loses old saves). Sub-folders (`"slots/1"`) only
   work if the folder exists, and `DeleteAll` does not look inside them. Give `fileExtension`
   **without** the dot (`"dat"`, not `".dat"`).
8. **`DeleteAll()` deletes every `*.{fileExtension}` file in the top level of
   `persistentDataPath`**, not only files this service wrote. Use a distinctive extension if other
   systems store files there, and never call it from gameplay code without a confirmation.
9. **Encrypted JSON needs a valid AES key and IV in Base64**: the key must decode to 16, 24 or
   32 bytes (AES-128/192/256), the IV to exactly 16 bytes — e.g. a 24-character Base64 string for
   16 bytes. Invalid Base64 → `FormatException` in the constructor (i.e. in `Initialize`); an
   empty or wrong-size key/IV → `CryptographicException` on the first `Save`/`Load`. The IV is
   fixed and the key ships inside the build (`Resources`), so this is **obfuscation against casual
   save editing, not real security**. Changing key, IV or serializer type makes existing saves
   unreadable — plan a migration or a reset.
10. **Every `Save`/`Load`/`Delete` logs with `Debug.Log`** and does synchronous file I/O. Save on
    meaningful changes, checkpoints, `OnApplicationPause(true)` (mobile) and `OnApplicationQuit`
    — never every frame.
11. **Follow the package's code style** in code you write next to it: `sealed` classes,
    `#region Constants / Fields / ReadonlyFields / Getters / Constructor / Core / Executes` blocks,
    `[SerializeField] private` fields with read-only getters, `_camelCase` private fields,
    expression bodies for one-liners. Match the project's namespace and folder layout (look for
    `Data/ValueObjects/*PersistentData.cs` and models that already call `PersistentDataServiceUtilities`).

## Workflow: persisting a feature

1. **Explore.** `grep -rn "PersistentDataServiceUtilities\|IPersistentDataService" Assets` — find
   where `Initialize` is called (root `LifetimeScope`, bootstrap) and how existing models save
   (e.g. MVMC `Model.LoadData`/`SaveData` with a `*PersistentData` struct). Check that
   `Assets/Resources/PersistentData/PersistentDataConfig.asset` exists if `Initialize()` is used.
2. **Make sure it is initialized** once at startup (rule 3). If nothing calls `Initialize` yet, add
   it to the root scope or use `templates/PersistentDataBootstrap.cs.txt`.
3. **Define the save data** (`templates/SaveData.cs.txt`): a plain class or struct with public
   fields (or a constructor), default values, and an `int Version` if it may change shape.
4. **Load and save it** — in an MVMC model (`templates/PersistentModel.cs.txt`), or in a small
   repository class around `IPersistentDataService` (`templates/SaveRepository.cs.txt`) when the
   project uses DI or needs `Exists`/`TryLoad`/tests. Defaults first, then load with the first-run
   fallback (rule 5), `SaveData()` after each change.
5. **Encryption (optional).** Generate a key/IV (`templates/EncryptionKeyGenerator.cs.txt`), put
   them into the config via the editor window, set `Serializer Type` to `EncryptedJson`.
6. **Finish with the editor steps** for the user: open *Tools → PersistentData → PersistentDataEditor*
   once (creates the config asset), choose the serializer/extension, paste key/IV if encrypted, and
   delete old saves (*Delete All Saved Data* after *Initialize Persistent Data Service*) when the
   save format changed during development.

Full examples (bootstrap without DI, VContainer application scope, MVMC models, settings, save
slots, encryption, inventory with versioning, save on pause/quit, custom serializer, tests):
`references/examples.md`. Exact API, file layout and edge cases: `references/api.md`.

## Quick reference

```csharp
using System.IO;
using PersistentData.Runtime;
using UnityEngine;

// Startup (once): from Resources/PersistentData/PersistentDataConfig ...
PersistentDataServiceUtilities.Initialize();
// ... or explicitly
PersistentDataServiceUtilities.Initialize(SerializerType.Json, "dat", "", "");

// Save data type: public fields (or a matching constructor), Newtonsoft-friendly.
public sealed class PlayerProgress
{
    public int Version = 1;
    public int CurrentLevelIndex;
    public int Coins = 100;
}

// Load with first-run fallback
PlayerProgress progress = new();
try { progress = PersistentDataServiceUtilities.Load<PlayerProgress>("PlayerProgress"); }
catch (FileNotFoundException) { PersistentDataServiceUtilities.Save("PlayerProgress", progress); }

// Change + save (overwrite defaults to true)
progress.Coins += 50;
PersistentDataServiceUtilities.Save("PlayerProgress", progress);
PersistentDataServiceUtilities.Save("PlayerProgress", progress, overwrite: false); // IOException if it exists

// Delete
PersistentDataServiceUtilities.Delete("PlayerProgress");   // FileNotFoundException if missing
PersistentDataServiceUtilities.DeleteAll();                // every *.dat in persistentDataPath

// Instance API (DI / tests / second extension)
IPersistentDataService service = new PersistentDataService(new JsonSerializer(), "dat");
```

## Troubleshooting

| Symptom | Cause → fix |
|---|---|
| `NullReferenceException` in `PersistentDataServiceUtilities.Save/Load/Delete/DeleteAll` | `Initialize` never ran, ran later than the first call (script order, model created before the scope initialized it), or `Initialize()` aborted (next row). Initialize first, in the root scope / `BeforeSceneLoad`. |
| `[PersistentData] Config is null. Initialization aborted.` | No `PersistentDataConfig` at `Resources/PersistentData/PersistentDataConfig`. Open the editor window once (creates it) or move/rename the asset; or call `Initialize(type, ext, key, iv)`. |
| `FileNotFoundException: File '.../name.dat' not found.` | First run / never saved / deleted / different name or extension. Use the first-run fallback; check the name and the config's extension. |
| `IOException: File '...' already exists and overwrite is false.` | `Save(name, data, false)` on an existing file. Pass `true` (the default) or `Delete` first. |
| `FormatException` (Base64) during `Initialize` | Key or IV in the config is not valid Base64. Generate new ones. |
| `CryptographicException` (key/IV size, "Specified key is not a valid size", "...IV does not match the block size") on Save/Load | `EncryptedJson` with an empty or wrong-length key/IV. Key = 16/24/32 bytes, IV = 16 bytes, Base64-encoded. |
| `CryptographicException` "Padding is invalid and cannot be removed" on Load | File was written with another key/IV. Restore the old key/IV or delete the save. |
| `FormatException` on Load with `EncryptedJson` | File is plain JSON (written before encryption was enabled). Migrate or delete. |
| `JsonReaderException: Unexpected character encountered while parsing value` on Load with `Json` | File is encrypted (written with `EncryptedJson`) or corrupted. |
| `JsonSerializationException: Self referencing loop detected for property 'normalized'` | Saving `Vector3`/`Quaternion`/`Color` etc. Store floats or a DTO. |
| `JsonSerializationException: Could not create an instance of type ...` | Interface/abstract field or list element. Use concrete types or a type id + factory. |
| Loaded values are defaults / zero | Fields are `private`/`[SerializeField]`, properties have `private set`, or the constructor parameter names don't match. Use public fields, public setters or `[JsonProperty]`. |
| Progress lost after an update | Save name changed (`nameof` of a renamed field), extension changed in the config, key/IV/serializer changed, or a `catch (Exception) { SaveData(); }` overwrote a file that failed to load. |
| `DeleteAll` removed unrelated files | Another system uses the same extension in `persistentDataPath`. Use a distinctive extension. |
| `DirectoryNotFoundException` on Save | Name contains a sub-folder that doesn't exist. Create it (`Directory.CreateDirectory`) or use flat names (`"slot_1"`). |
| `UnityException: get_persistentDataPath can only be called from the main thread` / "...not allowed to be called from a MonoBehaviour constructor" | `Initialize` / `new PersistentDataService` called from a thread, field initializer or constructor. Move it to `Awake`/`Configure`/`BeforeSceneLoad`. |
| `CS0104: 'JsonSerializer' is an ambiguous reference` | File has both `using Newtonsoft.Json;` and `using PersistentData.Runtime;`. Write `PersistentData.Runtime.JsonSerializer` or add an alias. |
| `CS0246 'PersistentData' could not be found` | The project asmdef doesn't reference `PersistentData.Runtime`. |

## Tests

Code that depends on `IPersistentDataService` is easy to test in EditMode: inject an in-memory
fake (`templates/InMemoryPersistentDataService.cs.txt`) or a real `PersistentDataService`. Code
that uses the static `PersistentDataServiceUtilities` writes to the **real** `persistentDataPath`:
initialize it with a test-only extension (e.g. `"test"`) in `[SetUp]` and clean up in
`[TearDown]` (`DeleteAll()` only removes files with that extension). Test asmdefs reference
`PersistentData.Runtime` (plus `UnityEngine.TestRunner`, `UnityEditor.TestRunner`,
`nunit.framework.dll`, and `Newtonsoft.Json.dll` if the tests use Newtonsoft attributes) and the
project's own assembly. See `references/examples.md#10-tests`.
