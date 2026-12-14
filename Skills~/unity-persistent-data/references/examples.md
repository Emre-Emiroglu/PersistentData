# PersistentData examples

Complete, copy-ready examples (package 1.1.0+). Each one lists the **editor steps** that cannot
be done from code — always pass these on to the user. All examples assume
`using PersistentData.Runtime;` and that the project's asmdef (if any) references `PersistentData.Runtime`.

## Contents
- [1. Player progress without DI](#1-player-progress-without-di)
- [2. Initializing in a VContainer application scope](#2-initializing-in-a-vcontainer-application-scope)
- [3. ModelViewMediatorController model: currencies](#3-modelviewmediatorcontroller-model-currencies)
- [4. Audio settings in their own file type](#4-audio-settings-in-their-own-file-type)
- [5. Save slots](#5-save-slots)
- [6. Encrypted saves](#6-encrypted-saves)
- [7. Inventory with versioning and migration](#7-inventory-with-versioning-and-migration)
- [8. Autosave on pause and quit](#8-autosave-on-pause-and-quit)
- [9. Custom serializer](#9-custom-serializer)
- [10. Tests](#10-tests)

## 1. Player progress without DI

Editor steps:
1. *Tools → PersistentData → PersistentDataEditor* → this creates
   `Assets/Resources/PersistentData/PersistentDataConfig.asset`. Keep *Serializer Type* = `Json`,
   *File Extension* = `dat`.
2. Add `LevelProgress` to any object in the first scene (not required for initialization —
   `PersistentDataBootstrap` runs by itself).

```csharp
// PersistentDataBootstrap.cs
using PersistentData.Runtime;
using UnityEngine;

public static class PersistentDataBootstrap
{
    #region Core
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    private static void Initialize() => PersistentDataServiceUtilities.Initialize();
    #endregion
}
```

```csharp
// PlayerProgressData.cs
public sealed class PlayerProgressData
{
    #region Fields
    public int CurrentLevelIndex;
    public int HighestLevelIndex;
    public int TotalStars;
    #endregion
}
```

```csharp
// LevelProgress.cs
using System.IO;
using PersistentData.Runtime;
using UnityEngine;

public sealed class LevelProgress : MonoBehaviour
{
    #region Constants
    private const string SaveName = "PlayerProgress";
    #endregion

    #region Fields
    private PlayerProgressData _data;
    #endregion

    #region Getters
    public int CurrentLevelIndex => _data.CurrentLevelIndex;
    public int TotalStars => _data.TotalStars;
    #endregion

    #region Core
    private void Awake()
    {
        _data = new PlayerProgressData();

        try
        {
            _data = PersistentDataServiceUtilities.Load<PlayerProgressData>(SaveName);
        }
        catch (FileNotFoundException)
        {
            PersistentDataServiceUtilities.Save(SaveName, _data); // first run
        }
    }
    #endregion

    #region Executes
    public void CompleteLevel(int stars)
    {
        _data.TotalStars += stars;
        _data.CurrentLevelIndex++;
        _data.HighestLevelIndex = Mathf.Max(_data.HighestLevelIndex, _data.CurrentLevelIndex);

        PersistentDataServiceUtilities.Save(SaveName, _data);
    }
    public void ResetProgress()
    {
        _data = new PlayerProgressData();

        PersistentDataServiceUtilities.Save(SaveName, _data);
    }
    #endregion
}
```

The file ends up at `{Application.persistentDataPath}/PlayerProgress.dat`.

## 2. Initializing in a VContainer application scope

The root scope initializes the static facade before any model is resolved (CoreGameTemplate
pattern). Models registered here or in child scopes can then load in their constructors.

Editor steps:
1. Create the config asset (example 1, step 1).
2. Put `ApplicationScope` on a root object in the bootstrap scene (VContainer: mark it as the
   root scope in *VContainerSettings* or make it the parent of scene scopes) and assign
   `currencySettings` (example 3).

```csharp
// ApplicationScope.cs
using PersistentData.Runtime;
using UnityEngine;
using VContainer;
using VContainer.Unity;

public sealed class ApplicationScope : LifetimeScope
{
    #region Fields
    [Header("Application Scope Fields")]
    [SerializeField] private CurrencySettings currencySettings;
    #endregion

    #region Bindings
    protected override void Configure(IContainerBuilder builder)
    {
        ServiceBindings();
        ModelBindings(builder);
    }
    private static void ServiceBindings() => PersistentDataServiceUtilities.Initialize();
    private void ModelBindings(IContainerBuilder builder)
    {
        builder.RegisterInstance(currencySettings).AsSelf();
        builder.Register<CurrencyModel>(Lifetime.Singleton).AsSelf();
    }
    #endregion
}
```

Instance-based variant (no static state; inject `IPersistentDataService` into repositories, see
example 7):

```csharp
// SaveScope.cs
using PersistentData.Runtime;
using VContainer;
using VContainer.Unity;

public sealed class SaveScope : LifetimeScope
{
    #region Bindings
    protected override void Configure(IContainerBuilder builder)
    {
        builder.RegisterInstance<IPersistentDataService>(
            new PersistentDataService(new JsonSerializer(), "sav"));
        builder.Register<InventoryRepository>(Lifetime.Singleton).AsSelf();
    }
    #endregion
}
```

## 3. ModelViewMediatorController model: currencies

A `Model<TSettings>` (ModelViewMediatorController package) that persists a value object, as in
CoreGameTemplate's `CurrencyModel`, with a stricter first-run fallback.

Editor steps:
1. *Assets → Create → Game → Currency Settings* → fill the default values.
2. Register settings and model in the scope (example 2) — after `PersistentDataServiceUtilities.Initialize()`.

```csharp
// CurrencyTypes.cs
public enum CurrencyTypes
{
    Coin = 0,
    Gem = 1
}
```

```csharp
// CurrencyPersistentData.cs
using System.Collections.Generic;

public struct CurrencyPersistentData
{
    #region Fields
    public readonly Dictionary<CurrencyTypes, int> CurrencyValues;
    #endregion

    #region Constructor
    // Newtonsoft restores the readonly field through this constructor (parameter name matches).
    public CurrencyPersistentData(Dictionary<CurrencyTypes, int> currencyValues) => CurrencyValues = currencyValues;
    #endregion
}
```

```csharp
// CurrencySettings.cs
using UnityEngine;

[CreateAssetMenu(fileName = "CurrencySettings", menuName = "Game/Currency Settings")]
public sealed class CurrencySettings : ScriptableObject
{
    #region Fields
    [Header("Currency Settings Fields")]
    [SerializeField, Min(0)] private int defaultCoins = 100;
    [SerializeField, Min(0)] private int defaultGems;
    #endregion

    #region Getters
    public int DefaultCoins => defaultCoins;
    public int DefaultGems => defaultGems;
    #endregion
}
```

```csharp
// CurrencyModel.cs
using System;
using System.Collections.Generic;
using System.IO;
using ModelViewMediatorController.Runtime;
using PersistentData.Runtime;
using UnityEngine;

public sealed class CurrencyModel : Model<CurrencySettings>
{
    #region Constants
    private const string SaveName = "Currency";
    #endregion

    #region Fields
    private CurrencyPersistentData _currencyPersistentData;
    #endregion

    #region Getters
    public int Get(CurrencyTypes currencyType) =>
        _currencyPersistentData.CurrencyValues.TryGetValue(currencyType, out int value) ? value : 0;
    #endregion

    #region Constructor
    public CurrencyModel(CurrencySettings settings) : base(settings)
    {
        _currencyPersistentData = new CurrencyPersistentData(new Dictionary<CurrencyTypes, int>
        {
            { CurrencyTypes.Coin, settings.DefaultCoins },
            { CurrencyTypes.Gem, settings.DefaultGems }
        });

        try
        {
            LoadData();
        }
        catch (FileNotFoundException)
        {
            SaveData();
        }
        catch (Exception exception)
        {
            Debug.LogError($"[CurrencyModel] Save file could not be read, using defaults: {exception.Message}");
        }
    }
    #endregion

    #region Executes
    public void Add(CurrencyTypes currencyType, int amount)
    {
        _currencyPersistentData.CurrencyValues[currencyType] = Get(currencyType) + amount;

        SaveData();
    }
    public bool TrySpend(CurrencyTypes currencyType, int amount)
    {
        if (Get(currencyType) < amount)
            return false;

        _currencyPersistentData.CurrencyValues[currencyType] = Get(currencyType) - amount;

        SaveData();

        return true;
    }
    public override void LoadData() =>
        _currencyPersistentData = PersistentDataServiceUtilities.Load<CurrencyPersistentData>(SaveName);
    public override void SaveData() => PersistentDataServiceUtilities.Save(SaveName, _currencyPersistentData);
    #endregion
}
```

Saved file (`Currency.dat`): `{"CurrencyValues":{"Coin":100,"Gem":0}}`.

## 4. Audio settings in their own file type

A second `PersistentDataService` instance with its own extension keeps options apart from
progress: resetting progress with `DeleteAll()` on the `"dat"` service leaves `"cfg"` files alone.

Editor steps:
1. Add `AudioSettingsService` to a bootstrap object and assign the `AudioSource` used for music.

```csharp
// AudioSettingsData.cs
public sealed class AudioSettingsData
{
    #region Fields
    public float MusicVolume = 0.8f;
    public float SfxVolume = 1f;
    public bool IsHapticMuted;
    #endregion
}
```

```csharp
// AudioSettingsService.cs
using System.IO;
using PersistentData.Runtime;
using UnityEngine;

public sealed class AudioSettingsService : MonoBehaviour
{
    #region Constants
    private const string SaveName = "AudioSettings";
    private const string FileExtension = "cfg";
    #endregion

    #region Fields
    [Header("Audio Settings Service Fields")]
    [SerializeField] private AudioSource musicSource;
    private IPersistentDataService _persistentDataService;
    private AudioSettingsData _data;
    #endregion

    #region Getters
    public float MusicVolume => _data.MusicVolume;
    public float SfxVolume => _data.SfxVolume;
    public bool IsHapticMuted => _data.IsHapticMuted;
    #endregion

    #region Core
    private void Awake()
    {
        _persistentDataService = new PersistentDataService(new JsonSerializer(), FileExtension);
        _data = new AudioSettingsData();

        try
        {
            _data = _persistentDataService.Load<AudioSettingsData>(SaveName);
        }
        catch (FileNotFoundException)
        {
            Save();
        }

        Apply();
    }
    #endregion

    #region Executes
    public void SetMusicVolume(float volume)
    {
        _data.MusicVolume = Mathf.Clamp01(volume);

        Apply();
        Save();
    }
    public void SetSfxVolume(float volume)
    {
        _data.SfxVolume = Mathf.Clamp01(volume);

        Save();
    }
    public void SetHapticMuted(bool isMuted)
    {
        _data.IsHapticMuted = isMuted;

        Save();
    }
    private void Apply() => musicSource.volume = _data.MusicVolume;
    private void Save() => _persistentDataService.Save(SaveName, _data);
    #endregion
}
```

Call `SetMusicVolume` from a slider's `onValueChanged` only if saving on every drag step is
acceptable; otherwise save on `PointerUp` or when the options panel closes.

## 5. Save slots

Flat file names (`slot_0`, `slot_1`, …) — no sub-folders, so `DeleteAll` and `File.Exists` work
directly. `Exists` is project code (the package has none).

```csharp
// SlotData.cs
using System;

public sealed class SlotData
{
    #region Fields
    public string PlayerName = "Hero";
    public int Level = 1;
    public float PlayTimeSeconds;
    public long LastSavedUtcTicks;
    #endregion

    #region Getters
    public DateTime LastSavedUtc => new(LastSavedUtcTicks, DateTimeKind.Utc);
    #endregion
}
```

```csharp
// SaveSlotService.cs
using System;
using System.IO;
using PersistentData.Runtime;
using UnityEngine;

public sealed class SaveSlotService
{
    #region Constants
    private const string SlotPrefix = "slot_";
    #endregion

    #region ReadonlyFields
    private readonly IPersistentDataService _persistentDataService;
    private readonly string _fileExtension;
    private readonly int _slotCount;
    #endregion

    #region Getters
    public int SlotCount => _slotCount;
    private static string GetSaveName(int slotIndex) => $"{SlotPrefix}{slotIndex}";
    #endregion

    #region Constructor
    public SaveSlotService(IPersistentDataService persistentDataService, string fileExtension, int slotCount)
    {
        _persistentDataService = persistentDataService;
        _fileExtension = fileExtension;
        _slotCount = slotCount;
    }
    #endregion

    #region Executes
    public bool Exists(int slotIndex) => File.Exists(Path.Combine(Application.persistentDataPath,
        $"{GetSaveName(slotIndex)}.{_fileExtension}"));
    public bool TryLoad(int slotIndex, out SlotData data)
    {
        data = null;

        if (!Exists(slotIndex))
            return false;

        try
        {
            data = _persistentDataService.Load<SlotData>(GetSaveName(slotIndex));

            return true;
        }
        catch (Exception exception)
        {
            Debug.LogError($"[SaveSlotService] Slot {slotIndex} is unreadable: {exception.Message}");

            return false;
        }
    }
    public void Save(int slotIndex, SlotData data)
    {
        data.LastSavedUtcTicks = DateTime.UtcNow.Ticks;

        _persistentDataService.Save(GetSaveName(slotIndex), data);
    }
    public void Delete(int slotIndex)
    {
        if (Exists(slotIndex))
            _persistentDataService.Delete(GetSaveName(slotIndex));
    }
    #endregion
}
```

Usage: `new SaveSlotService(new PersistentDataService(new JsonSerializer(), "sav"), "sav", 3)` — keep
the extension passed to both in one constant.

## 6. Encrypted saves

Editor steps:
1. Add `EncryptionKeyGenerator` (below) to an `Editor` folder, run
   *Tools → MyGame → Generate PersistentData Key And IV*.
2. *Tools → PersistentData → PersistentDataEditor* → *Serializer Type* = `EncryptedJson`, paste
   **Key** and **Iv** from the console/clipboard.
3. Delete old plain-JSON saves (*Initialize Persistent Data Service*, then *Delete All Saved Data*):
   they can't be read by the encrypted serializer (`FormatException`).

```csharp
// Editor/EncryptionKeyGenerator.cs
using System;
using System.Security.Cryptography;
using UnityEditor;
using UnityEngine;

public static class EncryptionKeyGenerator
{
    #region Constants
    private const string MenuItem = "Tools/MyGame/Generate PersistentData Key And IV";
    #endregion

    #region Core
    [MenuItem(MenuItem)]
    private static void Generate()
    {
        using Aes aes = Aes.Create();

        aes.KeySize = 256;
        aes.GenerateKey();
        aes.GenerateIV();

        string key = Convert.ToBase64String(aes.Key);
        string iv = Convert.ToBase64String(aes.IV);

        EditorGUIUtility.systemCopyBuffer = $"Key: {key}\nIv: {iv}";

        Debug.Log($"[PersistentData] Key: {key}  Iv: {iv}  (copied to clipboard)");
    }
    #endregion
}
```

Initializing in code instead of the config (e.g. keys from a build-time generated class):

```csharp
// EncryptedPersistentDataBootstrap.cs
using PersistentData.Runtime;
using UnityEngine;

public static class EncryptedPersistentDataBootstrap
{
    #region Constants
    private const string FileExtension = "sav";
    private const string Key = "aRE+QE3vBnlIfxIFttfUi/Ny2zOebEUJG7SLmzF5x94="; // 32 bytes (AES-256)
    private const string Iv = "AAECAwQFBgcICQoLDA0ODw==";                         // 16 bytes
    #endregion

    #region Core
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    private static void Initialize() =>
        PersistentDataServiceUtilities.Initialize(SerializerType.EncryptedJson, FileExtension, Key, Iv);
    #endregion
}
```

The key is inside the build either way. Never reuse it for anything that must stay secret.

## 7. Inventory with versioning and migration

Version 1 stored item ids as a `List<string>`; version 2 stores stacks. Old saves keep their
`Items` list, the new `Stacks` list starts empty, and `Migrate` converts them once.

```csharp
// InventoryData.cs
using System.Collections.Generic;

public sealed class InventoryData
{
    #region Constants
    public const int CurrentVersion = 2;
    #endregion

    #region Fields
    public int Version = CurrentVersion;
    public List<string> Items = new();            // v1, kept only for migration
    public List<ItemStack> Stacks = new();        // v2
    public int SelectedSlot;
    #endregion
}

public sealed class ItemStack
{
    #region Fields
    public string ItemId;
    public int Count;
    #endregion

    #region Constructor
    public ItemStack(string itemId, int count)
    {
        ItemId = itemId;
        Count = count;
    }
    #endregion
}
```

```csharp
// InventoryRepository.cs
using System;
using System.IO;
using PersistentData.Runtime;
using UnityEngine;

public sealed class InventoryRepository
{
    #region Constants
    private const string SaveName = "Inventory";
    #endregion

    #region ReadonlyFields
    private readonly IPersistentDataService _persistentDataService;
    #endregion

    #region Fields
    private InventoryData _data;
    #endregion

    #region Getters
    public InventoryData Data => _data;
    #endregion

    #region Constructor
    public InventoryRepository(IPersistentDataService persistentDataService)
    {
        _persistentDataService = persistentDataService;

        Load();
    }
    #endregion

    #region Executes
    public void AddItem(string itemId, int count = 1)
    {
        ItemStack stack = _data.Stacks.Find(s => s.ItemId == itemId);

        if (stack == null)
            _data.Stacks.Add(new ItemStack(itemId, count));
        else
            stack.Count += count;

        Save();
    }
    public bool TryRemoveItem(string itemId, int count = 1)
    {
        ItemStack stack = _data.Stacks.Find(s => s.ItemId == itemId);

        if (stack == null || stack.Count < count)
            return false;

        stack.Count -= count;

        if (stack.Count == 0)
            _data.Stacks.Remove(stack);

        Save();

        return true;
    }
    public void Save() => _persistentDataService.Save(SaveName, _data);
    private void Load()
    {
        try
        {
            _data = _persistentDataService.Load<InventoryData>(SaveName);
        }
        catch (FileNotFoundException)
        {
            _data = new InventoryData();

            Save();

            return;
        }
        catch (Exception exception)
        {
            Debug.LogError($"[InventoryRepository] Inventory could not be loaded: {exception.Message}");

            _data = new InventoryData();

            return; // don't overwrite the unreadable file
        }

        Migrate();
    }
    private void Migrate()
    {
        // Files written by v1 have no "Version" member, so the field initializer (2) is kept:
        // detect them by their content instead of trusting Version alone.
        bool hasLegacyItems = _data.Items.Count > 0;

        if (!hasLegacyItems && _data.Version >= InventoryData.CurrentVersion)
            return;

        foreach (string itemId in _data.Items)
            AddStack(itemId);

        _data.Items.Clear();

        _data.Version = InventoryData.CurrentVersion;

        Save();
    }
    private void AddStack(string itemId)
    {
        ItemStack stack = _data.Stacks.Find(s => s.ItemId == itemId);

        if (stack == null)
            _data.Stacks.Add(new ItemStack(itemId, 1));
        else
            stack.Count++;
    }
    #endregion
}
```

Lesson: add `Version` from the **first** release (default it to 1 in v1). A field that is missing in
the file keeps its initializer value, so a later-added `Version = 2` initializer can't tell old files
apart — that's why this migration also checks the content.

## 8. Autosave on pause and quit

Saving on every change is simplest; when changes are frequent (play time, positions), mark the
data dirty and flush at safe moments.

```csharp
// AutoSaver.cs
using PersistentData.Runtime;
using UnityEngine;

public sealed class AutoSaver : MonoBehaviour
{
    #region Constants
    private const string SaveName = "Session";
    #endregion

    #region Fields
    [Header("Auto Saver Fields")]
    [SerializeField, Min(5f)] private float autosaveInterval = 30f;
    private SessionData _data = new();
    private bool _isDirty;
    private float _timer;
    #endregion

    #region Core
    private void Update()
    {
        _data.PlayTimeSeconds += Time.unscaledDeltaTime;
        _isDirty = true;

        _timer += Time.unscaledDeltaTime;

        if (_timer < autosaveInterval)
            return;

        _timer = 0f;

        Flush();
    }
    private void OnApplicationPause(bool pauseStatus)
    {
        if (pauseStatus)
            Flush(); // mobile: the OS may kill the app without OnApplicationQuit
    }
    private void OnApplicationQuit() => Flush();
    #endregion

    #region Executes
    public void SetLastPosition(Vector3 position)
    {
        // Vector3 can't be saved by Newtonsoft (self referencing loop) → store floats.
        _data.LastX = position.x;
        _data.LastY = position.y;
        _data.LastZ = position.z;
        _isDirty = true;
    }
    private void Flush()
    {
        if (!_isDirty)
            return;

        PersistentDataServiceUtilities.Save(SaveName, _data);

        _isDirty = false;
    }
    #endregion
}

public sealed class SessionData
{
    #region Fields
    public float PlayTimeSeconds;
    public float LastX;
    public float LastY;
    public float LastZ;
    #endregion
}
```

## 9. Custom serializer

Pretty-printed JSON (readable while developing) with polymorphic quests. The static facade only
creates the built-in serializers, so use a `PersistentDataService` instance.

```csharp
// PrettyJsonSerializer.cs
using Newtonsoft.Json;
using PersistentData.Runtime;

public sealed class PrettyJsonSerializer : ISerializer
{
    #region ReadonlyFields
    private static readonly JsonSerializerSettings Settings = new()
    {
        Formatting = Formatting.Indented,
        TypeNameHandling = TypeNameHandling.Auto
    };
    #endregion

    #region Executes
    public string Serialize<T>(T obj) => JsonConvert.SerializeObject(obj, Settings);
    public T Deserialize<T>(string str) => JsonConvert.DeserializeObject<T>(str, Settings);
    #endregion
}
```

```csharp
// QuestLog.cs
using System.Collections.Generic;
using PersistentData.Runtime;

public interface IQuest
{
    string Id { get; }
    bool IsCompleted { get; }
}

public sealed class KillQuest : IQuest
{
    public string Id { get; set; }
    public int Required { get; set; }
    public int Killed { get; set; }
    public bool IsCompleted => Killed >= Required;
}

public sealed class CollectQuest : IQuest
{
    public string Id { get; set; }
    public string ItemId { get; set; }
    public bool IsCollected { get; set; }
    public bool IsCompleted => IsCollected;
}

public sealed class QuestLogData
{
    public List<IQuest> Quests = new();
}

public sealed class QuestLog
{
    #region Constants
    private const string SaveName = "QuestLog";
    #endregion

    #region ReadonlyFields
    private readonly IPersistentDataService _persistentDataService =
        new PersistentDataService(new PrettyJsonSerializer(), "quest");
    #endregion

    #region Executes
    public void Save(QuestLogData data) => _persistentDataService.Save(SaveName, data);
    public QuestLogData Load() => _persistentDataService.Load<QuestLogData>(SaveName);
    #endregion
}
```

`new QuestLog()` must run on the main thread (not in a `MonoBehaviour` field initializer), because
`PersistentDataService` reads `Application.persistentDataPath` in its constructor. Without
`TypeNameHandling.Auto`, loading `List<IQuest>` throws
`Could not create an instance of type IQuest`.

If a file needs both `using Newtonsoft.Json;` and the package's `JsonSerializer`, write
`PersistentData.Runtime.JsonSerializer` (CS0104 otherwise).

## 10. Tests

EditMode tests for `InventoryRepository` (example 7) with an in-memory fake — no files, no
static state.

```csharp
// InMemoryPersistentDataService.cs (test assembly)
using System.Collections.Generic;
using System.IO;
using PersistentData.Runtime;

public sealed class InMemoryPersistentDataService : IPersistentDataService
{
    #region ReadonlyFields
    private readonly ISerializer _serializer = new JsonSerializer();
    private readonly Dictionary<string, string> _files = new();
    #endregion

    #region Getters
    public IReadOnlyDictionary<string, string> Files => _files;
    #endregion

    #region Executes
    public void Save<T>(string name, T data, bool overwrite = true)
    {
        if (!overwrite && _files.ContainsKey(name))
            throw new IOException($"File '{name}' already exists and overwrite is false.");

        _files[name] = _serializer.Serialize(data);
    }
    public T Load<T>(string name) => _files.TryGetValue(name, out string content)
        ? _serializer.Deserialize<T>(content)
        : throw new FileNotFoundException($"File '{name}' not found.");
    public void Delete(string name)
    {
        if (!_files.Remove(name))
            throw new FileNotFoundException($"File '{name}' not found.");
    }
    public void DeleteAll() => _files.Clear();
    #endregion
}
```

```csharp
// InventoryRepositoryTests.cs
using NUnit.Framework;

public sealed class InventoryRepositoryTests
{
    private InMemoryPersistentDataService _service;

    [SetUp]
    public void SetUp() => _service = new InMemoryPersistentDataService();

    [Test]
    public void First_Run_Saves_Defaults()
    {
        InventoryRepository repository = new(_service);

        Assert.IsTrue(_service.Files.ContainsKey("Inventory"));
        Assert.AreEqual(InventoryData.CurrentVersion, repository.Data.Version);
        Assert.IsEmpty(repository.Data.Stacks);
    }

    [Test]
    public void Added_Items_Survive_A_Reload()
    {
        new InventoryRepository(_service).AddItem("potion", 3);

        InventoryRepository reloaded = new(_service);

        Assert.AreEqual(3, reloaded.Data.Stacks.Find(s => s.ItemId == "potion").Count);
    }

    [Test]
    public void Version1_File_Is_Migrated_To_Stacks()
    {
        _service.Save("Inventory", new { Items = new[] { "sword", "potion", "potion" } });

        InventoryRepository repository = new(_service);

        Assert.AreEqual(2, repository.Data.Stacks.Find(s => s.ItemId == "potion").Count);
        Assert.IsEmpty(repository.Data.Items);
    }
}
```

Testing the real files through the static facade (PlayMode or EditMode), as the package's own
tests do — use a test-only extension so `DeleteAll` can't touch real saves:

```csharp
// PersistentDataFacadeTests.cs
using System.IO;
using NUnit.Framework;
using PersistentData.Runtime;

public sealed class PersistentDataFacadeTests
{
    private const string TestFileExtension = "test";
    private const string Key = "bW9ja0tleUhlcmUxMjM0NQ=="; // 16 bytes
    private const string Iv = "bW9ja0lWMTIzNDU2Nzg5MA==";  // 16 bytes

    [SetUp]
    public void SetUp() => PersistentDataServiceUtilities.Initialize(SerializerType.Json, TestFileExtension, "", "");

    [TearDown]
    public void TearDown() => PersistentDataServiceUtilities.DeleteAll();

    [Test]
    public void Missing_File_Throws_FileNotFoundException() =>
        Assert.Throws<FileNotFoundException>(() => PersistentDataServiceUtilities.Load<PlayerProgressData>("missing"));

    [Test]
    public void Overwrite_False_Throws_IOException()
    {
        PersistentDataServiceUtilities.Save("progress", new PlayerProgressData());

        Assert.Throws<IOException>(() =>
            PersistentDataServiceUtilities.Save("progress", new PlayerProgressData(), false));
    }

    [Test]
    public void Encrypted_Round_Trip_Works()
    {
        PersistentDataServiceUtilities.Initialize(SerializerType.EncryptedJson, TestFileExtension, Key, Iv);
        PersistentDataServiceUtilities.Save("progress", new PlayerProgressData { TotalStars = 7 });

        Assert.AreEqual(7, PersistentDataServiceUtilities.Load<PlayerProgressData>("progress").TotalStars);
    }
}
```

Test asmdef: reference `PersistentData.Runtime` and the project's runtime asmdef; see
`api.md#testing`.
