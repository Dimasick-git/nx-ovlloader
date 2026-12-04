# nx-ovlloader (Ryazha edition)

**EN:** Sysmodule that chainloads Tesla overlay menus on Nintendo Switch. Fork of [ppkantorski/nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader) adapted for the Ryazha ecosystem (Ryazhahand-Overlay, RCU, libryazhahand). Adds the Applet memory pool, Applet program type and display-register mapping required by deko3d glass overlays; title ID is preserved. License: ISC. HOS 16.0.0+.

---

## Что это

Core-загрузчик sysmodule для Tesla-совместимых overlay-меню. Стартует с консолью, маппит overlay NRO в память и chainload'ит `/switch/.overlays/ovlmenu.ovl`. Без него Tesla-overlay не запустится.

Этот репозиторий — форк ppkantorski/nx-ovlloader. Title ID `420000000007E51A` сохранён. Manifest использует пул и тип Applet и доступ к регистрам дисплея для оверлеев deko3d. Используйте Ryzhand 2.5.2 и оверлеи `-deko3d` с событиями UEvent; старые версии на событиях ядра требуют обновления.

## Отличия от upstream

- Брендирование (README/CI под Ryazha-проекты).
- Авто-sync workflow `.github/workflows/sync_upstream.yml` — ежедневный cron подтягивает изменения от ppkantorski и открывает PR. Ручной merge не нужен.
- Используется как submodule в `Ryazhahand-Overlay/vendor/nx-ovlloader/`. Релизная сборка тянет наш бинарь, а не online-fetch из upstream releases.

## Установка

Если используешь Ryazhahand-Overlay (релиз `sdout.zip`) — nx-ovlloader уже включён в bundle, ничего отдельно ставить не нужно.

Если ставишь руками:

1. Скачать релиз → распаковать в корень SD.
2. Структура:
   - `atmosphere/contents/420000000007E51A/exefs.nsp` — sysmodule.
   - `atmosphere/contents/420000000007E51A/flags/boot2.flag` — авто-старт при boot.
   - `atmosphere/contents/420000000007E51A/toolbox.json` — manifest для Tesla-launcher'ов.
3. Перезагрузить консоль.

## Сборка из исходников

```sh
git clone https://github.com/Dimasick-git/nx-ovlloader.git
cd nx-ovlloader
export DEVKITPRO=/opt/devkitpro
make
```

Результат — SD-структура в `out/`; `make dist` создаёт `nx-ovlloader.zip`. Права скомпилированного NPDM проверяются перед упаковкой.

## Лицензия

ISC. См. `LICENSE.md`.

Авторы: ppkantorski (upstream), Atmosphere-NX (loader-base), switchbrew (libnx), Dimasick-git (Ryazha-rebrand + sync workflow).

<!--RYAZHENKA-ECOSYSTEM-->

## 🥛 Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**nx-ovlloader** — часть **Ryazhenka CFW**, раздел «🧩 Оверлеи и библиотека».

- **Используется в:** [Ryzhand Overlay](https://github.com/Dimasick-git/Ryazhahand-Overlay).
- Карта связей и все проекты — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
