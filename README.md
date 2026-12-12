# nx-ovlloader (Ryazha edition)

**EN:** A Nintendo Switch sysmodule that chainloads Tesla-compatible overlay menus. This fork adapts [ppkantorski/nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader) for the Ryazha ecosystem, including the Applet memory pool, Applet program type, and display-register mapping used by deko3d overlays. The sysmodule title ID remains unchanged. ISC licensed.

---

## Что это

Системный загрузчик для Tesla-совместимых overlay-меню. Запускается вместе с консолью, отображает NRO оверлея в памяти и передаёт управление `/switch/.overlays/ovlmenu.ovl`.

Это форк [ppkantorski/nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader). Title ID `420000000007E51A` сохранён. Manifest задаёт пул и тип Applet, а также отображение диапазона регистров дисплея `0x54200000–0x5427FFFF`, необходимое для deko3d-оверлеев.

Используйте Ryzhand Overlay 2.6.0 и оверлеи `-deko3d`, адаптированные для событий UEvent. Старые оверлеи, использующие события ядра, необходимо обновить.

## Отличия от upstream

- Брендирование и интеграция с проектами Ryazha.
- Workflow [синхронизации с upstream](.github/workflows/sync_upstream.yml) запускается только вручную и сливает изменения `ppkantorski/nx-ovlloader` в `main` напрямую, без PR.
- Сборка закреплена: образ devkitA64 по sha256, libnx — коммит `feebd026`, действия GitHub — по коммитам. Она включает исходники загрузчика и подмодуль `nx-ovlreloader` и не загружает готовый бинарный файл из релизов upstream.
- Тег вида `2.0.4-deko3d` выпускает релиз с архивом `nx-ovlloader.zip`.

## Установка

При установке [Ryazhahand-Overlay](https://github.com/Dimasick-git/Ryazhahand-Overlay) из архива `sdout.zip` nx-ovlloader уже входит в комплект.

Для ручной установки скачайте архив `nx-ovlloader.zip` из [релизов](https://github.com/Dimasick-git/nx-ovlloader/releases) и распакуйте его в корень SD-карты. Основные файлы загрузчика:

- `atmosphere/contents/420000000007E51A/exefs.nsp` — sysmodule;
- `atmosphere/contents/420000000007E51A/flags/boot2.flag` — запуск sysmodule при загрузке;
- `atmosphere/contents/420000000007E51A/toolbox.json` — manifest для Tesla-launcher'ов.

После установки полностью перезагрузите консоль.

## Сборка из исходников

Нужны devkitPro с devkitA64/libnx (релизы собираются на libnx `feebd026`) и Python 3 для проверки собранного NPDM. Клонируйте репозиторий вместе с подмодулями:

```sh
git clone --recurse-submodules https://github.com/Dimasick-git/nx-ovlloader.git
cd nx-ovlloader
export DEVKITPRO=/path/to/devkitpro
make
```

`make` собирает загрузчик и `nx-ovlreloader`, проверяет атрибуты NPDM и создаёт структуру SD-карты в `out/`. Для создания архива выполните `make dist`; результат — `nx-ovlloader.zip`. Если репозиторий уже клонирован без подмодулей, выполните `git submodule update --init --recursive`.

## Лицензия

ISC. См. [`LICENSE.md`](LICENSE.md).

Авторы: ppkantorski (upstream), Atmosphere-NX (loader-base), switchbrew (libnx), Dimasick-git (Ryazha-интеграция и синхронизация с upstream).

<!--RYAZHENKA-ECOSYSTEM-->

## Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**nx-ovlloader** входит в **Ryazhenka CFW**, раздел «Оверлеи и библиотека».

- **Используется в:** [Ryzhand Overlay](https://github.com/Dimasick-git/Ryazhahand-Overlay).
- Карта связей и список проектов — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: Part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
