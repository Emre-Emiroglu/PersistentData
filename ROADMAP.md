# PersistentData Roadmap

Planned work after **1.1.0**. Items are grouped by target version; minor versions (1.x) stay
backward compatible, breaking changes wait for 2.0. Order inside a group is the suggested priority.

## 1.2.0 — Safer API

- `Exists(name)` and `TryLoad<T>(name, out T data)` on `IPersistentDataService` and `PersistentDataServiceUtilities`, so a first run doesn't need `try/catch (FileNotFoundException)`.
- `PersistentDataServiceUtilities.IsInitialized` and a clear `InvalidOperationException` ("call Initialize first") instead of a `NullReferenceException` when the facade is used before `Initialize`.
- Editor window: *Delete All Saved Data* initializes from the config first instead of throwing when the service isn't initialized.
- Validate key/IV sizes when the encrypted serializer is created (clear message instead of a `CryptographicException` on the first save).

## 1.3.0 — Robust files

- Atomic writes (write to a temporary file, then replace) with an optional backup of the previous file, so a crash during `Save` can't corrupt a save.
- Create missing sub-folders for names like `slots/1`.
- Option to turn off the per-operation `Debug.Log` messages (log level in the config).
- Async `SaveAsync` / `LoadAsync` for large files.

## 1.4.0 — Serialization and security

- Configurable `JsonSerializerSettings` (formatting, converters for Unity types such as `Vector3`, `Quaternion` and `Color`).
- Random IV per file stored with the ciphertext, while still reading files written with the fixed IV.
- *Generate Key & IV* button in the editor window.

## 2.0.0 — Breaking changes (only when needed)

- `DeleteAll` only deletes files written by the service (dedicated sub-folder), not every file with the same extension in `persistentDataPath`.
- Make the `Log*` / `Throw*` helpers of `PersistentDataServiceUtilities` internal.

## Ongoing

- Keep the AI agent skill (`Skills~/unity-persistent-data`) in sync with every API change.
- Add evaluation prompts for the skill (first-run save, save slots, encryption setup, MVC model persistence, debugging a `FileNotFoundException`) and check them on each release.
- Tests that don't write into the real `persistentDataPath`, and continuous integration running Edit/Play Mode tests (e.g. GameCI).
