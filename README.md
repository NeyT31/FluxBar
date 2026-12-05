# FluxBar

**Настраиваемая панель, верхний островок и виджеты для Windows 11.**

[![Скачать для Windows 11 x64](https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-Windows%2011%20x64-2563EB?style=for-the-badge)](https://github.com/NeyT31/FluxBar/releases/download/v0.0.7-rc3/FluxBar-0.0.7-rc3-win-x64.zip)

[Прямая ссылка на ZIP](https://github.com/NeyT31/FluxBar/releases/download/v0.0.7-rc3/FluxBar-0.0.7-rc3-win-x64.zip) · [Страница RC3](https://github.com/NeyT31/FluxBar/releases/tag/v0.0.7-rc3) · [Исходники RC3](https://github.com/NeyT31/FluxBar/tree/9666ff80838cc820dda9352886c151ba0d7280e5) · [Все версии](https://github.com/NeyT31/FluxBar/releases) · [Лицензия MIT](LICENSE)

**0.0.7 RC3** · Windows 11 x64 · 33 МБ · портативная версия

![FluxBar Studio: настройка нижней панели](docs/screenshots/studio.png)

FluxBar Studio позволяет настроить виджеты, темы и профили. [Flux Island](docs/screenshots/island.png) показывает время, календарь и управление воспроизведением. По умолчанию FluxBar работает рядом со штатной панелью задач. Режим её замены включается отдельно.

## Быстрый старт

1. Скачайте и распакуйте ZIP целиком.
2. Запустите `FluxBar.exe` из распакованной папки. Установщик не нужен.
3. Начните со стандартного режима. Замену панели задач Windows включайте отдельно, если хотите её попробовать.

## Собрать самостоятельно

Для RC3 использовались Windows 11 x64, Visual Studio 2022 Community с компонентом «Разработка классических приложений на C++», MSVC v143, Windows SDK 10.0.26100 и Qt 6.12.1 для MSVC 2022 x64. Нужен CMake 3.25 или новее для файла пресетов. Для простоты клонируйте проект в путь без кириллицы и пробелов.

```powershell
$env:FLUXBAR_QT_DIR = 'C:\Qt\6.12.1\msvc2022_64'
cmake --preset windows-msvc
cmake --build --preset release
$env:PATH = "$env:FLUXBAR_QT_DIR\bin;$env:PATH"
ctest --preset release
```

[Подробности сборки](docs/BUILD.md) · [Архитектура](docs/ARCHITECTURE.md) · [Зависимости и лицензии](docs/DEPENDENCIES.md) · [Сообщить об ошибке](https://github.com/NeyT31/FluxBar/issues/new)

Здесь опубликован исходный код, использованный для **RC3**, с обновлённой публичной документацией. Самостоятельная сборка не обещает побайтового совпадения с готовым ZIP. RC3 остаётся предрелизом.

## Лицензия

Код FluxBar распространяется по [MIT](LICENSE). Qt, Microsoft runtime и прочие сторонние компоненты сохраняют свои лицензии. Уведомления для готовой сборки находятся в `Third-party/NOTICE.txt` внутри ZIP релиза.
