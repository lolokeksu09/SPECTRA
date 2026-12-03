# SPECTRA — карта репозитория

Диагностика Android и интерактивная 3D-модель устройства. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Телеметрия и снимки | [TelemetryReader.kt](app/src/main/java/com/spectra/twin/core/TelemetryReader.kt) → [SnapshotComparison.kt](app/src/main/java/com/spectra/twin/core/SnapshotComparison.kt) → [SnapshotComparisonTest.kt](app/src/test/java/com/spectra/twin/core/SnapshotComparisonTest.kt) |
| 3D-модель и рендеринг | [DeviceGLView.kt](app/src/main/java/com/spectra/twin/render/DeviceGLView.kt) → [FilamentDeviceView.kt](app/src/main/java/com/spectra/twin/render/FilamentDeviceView.kt) → [BlackModelFilamentTest.kt](app/src/androidTest/java/com/spectra/twin/render/BlackModelFilamentTest.kt) |
| Экран диагностики | [SpectraApp.kt](app/src/main/java/com/spectra/twin/ui/SpectraApp.kt) → [DiagnosticsCenter.kt](app/src/main/java/com/spectra/twin/ui/DiagnosticsCenter.kt) |

## Дерево ключевых файлов

- [.github/workflows/](.github/workflows)
- [app/src/](app/src)
  - [androidTest/java/com/spectra/twin/render/BlackModelFilamentTest.kt](app/src/androidTest/java/com/spectra/twin/render/BlackModelFilamentTest.kt)
  - [main/java/com/spectra/twin/](app/src/main/java/com/spectra/twin)
    - [core/](app/src/main/java/com/spectra/twin/core)
      - [SnapshotComparison.kt](app/src/main/java/com/spectra/twin/core/SnapshotComparison.kt)
      - [TelemetryReader.kt](app/src/main/java/com/spectra/twin/core/TelemetryReader.kt)
    - [render/](app/src/main/java/com/spectra/twin/render)
      - [DeviceGLView.kt](app/src/main/java/com/spectra/twin/render/DeviceGLView.kt)
      - [FilamentDeviceView.kt](app/src/main/java/com/spectra/twin/render/FilamentDeviceView.kt)
    - [ui/](app/src/main/java/com/spectra/twin/ui)
      - [DiagnosticsCenter.kt](app/src/main/java/com/spectra/twin/ui/DiagnosticsCenter.kt)
      - [SpectraApp.kt](app/src/main/java/com/spectra/twin/ui/SpectraApp.kt)
  - [test/java/com/spectra/twin/core/SnapshotComparisonTest.kt](app/src/test/java/com/spectra/twin/core/SnapshotComparisonTest.kt)
- [PROJECT.md](PROJECT.md)
- [README.md](README.md)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- app/src/main/java/com/spectra/twin/core
```

Структура сверена с коммитом `16559acdccdb`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M 16559acdccdb HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
