# nx-ovlloader 2.0.4-deko3d

Загрузчик оверлеев для Ryzhand Overlay 2.6.0 на основе nx-ovlloader 2.0.4 (ppkantorski).

- Из upstream 2.0.4: куча оверлеев по умолчанию — 6 МБ на HOS 23.0.0 и новее, 4 МБ на HOS 21–22, 6 МБ на более
  старых прошивках. Размер, выбранный в меню (`config/nx-ovlloader/heap_size.bin`), по-прежнему главнее.
- Как и раньше: пул и тип программы Applet и отображение регистров дисплея `0x54200000–0x5427FFFF` для оверлеев
  на deko3d с живым размытием; права проверяются в собранном NPDM до упаковки.
- Title ID `420000000007E51A` не изменился. В комплекте перезагрузчик Ryazhahand Reload и его sysmodule
  `420000000007E51B`.
- Сборка из закреплённых версий: образ devkitA64 по sha256, libnx — коммит `feebd026`, действия GitHub — по
  коммитам. Синхронизация с upstream — только вручную.

Используйте с Ryzhand Overlay 2.6.0 и оверлеями `-deko3d`, адаптированными для событий UEvent. В `sdout.zip`
Ryzhand Overlay загрузчик уже входит. Для отдельной установки распакуйте `nx-ovlloader.zip` в корень SD-карты и
полностью перезагрузите консоль.

**EN:** Overlay loader for Ryzhand Overlay 2.6.0, based on nx-ovlloader 2.0.4 by ppkantorski. The default overlay heap
follows upstream 2.0.4 (6 MB on HOS 23.0.0+, 4 MB on HOS 21–22, 6 MB on older firmware); the size chosen in the menu
still takes priority. Keeps the Applet pool and program type and the display register mapping used by deko3d
overlays. Built from pinned versions. Unzip `nx-ovlloader.zip` to the SD card root and fully reboot the console.
