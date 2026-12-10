# SPECTRA engineering rules

Start with [REPO_MAP.md](REPO_MAP.md) to locate the relevant implementation and tests.

- Scope: SPECTRA Android application only. Do not touch NOX, LocalDream, WrCommunity, or other repositories.
- Treat `Build.MODEL`, battery, RAM, storage, and thermal signals as measured device data; don't simulate CPU/GPU sensors or FPS.
- Missing data is `null` and displays "Недоступно", never `0` masquerading as a sensor reading.
- Never conflate Android thermal severity (0..6) with degrees Celsius.
- Keep a phone model generic unless geometry and component positions are verified against hardware.
- Preserve native system Back, Android window insets and AMOLED contrast; no mandatory network permissions or trackers.
- Run `testDebugUnitTest` and `assembleDebug` before declaring an APK working. Record build SHA, source revision, test and device evidence separately.
- For telemetry behavior changes, test unknown and invalid sensors, missing data, and lifecycle suspend/resume.
- Do not claim real-device tests from Compose previews or CI builds.

## Ventry Engineering Protocol

- Используй закреплённые [VEP delivery contract](https://github.com/lolokeksu09/ventry-engineering-architecture/blob/47bf3a1ecffc551b81b7a1c95ee11726cb6892cf/docs/AGENT-WORKFLOW.md#ventry-engineering-protocol-vep) и [критерии готовности](https://github.com/lolokeksu09/ventry-engineering-architecture/blob/47bf3a1ecffc551b81b7a1c95ee11726cb6892cf/docs/QUALITY-GATES.md#vep-patch-completion-and-self-correction). Существующий Workflow Standard v1.3 и TESTING-LEVELS.md сохраняют проектные ограничения и уровни проверок.
- Один ответственный процесс на этап, необходимые профильные навыки, цельный функциональный патч и исправление причины ошибки в том же PR. Фиксируй реально использованные навыки, точный SHA, критерии, доказательства и открытые проверки. Не дублируй CI и инструкции. Не меняй достоверность телеметрии, разрешения, подпись или пользовательские данные. Ссылка не подтверждает автоматическую активацию навыков.
- Merge в main запускает существующую публикацию APK; документационная правка сама по себе не разрешает такой выпуск. До слияния отдельно сверяй разрешение владельца.

## Workflow Standard v1.3 — интеграция

- Перед многокомпонентной правкой проверь [PROJECT.md](PROJECT.md), исходный код и CI; не путай утверждённые решения и предположения.
- Для проверок и релизов используй [TESTING-LEVELS.md](TESTING-LEVELS.md). Записывай SHA, конкретные команды и ограничения в доказательствах.
- После UI-правок отдельно проверяй экран и жесты на новой сборке эмулятора/телефона. CI-билд сам по себе не является визуальной проверкой или L5.
- Повторяй проверку при существенном изменении, не удаляй пользовательские данные и не перезаписывай чужие изменения.
- Интеграция оригинального архива документирована в [docs/WORKFLOW-ADOPTION.md](docs/WORKFLOW-ADOPTION.md).

- Перед изменениями сверяй актуальные remote, HEAD и рабочий diff; не перезаписывай чужую работу. При ошибке сначала установи подтверждённую причину или обозначь гипотезу и оставшуюся проверку.
- Для аудита разделяй подтверждённые находки, риски без воспроизведения и предложения; исправления выполняй только в согласованном объёме.
- Для проверки сохраняй ревизию, окружение, действие, результат и источник. Pending, skipped и недоступные проверки не считать успехом; подтверждение исполнения скрипта не заменяет визуальную оценку.
- Перед продолжением многоэтапной задачи обновляй существующий контекст и приоритеты, не создавая конкурирующие источники истины. Для малых задач не требуются пустые шаблоны.
