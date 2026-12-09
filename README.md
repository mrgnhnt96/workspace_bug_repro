# workspace_bug_repro

A minimal [pub workspace](https://dart.dev/tools/pub/workspaces) used to reproduce a bug. The root `pubspec.yaml` declares two members, `packages/application` and `packages/ui` (a Flutter package). Each member uses `resolution: workspace` and has one test.

```sh
flutter pub get
cd packages/ui && flutter test
```

Requires Dart 3.6 or newer.

## License

MIT. See [LICENSE](LICENSE).
