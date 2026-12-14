# PersistentData
PersistentData is a flexible and extendable data persistence system designed for Unity applications. It provides a simple API for saving, loading, and deleting data using various serialization strategies, including encrypted and unencrypted JSON.

## Features
PersistentData offers a modular and secure data persistence solution:
* Save / Load / Delete / DeleteAll: Save and retrieve any serializable object type or delete them individually or all at once.
* Serializer Selection: Choose between default JSON and AES-encrypted JSON serializers.
* Custom Key & IV Support: For encrypted serialization, specify your own key and IV values to secure data.
* Editor Utility Tools: Manage saved data through an intuitive Editor window. This includes:
  * Opening the save file location.
  * Clearing all saved data.
  * Changing serializer settings via a `ScriptableObject` config.
  * Automatically creating and updating the config asset at `Assets/Resources/PersistentData/PersistentDataConfig.asset`.
* Static Utility Access: Use `PersistentDataServiceUtilities` to perform all operations statically. Call one of its `Initialize` overloads once at startup:
  * `Initialize()` loads the `PersistentDataConfig` asset from `Resources/PersistentData`.
  * `Initialize(serializerType, fileExtension, key, iv)` takes the serializer type, file extension, and (if needed) encryption Key & IV directly.
* AI Agent Skill: A Claude skill (`Skills~/unity-persistent-data`) that teaches AI coding assistants how to save and load data with the package (see [Using with AI assistants](#using-with-ai-assistants-claude-skill)).

## Getting Started
Install via UPM with git URL

`https://github.com/Emre-Emiroglu/PersistentData.git`

To install a specific version, append its tag, e.g. `https://github.com/Emre-Emiroglu/PersistentData.git#PersistentData-1.1.0`.

Clone the repository
```bash
git clone https://github.com/Emre-Emiroglu/PersistentData.git
```
This project is developed using Unity version 6000.2.6f2.

## Usage
* Initializing (once, before the first save/load, e.g. in your bootstrap or root scope):
    ```csharp
    PersistentDataServiceUtilities.Initialize(); // uses Resources/PersistentData/PersistentDataConfig
    // or
    PersistentDataServiceUtilities.Initialize(SerializerType.Json, "dat", "", "");
    ```
* Saving Data:
    ```csharp
    MyData data = new MyData();
    PersistentDataServiceUtilities.Save("saveKey", data);
    ```
* Loading Data:
    ```csharp
    MyData loaded = PersistentDataServiceUtilities.Load<MyData>("saveKey");
    ```
* Deleting Data:
    ```csharp
    PersistentDataServiceUtilities.Delete("saveKey");
    ```
* Deleting All Data:
    ```csharp
    PersistentDataServiceUtilities.DeleteAll();
    ```
* Each name is stored as `{Application.persistentDataPath}/{name}.{fileExtension}`.
* Changing Serializer Type (Editor Only):
  * Open the Editor window: `Tools > PersistentData > PersistentDataEditor`.
  * Select the serializer type: `Json` or `EncryptedJson`.
  * For `EncryptedJson`, input your custom AES Key and IV in Base64.
  * All settings are saved into a ScriptableObject located at: `Assets/Resources/PersistentData/PersistentDataConfig.asset`.
  * This file is auto-created if missing.

* Error Handling:
  * Calling `Save`/`Load`/`Delete`/`DeleteAll` before `Initialize` throws a `NullReferenceException`.
  * If deserialization fails due to incompatible types or corrupted data, an exception is thrown.
  * Loading or deleting a nonexistent key throws a `FileNotFoundException`; no default value is returned.
  * Saving with `overwrite: false` to an existing key throws an `IOException`.
  * The encrypted serializer requires a Base64 Key that decodes to 16, 24 or 32 bytes (AES-128/192/256) and a Base64 IV that decodes to exactly 16 bytes (e.g. a 24-character Base64 string for 16 bytes).

## Dependencies
* Newtonsoft JSON

## Using with AI assistants (Claude Skill)
The package ships an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) in
`Skills~/unity-persistent-data/` that teaches AI coding assistants (Claude Code, Claude.ai, etc.) how to initialize
the service, design save data that round-trips through Newtonsoft JSON, load with a first-run fallback, use encryption
and troubleshoot common problems.
(The `~` suffix makes Unity ignore the folder, so it adds nothing to your project build.)

The skill contains:
- `SKILL.md` – rules, workflow, quick reference and troubleshooting
- `references/api.md` – every type and member, file layout, what Newtonsoft saves and restores, exceptions and log messages, initialization and wiring
- `references/examples.md` – complete examples (player progress, VContainer scope, MVC model with currencies, audio settings, save slots, encryption, inventory with versioning, autosave on pause/quit, custom serializer, tests)
- `templates/` – starting points for save data, a persistent model, a repository, a bootstrap, a key/IV generator and an in-memory test service

**Claude Code** – copy the folder into your Unity project's skills directory:

```bash
mkdir -p .claude/skills && cp -r Packages/com.emreemiroglu.persistentdata/Skills~/unity-persistent-data .claude/skills/
```

If the package was installed via git URL, it lives in `Library/PackageCache/com.emreemiroglu.persistentdata@<hash>/` instead;
or clone this repository and copy the folder from there. Use `~/.claude/skills/` to make it available in all projects.

> **Installed from a `.unitypackage`?** The skill is not included there: Unity does not import or export folders ending
> with `~`. Copy `Skills~/unity-persistent-data` from this repository instead.

**Claude.ai / Claude Desktop** – zip the `unity-persistent-data` folder and upload it under *Settings → Capabilities → Skills*.

Then just ask, e.g. *"Save the player's level and coins"*, *"Add three save slots"*, *"Encrypt the save files"*
or *"Why does Load throw FileNotFoundException on the first run?"*.

## Roadmap
Planned features for upcoming versions are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments
Special thanks to the Unity community for their invaluable resources and tools.

For more information, visit the GitHub repository.
