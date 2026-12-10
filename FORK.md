# Fork log

Upstream: https://github.com/ionic-team/capacitor-camera
Base: `v9.0.1` (`7177ee1bd4e5a3dd8f4f45973328c7b2eb4efe3f`)
Branch: `ec5/legacy-camera`
Pinned by the app as: `github:epicollect5/capacitor-native-camera#<tag>`

## Patch set

Each patch is its own commit on top of the upstream tag:

1. `fix(android): handle pending photo picker result after activity restart`
2. `perf(android): downsample camera capture before decoding`
3. `fix(ios): align the podspec name with the package name`
4. `build: ship the compiled dist for github installs`
5. `fix(android): drop stale photo picker results after restart`

The first and fifth are Android-only and confined to `LegacyCameraFlow.java`.
The fifth replaces the intermediate behavior of `ec5.3`, which attached the stale
photo to the new call: a pending result belongs to a destroyed session, so it is
now dropped and the picker is opened instead. The third renames the podspec to
`Epicollect5CapacitorNativeCamera`: Capacitor derives the CocoaPods pod name from
the npm package name, so a renamed package needs a matching podspec. The fourth
commits the compiled `dist/` (gitignored upstream): installing from GitHub does
not run a build, and the other Epicollect5 forks ship their dist the same way.

Current tag: `v9.0.1-ec5.4`.

## Merge policy

- Merge upstream 9.x tags after device QA; one merge per upstream release.
- Keep the patch commits unmerged, so a merge conflict is always visible against
  the base tag.
- Do not merge a major that removes the legacy flow. At that point, port fixes by
  diffing `git diff <base> <new-tag> -- <paths we use>` (mostly shared helpers,
  manifest, gradle and build settings) and record it below.
- The app side pins an exact tag; never depend on a branch.

## Merge log

| Date | Upstream ref | Result |
| --- | --- | --- |
| 2026-12-10 | v9.0.1 | Fork base |
