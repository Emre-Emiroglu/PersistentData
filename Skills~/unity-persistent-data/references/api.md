# PersistentData API reference

Package: `com.emreemiroglu.persistentdata` · Assemblies: `PersistentData.Runtime` (auto-referenced),
`PersistentData.Editor` (Editor only) · Namespaces: `PersistentData.Runtime`, `PersistentData.Editor` ·
Dependency: `com.unity.nuget.newtonsoft-json` 3.2.1.

## Contents
- [Files on disk](#files-on-disk)
- [PersistentDataServiceUtilities](#persistentdataserviceutilities)
- [IPersistentDataService](#ipersistentdataservice)
- [PersistentDataService](#persistentdataservice)
- [ISerializer](#iserializer)
- [JsonSerializer](#jsonserializer)
- [EncryptedJsonSerializer](#encryptedjsonserializer)
- [SerializerType](#serializertype)
- [PersistentDataConfig](#persistentdataconfig)
- [PersistentDataEditor (editor window)](#persistentdataeditor-editor-window)
- [What Newtonsoft saves and restores](#what-newtonsoft-saves-and-restores)
- [Exceptions and log messages](#exceptions-and-log-messages)
- [Lifecycle and initialization](#lifecycle-and-initialization)
- [Wiring: VContainer](#wiring-vcontainer)
- [Wiring: ModelViewMediatorController models](#wiring-modelviewmediatorcontroller-models)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## Files on disk

- Path: `Path.Combine(Application.persistentDataPath, $"{name}.{fileExtension}")`.
  `persistentDataPath` is read **once**, in the `PersistentDataService` constructor.
- One file per `name`; content is the serializer's output written with `File.WriteAllText`
  (UTF-8, no BOM) and read with `File.ReadAllText`. Writes are not atomic (no temp file / backup).
- `name` is used verbatim: `"slots/1"` → `{path}/slots/1.dat` (the folder must exist).
  An extension given with a dot (`".dat"`) produces `name..dat`. An empty extension produces `name.`.
- Typical `persistentDataPath`: Windows `%userprofile%\AppData\LocalLow\<company>\<product>`,
  macOS `~/Library/Application Support/<company>/<product>`, Android `/storage/emulated/0/Android/data/<package>/files`,
  iOS `Application/<guid>/Documents`. The editor window's *Open Persistent Data Path* reveals it.
  The Editor and builds share the same folder on desktop platforms.

## PersistentDataServiceUtilities

`public static class PersistentDataServiceUtilities` — a static facade over one private
`IPersistentDataService` field (null until initialized).

| Member | Behaviour |
|---|---|
| `static void Initialize()` | `Resources.Load<PersistentDataConfig>("PersistentData/PersistentDataConfig")`. Found → `Initialize(config.SerializerType, config.FileExtension, config.Key, config.Iv)`. Not found → `Debug.LogError("[PersistentData] Config is null. Initialization aborted.")` and return; the current service (maybe null) is kept. Never throws for a missing config. |
| `static void Initialize(SerializerType serializerType, string fileExtension, string key, string iv)` | Replaces the service: `Json` → `new PersistentDataService(new JsonSerializer(), fileExtension)`; `EncryptedJson` → `new PersistentDataService(new EncryptedJsonSerializer(key, iv), fileExtension)`; any other value → JSON. `key`/`iv` are ignored for `Json` (pass `""`). Logs `Persistent Data Service initialized`. Invalid Base64 key/IV → `FormatException` here. No null/empty check on `fileExtension`. |
| `static void Save<T>(string name, T data, bool overwrite = true)` | Forwards to the service. Not initialized → `NullReferenceException`. |
| `static T Load<T>(string name)` | Forwards. Not initialized → `NullReferenceException`. |
| `static void Delete(string name)` | Forwards. Not initialized → `NullReferenceException`. |
| `static void DeleteAll()` | Forwards. Not initialized → `NullReferenceException`. |
| `static void LogPersistentDataServiceInitialized()` | `Debug.Log("Persistent Data Service initialized")` (used internally). |
| `static void LogPersistentDataServiceFileSaved(string filePath)` | `Debug.Log($"File '{filePath}' saved")`. |
| `static void LogPersistentDataServiceFileLoaded(string filePath)` | `Debug.Log($"File '{filePath}' loaded")`. |
| `static void LogPersistentDataServiceFileDeleted(string filePath)` | `Debug.Log($"File '{filePath}' deleted")`. |
| `static void ThrowSaveIOException(string filePath)` | Throws `IOException($"File '{filePath}' already exists and overwrite is false.")`. |
| `static void ThrowFileNotFoundException(string filePath)` | Throws `FileNotFoundException($"File '{filePath}' not found.")`. |

Notes:
- The `Log*`/`Throw*` helpers are public only because `PersistentDataService` uses them; game
  code doesn't need them.
- There is no `IsInitialized`, `Exists` or `TryLoad`, and no way to get the underlying
  `IPersistentDataService`. If you need those, create your own `PersistentDataService` instance (or
  wrap it, see [Extending](#extending-without-editing-the-package)).
- The static state survives scene loads. With *Enter Play Mode Options* (domain reload disabled)
  it also survives between play sessions — initialize every time anyway; re-initializing is cheap.
- `Resources.Load` path: the folder must be literally `PersistentData` and the asset name
  `PersistentDataConfig`, inside any `Resources` folder.

## IPersistentDataService

```csharp
public interface IPersistentDataService
{
    void Save<T>(string name, T data, bool overwrite = true);
    T Load<T>(string name);
    void Delete(string name);
    void DeleteAll();
}
```

Inject this interface into your own classes (repositories, models) to keep them testable; register
`PersistentDataService` as its implementation in a DI container.

## PersistentDataService

`public sealed class PersistentDataService : IPersistentDataService`

| Member | Behaviour |
|---|---|
| `PersistentDataService(ISerializer serializer, string fileExtension)` | Stores both, reads `Application.persistentDataPath` (main thread only; not from field initializers / `MonoBehaviour` constructors) and logs `Persistent Data Service initialized`. No null checks. |
| `void Save<T>(string name, T data, bool overwrite = true)` | `overwrite == false` and the file exists → `IOException` (`File '...' already exists and overwrite is false.`). Otherwise serializes and `File.WriteAllText` (creates or replaces), then logs `File '...' saved`. Serializer exceptions propagate and nothing is written. Missing folder → `DirectoryNotFoundException`. |
| `T Load<T>(string name)` | File missing → `FileNotFoundException` (`File '...' not found.`). Otherwise reads, deserializes, logs `File '...' loaded`, returns. Deserialization exceptions propagate. |
| `void Delete(string name)` | File missing → `FileNotFoundException`. Otherwise `File.Delete` and logs `File '...' deleted`. |
| `void DeleteAll()` | `Directory.GetFiles(persistentDataPath, "*.{fileExtension}")` (top directory only) and `Delete(fileNameWithoutExtension)` for each → one log per file. Deletes **every** file with that extension, also ones written by other code. |

Notes:
- Several instances can coexist, e.g. JSON for settings (`"cfg"`) and encrypted JSON for progress
  (`"sav"`); `DeleteAll` of one only touches its own extension.
- Not thread-safe for the same file; `Save`/`Load` themselves don't call Unity APIs (only
  `Debug.Log`), so they may run on a worker thread if you serialize access yourself.
- Saving `null` writes `null`; loading it returns `null` for reference types and throws
  `JsonSerializationException` for non-nullable value types.

## ISerializer

```csharp
public interface ISerializer
{
    string Serialize<T>(T obj);
    T Deserialize<T>(string str);
}
```

Implement it for other formats or settings (pretty-printed JSON, `TypeNameHandling`, compression)
and pass it to `new PersistentDataService(serializer, ext)`. The static facade only knows the two
built-in serializers.

## JsonSerializer

`public sealed class JsonSerializer : ISerializer` — `JsonConvert.SerializeObject(obj)` /
`JsonConvert.DeserializeObject<T>(str)` with **default** settings (compact, no type names,
reference loops throw, enums as numbers, dictionary enum keys as names).

Name clash: `Newtonsoft.Json.JsonSerializer` has the same simple name. A file with both
`using Newtonsoft.Json;` and `using PersistentData.Runtime;` gets `CS0104` — fully qualify
(`new PersistentData.Runtime.JsonSerializer()`) or alias (`using PdJsonSerializer = PersistentData.Runtime.JsonSerializer;`).

## EncryptedJsonSerializer

`public sealed class EncryptedJsonSerializer : ISerializer`

| Member | Behaviour |
|---|---|
| `EncryptedJsonSerializer(string base64Key, string base64Iv)` | `Convert.FromBase64String` on both. Invalid Base64 → `FormatException`; `null` → `ArgumentNullException`. `""` is accepted here (empty array) and fails later. Sizes are not validated here. |
| `string Serialize<T>(T obj)` | `JsonConvert.SerializeObject` → AES (`Aes.Create()`: CBC, PKCS7) with the key/IV → Base64 string. Wrong key/IV size → `CryptographicException`. |
| `T Deserialize<T>(string encryptedJson)` | Base64 decode (`FormatException` for plain JSON) → AES decrypt (`CryptographicException`, usually "Padding is invalid and cannot be removed", for a different key/IV) → `JsonConvert.DeserializeObject<T>`. |

Key/IV rules:
- Key: Base64 of **16, 24 or 32 bytes** (AES-128/192/256). 16 bytes = 24 Base64 characters
  ending in `==`, 32 bytes = 44 characters ending in `=`.
- IV: Base64 of **exactly 16 bytes**.
- Generate both with `System.Security.Cryptography.Aes.Create()` (`aes.Key`, `aes.IV`) and
  `Convert.ToBase64String` — see `templates/EncryptionKeyGenerator.cs.txt`.
- The IV is fixed, so identical data always produces identical files, and the key is stored in a
  `Resources` asset inside the build. Treat it as tamper-deterrence, not as protection of secrets.

## SerializerType

```csharp
public enum SerializerType : int { Json = 0, EncryptedJson = 1 }
```

## PersistentDataConfig

`[CreateAssetMenu(fileName = "PersistentDataConfig", menuName = "PersistentData/PersistentDataConfig", order = 0)]`
`public sealed class PersistentDataConfig : ScriptableObject`

| Serialized field | Getter | Default |
|---|---|---|
| `serializerType` | `SerializerType SerializerType` | `SerializerType.Json` |
| `fileExtension` | `string FileExtension` | `"dat"` |
| `key` | `string Key` | `""` |
| `iv` | `string Iv` | `""` |

Getters only; no setters. Create it with the editor window (preferred) or
*Assets → Create → PersistentData → PersistentDataConfig*, and keep it at
`Assets/Resources/PersistentData/PersistentDataConfig.asset` for `Initialize()`.

## PersistentDataEditor (editor window)

Menu: *Tools → PersistentData → PersistentDataEditor* (`PersistentData.Editor.PersistentDataEditor`).
- On open/enable: loads `Assets/Resources/PersistentData/PersistentDataConfig.asset`, creating the
  folder and asset if missing (always at that path).
- Shows *Serializer Type* and *File Extension*; *Key* and *Iv* only when `EncryptedJson` is selected.
  Changes are saved to the asset immediately.
- *Initialize Persistent Data Service* → `PersistentDataServiceUtilities.Initialize()`.
- *Open Persistent Data Path* → `EditorUtility.RevealInFinder(Application.persistentDataPath)`.
- *Delete All Saved Data* → `PersistentDataServiceUtilities.DeleteAll()`; throws
  `NullReferenceException` unless the service was initialized (press *Initialize* first, or be in
  Play Mode after the game initialized it). It deletes files of the **currently initialized**
  extension.

## What Newtonsoft saves and restores

Default `JsonConvert` behaviour (verified with Newtonsoft.Json 13):

| Member | Saved | Restored |
|---|---|---|
| `public` field (also `readonly`) | yes | yes (`readonly` only through a matching constructor parameter) |
| `public` property with public setter | yes | yes |
| `public` getter-only / `private set` property | yes | **no** (unless `[JsonProperty]` or a matching constructor parameter) |
| `private`/`protected` field, `[SerializeField] private` | **no** | **no** (unless `[JsonProperty]`) |
| `[JsonIgnore]` member | no | no |

- Constructors: a class with a public parameterless constructor is created with it and its
  members are set afterwards; otherwise (and for structs with one public constructor) Newtonsoft
  calls the single public constructor, matching parameter names to JSON members
  (case-insensitive) — e.g.
  `public LevelPersistentData(int currentLevelIndex) => CurrentLevelIndex = currentLevelIndex;`.
- Members missing from the JSON keep their constructor/initializer values; unknown JSON members are
  ignored → adding fields is backward compatible, renaming loses the value.
- Collections: `List<T>`, arrays, `Dictionary<string, T>`, `Dictionary<TEnum, T>` (keys saved as
  enum names) work. Enums as values are saved as numbers — reordering an enum changes saved data.
- Fail: Unity structs with computed properties (`Vector2/3/4`, `Quaternion`, `Color`, `Bounds`, `Rect`)
  → `Self referencing loop detected for property 'normalized'` (or similar); `UnityEngine.Object`
  references; interface/abstract element types → `Could not create an instance of type ...`.
- Structs work like classes (CoreGameTemplate uses `struct *PersistentData` value objects). Remember
  a struct getter returns a copy: mutate the model's field, not `model.Data.Value`.
- IL2CPP with high *Managed Stripping Level*: types only created by Newtonsoft can lose their
  constructors (`Unable to find a constructor to use for type ...`). Add `[UnityEngine.Scripting.Preserve]`
  to the constructor/type or a `link.xml` entry.

## Exceptions and log messages

| Message (exact text from the source) | Type | When |
|---|---|---|
| `Persistent Data Service initialized` | `Debug.Log` | Every `PersistentDataService` construction / `Initialize(...)` |
| `File '{path}' saved` / `loaded` / `deleted` | `Debug.Log` | Each successful operation (`DeleteAll` logs once per file) |
| `[PersistentData] Config is null. Initialization aborted.` | `Debug.LogError` | `Initialize()` without config asset |
| `File '{path}' already exists and overwrite is false.` | `IOException` | `Save(..., overwrite: false)` on an existing file |
| `File '{path}' not found.` | `FileNotFoundException` | `Load` / `Delete` of a missing file |
| (none — static field is null) | `NullReferenceException` | Static `Save/Load/Delete/DeleteAll` before a successful `Initialize` |

`FileNotFoundException` derives from `IOException`: catch `FileNotFoundException` **before**
`IOException`.

## Lifecycle and initialization

```
app start ─► Initialize()  (root LifetimeScope.Configure / BeforeSceneLoad / bootstrap Awake)
   ─► models/repositories: defaults ─► Load (FileNotFound → Save defaults)
   … state changes ─► Save …
   ─► OnApplicationPause(true) / OnApplicationQuit ─► Save (if not saved on change)
```

- `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]` runs before any
  scene object's `Awake` — the simplest way to guarantee initialization without DI.
- Mobile: `OnApplicationQuit` is often not called when the OS kills the app — save on
  `OnApplicationPause(true)` / `OnApplicationFocus(false)` as well.

## Wiring: VContainer

Initialize in the root (application) scope before anything that loads is resolved, as
CoreGameTemplate does:

```csharp
public sealed class ApplicationScope : LifetimeScope
{
    protected override void Configure(IContainerBuilder builder)
    {
        PersistentDataServiceUtilities.Initialize();
        // ... register models that call PersistentDataServiceUtilities in LoadData/SaveData
    }
}
```

`Configure` runs during the scope's `Awake`, before the container builds and before child scopes
are created, so models resolved later can load immediately.

Instance-based alternative (testable, no static state):

```csharp
builder.RegisterInstance<IPersistentDataService>(
    new PersistentDataService(new PersistentData.Runtime.JsonSerializer(), "dat"));
```

and inject `IPersistentDataService` into repositories/models.

## Wiring: ModelViewMediatorController models

The ModelViewMediatorController package's `Model<TSettings>` has abstract `LoadData()`/`SaveData()`
and does not call them itself. The established pattern (CoreGameTemplate):

```csharp
public sealed class LevelModel : Model<LevelSettings>
{
    private LevelPersistentData _levelPersistentData;
    public LevelPersistentData LevelPersistentData => _levelPersistentData;

    public LevelModel(LevelSettings settings) : base(settings)
    {
        _levelPersistentData = new LevelPersistentData(0);   // defaults first
        try { LoadData(); }
        catch (FileNotFoundException) { SaveData(); }        // first run only
    }

    public override void LoadData() => _levelPersistentData =
        PersistentDataServiceUtilities.Load<LevelPersistentData>(nameof(_levelPersistentData));
    public override void SaveData() =>
        PersistentDataServiceUtilities.Save(nameof(_levelPersistentData), _levelPersistentData);
}
```

`nameof(_levelPersistentData)` makes the file name `_levelPersistentData.dat`; renaming the field
renames the file. Prefer a `const string` for new code. Existing projects catch `Exception`; that
also overwrites corrupted or wrong-key files with defaults — keep it only if that is intended.

## Extending without editing the package

Repository with `Exists` / `TryLoad` (project-side):

```csharp
public sealed class SaveRepository
{
    private readonly IPersistentDataService _service;
    private readonly string _fileExtension;

    public SaveRepository(IPersistentDataService service, string fileExtension)
    {
        _service = service;
        _fileExtension = fileExtension;
    }

    public bool Exists(string name) =>
        File.Exists(Path.Combine(Application.persistentDataPath, $"{name}.{_fileExtension}"));

    public bool TryLoad<T>(string name, out T data)
    {
        if (!Exists(name)) { data = default; return false; }
        data = _service.Load<T>(name);
        return true;
    }
}
```

Custom serializer (pretty-printed JSON with polymorphism):

```csharp
public sealed class PrettyJsonSerializer : ISerializer
{
    private static readonly JsonSerializerSettings Settings = new()
    {
        Formatting = Formatting.Indented,
        TypeNameHandling = TypeNameHandling.Auto
    };
    public string Serialize<T>(T obj) => JsonConvert.SerializeObject(obj, Settings);
    public T Deserialize<T>(string str) => JsonConvert.DeserializeObject<T>(str, Settings);
}
```

`TypeNameHandling.Auto` stores `$type` for interface/abstract members; only load files you
wrote yourself with it (type names from untrusted JSON are a security risk).

## Testing

- Prefer injecting `IPersistentDataService` and use an in-memory fake
  (`templates/InMemoryPersistentDataService.cs.txt`) — no disk, no Unity API, fast EditMode tests.
- Testing the real file service: `new PersistentDataService(new JsonSerializer(), "test")` writes to
  the real `persistentDataPath`; use a test-only extension and `DeleteAll()` in `[TearDown]`.
- Static facade: `PersistentDataServiceUtilities.Initialize(SerializerType.Json, "test", "", "")` in
  `[SetUp]`; this **replaces** the game's service for the rest of the editor session (re-initialize
  in the game's bootstrap, which happens anyway on the next Play).
- Test asmdef: `references` = `PersistentData.Runtime`, the project's runtime asmdef,
  `UnityEngine.TestRunner`, `UnityEditor.TestRunner`; `overrideReferences: true` with
  `precompiledReferences` = `nunit.framework.dll` (+ `Newtonsoft.Json.dll` when tests use it);
  `defineConstraints: ["UNITY_INCLUDE_TESTS"]`.
