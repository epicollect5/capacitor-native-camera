# Epicollect5 Native Camera

Fork of [ionic-team/capacitor-camera](https://github.com/ionic-team/capacitor-camera)
maintained by the [Epicollect5](https://github.com/epicollect5) team and used by the
Epicollect5 mobile app.

Upstream documentation: https://capacitorjs.com/docs/apis/camera

## Why this fork

The Epicollect5 app uses `Camera.getPhoto()` for the system camera and the photo
gallery. Upstream has deprecated `getPhoto()` in favour of `takePhoto()` /
`chooseFromGallery()`, but `getPhoto()` is the path our app relies on, so we keep it
and maintain it here. Upstream plans to remove the legacy flows eventually; until
then we take their fixes and own this code afterwards.

## Naming

- Repository: `capacitor-native-camera`
- npm package: `@epicollect5/capacitor-native-camera` (not published to npm;
  consumed from this repository by tag)
- Native plugin name: `Camera`, unchanged from upstream, so `Camera.getPhoto()`
  stays the same in JS

Installed from this repository by tag:

```json
"@epicollect5/capacitor-native-camera": "github:epicollect5/capacitor-native-camera#v9.0.1-ec5.4"
```

## Changes on top of upstream v9.0.1

| Change | Why |
| --- | --- |
| `fix(android): handle pending photo picker result after activity restart` | Fixes the NPE in `LegacyCameraFlow.openPhotos` ([upstream #75](https://github.com/ionic-team/capacitor-camera/issues/75)). When the process is killed while the picker is open, the pending result is re-delivered synchronously by `register()` on the next call, before the launcher field is assigned. The callback now drops that stale result (it belongs to a destroyed session and could attach an old photo to a new entry), opens the picker for the new call, and never calls `unregister()` on a null launcher. Gallery processing also runs on the plugin executor instead of the main thread. |
| `perf(android): downsample camera capture before decoding` | `processCameraImage` decoded the full-resolution capture into a bitmap before resizing it. It now does a bounds pass with `inSampleSize` against the requested width/height, on the executor, and recycles the bitmap. Related to [upstream #76](https://github.com/ionic-team/capacitor-camera/issues/76) and PR [#91](https://github.com/ionic-team/capacitor-camera/pull/91). |

## What we deliberately do not change

- The iOS implementation (metadata/GPS behaviour stays as upstream ships it).
- Multi-photo picking (the app picks one photo at a time).
- The `takePhoto()` / `chooseFromGallery()` API.
- EXIF handling: metadata is copied exactly as before, with no new redaction.

## Versioning and upstream merges

- Tags follow `v<upstream version>-ec5.<n>`, for example `v9.0.1-ec5.1`.
- The app pins an exact tag, never a branch.
- Upstream 9.x releases are merged after device QA. Once upstream removes the
  legacy flow, merges stop and changes are ported by diffing against the last
  merged tag (see `FORK.md`).

## Building

The generated API reference is written to `API.md` (`npm run docgen`), so this
README is never overwritten by a build.

## License

MIT, as upstream. See [LICENSE](./LICENSE). Upstream copyright remains with the
Capacitor team; changes in this fork are copyright Epicollect5.
