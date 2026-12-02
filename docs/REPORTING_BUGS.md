# Reporting a CasterAI bug / Как сообщить об ошибке CasterAI

## English

1. **Find a way to reproduce the bug.** Write down the shortest steps you know. Include the map or save, the units involved, the orders you gave and when the problem appeared. Describe what you expected and what happened.
2. **Enable diagnostics.** Close SpellForce. In the game folder, open `sfsf\CasterAI.ini`. In the existing `[CasterAI]` section, set `Diagnostics=1`, save the file and restart the game.
3. **Reproduce the bug and save the log.** After the bug occurs, close the game if it is still running. Copy `sfsf.log` from the game folder next to `SpellForce.exe`. Save the copy before starting SpellForce again so the next run does not overwrite it.
4. **Send the report.** Include the reproduction steps, the expected and actual behavior, and your game and mod versions. Attach the `sfsf.log` from the run where you reproduced the bug. [Open the bug report form](https://github.com/azreasmortis-a11y/CasterAI/issues/new?template=bug_report.yml)

Diagnostics fill the in-game console with extra messages and can make it uncomfortable to use if left enabled. After saving the log, set `Diagnostics=0` in the same file and restart the game.

## Русский

1. **Найдите способ воспроизвести ошибку.** Запишите самые короткие известные вам шаги. Укажите карту или сохранение, участвующих юнитов, отданные приказы и момент, когда возникла проблема. Опишите, чего вы ожидали и что произошло.
2. **Включите диагностику.** Закройте SpellForce. Откройте `sfsf\CasterAI.ini` в папке игры. В существующей секции `[CasterAI]` установите `Diagnostics=1`, сохраните файл и снова запустите игру.
3. **Воспроизведите ошибку и сохраните лог.** После появления ошибки закройте игру, если она ещё запущена. Скопируйте файл `sfsf.log` из папки игры, где лежит `SpellForce.exe`. Сохраните копию перед следующим запуском SpellForce, чтобы лог не перезаписался.
4. **Отправьте отчёт.** Укажите шаги воспроизведения, ожидаемое и фактическое поведение, версии игры и мода. Приложите `sfsf.log` из запуска, в котором вы воспроизвели ошибку. [Открыть форму отчёта об ошибке](https://github.com/azreasmortis-a11y/CasterAI/issues/new?template=bug_report.yml)

Диагностика заполняет игровую консоль дополнительными сообщениями. При постоянно включённой диагностике пользоваться консолью может быть неудобно. Когда сохраните лог, верните `Diagnostics=0` в том же файле и перезапустите игру.
