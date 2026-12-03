# Изменения

Формат — по версиям, новые сверху. Замеры производительности относятся к указанной сборке и сцене.

## 0.4.0 — 2026-12-03

Крупное обновление консольного UX без потери производительности Core 1 / Core 2: честный 16:9 для игрового
2D HUD, сказочно-книжный UI Shrek 2, радиальное колесо зелий на `ZL` с тактическим замедлением времени,
HD Rumble 2.0 с O(1)-детекторами событий и 6-слотовым микшером, консольная навигация меню левым стиком,
улучшенные кривые стиков и камеры, живой `SETRES` Док ↔ Портатив (`720p/900p/1080p`), апгрейд роликов Bink до
`1024p`, телеметрия SaltyNX / NX-FPS и фикс падения `Data Abort 0x101` при автосохранении на Switch. Готовые
игровые NRO не распространяются.

**Проверено на реальном Switch:** честный 16:9 игровой 2D HUD и радиальное колесо выбора зелий (фикс `Save.tmp`,
замедление времени через inline `RT_RDTSC`, NX-FPS / Status Monitor, LRA-калибровка и стерео HD Rumble 2.0,
живой `SETRES` Док ↔ Портатив и авто-пауза при отсоединении геймпада — `[проверить]` на консоли).

**Проверено на macOS arm64:** CTest 18/18 (включая ASan+UBSan), `tests/test_recomp.py` 24/24, `recomp check`
12/12 и 73/73 оверрайдов (EN и RUS), `tests/test_public.py` 3/3, `tools/check_public.py` (0 проблем), живые
прогоны `1_Shreks_Swamp.unr`, `3_The_Hunt_Part4.unr`, `Book_FrontEnd.unr` и `SH2_Preamble.unr`.

### Добавлено и улучшено

- **Сказочно-книжный UI Shrek 2, тактическое замедление времени на колесе зелий и телеметрия NX-FPS / Status Monitor**
  (`runtime/hle/overlay.{h,c}`, `runtime/game/potion.{h,c}`, `runtime/game/menu.c`, `runtime/rt.{h,c}`,
  `runtime/gen_rt.h`, `runtime/hle/d3d8_ff.c`, `host/boot/{input,main}.{h,c}`, `platform/window.c`,
  `platform/switch/nxfps.{h,c}`, `tests/rt/{clock_scale_test,nxfps_test,input_ui_test}.c`):
  - **Сказочный стиль Shrek 2 в едином GL-батче (`overlay.c`)**: добавлены 9-slice деревянные таблички с двойной
    золотой рамкой и угловыми заклёпками (`ov_wood_panel`), скруглённые шильдики (`ov_pill_badge`), стеклянные
    колбы зелий (круглые питьевые и гранёные метательные с жидкостью, пробкой и бликом), мягкая виньетка
    (`ov_vignette`), книжная типографика (`Georgia Bold` на macOS, двойная тень эспрессо `#140A04`, глифы `×` и
    `—`) и тёплые пергаментные иконки кнопок Switch (`#F4E8CE`); в единый стиль переведены колесо зелий (90 мс
    ease-out, медальон, колбы, шильдики `×N`, лента `Выпить`/`Бросить`), Quick Menu, плашка `Saving...` /
    `Сохранение...` с вращающимся магическим кольцом и искорками, компактный FPS-шильдик (вместо 7-сегментного
    `glClear`), подсказка `⊖ Пропустить` и легенда меню;
  - **Тактическое замедление времени на колесе зелий (`~0.22×`)**: потокобезопасное плавное масштабирование
    гостевых часов (`rt_clock_set_target_scale`/`rt_clock_reset_scale`, трапециевидное интегрирование ~90 мс,
    lock-free быстрый путь в `rt_rdtsc` и `RT_RDTSC` Switch с нулевой ценой при `1.0×`, `LevelInfo.TimeDilation`
    и сейвы не затрагиваются), золотисто-изумрудная аура по краям экрана, настройка `[Pad] PotionSlowMo=True` в
    `Snx.ini` и Quick Menu, и гарантированный сброс в `1.0×` при отпускании `ZL`, отмене `B`, открытии Quick Menu
    или меню игры, роликах/катсценах, потере фокуса, отключении геймпада и выходе;
  - **Отдача FPS в SaltyNX / NX-FPS для Status Monitor Overlay на Switch (`platform/switch/nxfps.{h,c}`)**:
    однократная ленивая инициализация по порту `SaltySD` (`GetSharedMemoryHandle` + `CheckIfSharedMemoryAvailable`
    + немедленное закрытие IPC-сессии), 0 IPC и 0 SVC в кадре (`plat_swap`), скользящее окно 10 кадров,
    `pluginActive` heartbeat и мгновенный no-op при отсутствии SaltyNX (`[проверить]` на консоли).
- **Честный 16:9 игровой 2D HUD без растяжения** (`recomp/overrides.py`, `runtime/overrides_engine.c`,
  `runtime/ovr_orig_weak.c`, `tests/rt/hud_aspect_test.c`):
  - перехват `Engine.dll!0x1200a9ac` (`UCanvas::DrawTile`), `0x120020f9` (`UCanvas::WrappedPrint`) и `0x1200b5dc`
    (`UInteractionMaster::MasterProcessPostRender`) переводит иконки и полосы `SHHud` в пропорции 1:1 с привязкой
    к левому/центральному/правому краям 16:9, сохраняя полноэкранные фейды, полосы катсцен, глифы текста 1:1
    (включая 2-проходный `Canvas.DrawShadowText`) и GUI-меню; переключается в Quick Menu (`HUD 16:9`) и `Snx.ini`
    (`[Overlay] HudAspect16x9=True`, откат `SNX_HUD_ASPECT=0`).
- **HD Rumble 2.0 и O(1)-детекторы игровых событий** (`runtime/game/uobj.{h,c}`, `runtime/game/rumble.{h,c}`,
  `runtime/hle/misc.c`, `host/boot/rumble_mix.{h,c}`, `host/boot/input.c`, `host/boot/main.c`, `tests/rt/rumble_test.c`):
  - 6-слотовый микшер (4 одноразовых по приоритету + 2 непрерывных с TTL 80 мс), ADSR-огибающие, мягкое смешивание
    `1 - prod(1-a)` раздельно по L/R, стерео-панорама по `BaseCam.vForward`, профили частот LRA на Switch,
    жёсткий анти-IPC-спам (0 вызовов в покое, ≤60 Гц на Switch / ≤45 Гц на SDL), настройка `RumbleStrength`
    `0..150%` (шаг 10%) в Quick Menu и `Snx.ini`, UI-тики и гарантированное гашение при паузе/HOME/сне/QM/выходе
    (включая аварийный lock-free путь в `on_trap`);
  - новые O(1)-события: тряска камеры `BaseCam` (`SimpleShake`, `ClientShake`, `TrainShake`), приземление с высоты,
    Ground Slam, батут, двойной прыжок, `StateNode`-события (зелья, рычаг, спецатака, нокбэк), инвентарь
    (монеты, клеверы, зелья, постеры, лечение), скольжение и вход в воду; исправлен `MaxHealth` героя по клеверам
    `ShamrockCollection.iNumItems` и подавлены ложняки в катсценах и при смене пешки.
- **Радиальное колесо зелий на `ZL`, консольная навигация и стики** (`runtime/game/potion.{h,c}`,
  `runtime/game/menu.{h,c}`, `runtime/hle/overlay.{h,c}`, `host/boot/input.c`, `host/boot/config.c`,
  `tests/rt/input_ui_test.c`, `tests/rt/config_test.c`):
  - удержание `ZL` (≥120 мс или наклон правого стика >0.35) открывает радиальное колесо поверх кадра с динамическими
    секторами по имеющимся зельям (`Level.InventoryCarrierPawn.Inventory`, с учётом swap слотов 1↔5 в `SHGame.u`)
    при нулевой стоимости в обычном кадре; быстрые аккорды `<120 мс` сохранены; переключатель `Potion Wheel` /
    `Колесо зелий` добавлен в Quick Menu;
  - в меню игры и Quick Menu левый стик переведён на дискретную навигацию по фокусу, правый стик оставлен для
    свободного курсора; исправлены `bIgnoreEscape` на `SHInGameMenuPosterPopUp`/`SHPotionSelectMenu`, выход из
    `ShFEGUIPage.AmDeleteing` по `B`, стартовый фокус на `NO` в диалогах подтверждения, контекстная легенда,
    подсказка `⊖ Пропустить` в роликах/катсценах и оставшиеся EN/RU тексты подсказок;
  - в `User.ini` отключены ПК-искажения камеры (`MouseSmoothingMode=0`, `MouseAccelThreshold=0.0`), добавлена
    консольная кривая правого стика с плавным ускорением на краю (`CameraSpeed=52`), аналоговая ходьба/бег
    (`AnalogWalk=True` через `Joy7=Walking` с гистерезисом) и авто-пауза при отключении контроллера.
- **Бесшовный Док ↔ Портатив (`setres`), Bink 1024p и индикатор сохранения** (`runtime/hle/d3d8*.c`,
  `runtime/hle/bink.{h,c}`, `platform/{platform.h,window.c}`, `host/boot/main.c`, `runtime/hle/overlay.{h,c}`):
  - добавлен режим `1600×900` в `g_modes`, исправлен сброс `vs/ps/base_vertex/light_set` в `set_defaults` /
    `x_reset_defaults`, реализован живой `SETRES` из `pump_hook` (дебаунс 250 мс, вне ролика и `rec_sb`, под
    `FastLoad`) и выбор `Docked Res` (`720p`/`900p`/`1080p`, по умолчанию `1080p`) в Quick Menu (`[проверить]` на
    Switch);
  - ролики Bink при `bb_h >= 768` автоматически используют `*1024.bik`, исправлена очистка полей в `write_movie` и
    защита от двойного pillarbox при `MenuAspect4x3=True`; добавлена плашка `Saving...`/`Сохранение...` после
    `UGameEngine::SaveGame`.

### Исправлено

- **Падение `Data Abort 0x101` на Nintendo Switch при автосохранении на переходе между уровнями**
  (`runtime/hle/kernel32_file.c`, `tests/rt/wfile_test.c`):
  - на Horizon OS IPC `fsFileWrite`/`fsFileRead` (`HipcMapAlias`, `LockForIpcUserBuffer`) временно снимает права
    записи (`Perm_R`) или доступа (`Perm_None`) со всех 4 КБ страниц переданного буфера; фоновый поток `ws_worker`
    писал прямо из `f->wbuf + f->wsent`, из-за чего параллельный `memcpy` гостя в `hle_kernel32_WriteFile`
    (возврат `TLazyArray::Serialize` на 4 байта назад или продолжение на той же 4 КБ странице) ронял игру с
    `host exception 0x101` в `memmove` (`str w6, [x0]`);
  - `ws_post` теперь копирует отдаваемый кусок в собственный 4 КБ-выровненный буфер `g_ws_buf` (`io_page_alloc`),
    `fimg_worker` читает через выделенный 4 КБ-выровненный буфер `FIMG_CHUNK`, буферы `f->wbuf` и `g_rb[].data`
    выделяются по целым 4 КБ страницам, а невыровненные крупные чтения/записи `g_mem` (`read_at`, `write_range_staged`)
    идут через 4 КБ-выровненные промежуточные буферы;
  - попутно устранён `heap-use-after-free` в `find_first` (`runtime/hle/kernel32_file.c`) при чтении `f->count`
    после `close_find(f)`.

## 0.3.0 — 2026-11-24

Крупный выпуск оптимизаций производительности и плавности на Nintendo Switch: D3D8-уровневый поток рендера на
Core 2, нативный `D3DDrv`, 1-проходное GPU-размытие теней, ускорение рекомпилятора (`-ffixed-x28`,
`SNX_FPU_FLOAT32`, слияние x87-сравнений, инлайн `RDTSC`, быстрый `RT_ICALL`), C/NEON-оверрайды `Engine`/`Core`/`CRT`,
`FastLoad` CPU boost и устранение диалоговых фризов и краша автосейва. Готовые игровые NRO не распространяются.

**Проверено на реальном Switch** (1280×720, CPU 1020 МГц, полный режим памяти, свежий PGO + `build/hot_order.ld`):
- **`1_Shreks_Swamp.unr`** (3 582 кадра): **95,5%** кадров в 60 FPS (≤17 мс, было 39,4% на 0.2.0), среднее
  **16,42 мс** (было 20,11), медиана **16 мс** (было 21), **p90 / p95 / p99: 17 / 17 / 20 мс** (p95 −8 мс),
  max **34 мс** (было 50), **0 хичей**, активное время Core 1 **14,34 мс/кадр** (было 18,89, **−24,1%, ≈69,7
  uncapped FPS**), Core 2 **32,6% IDLE**, покрытие L1I `.text < 48 КБ` **31,62%** (было 20,05%), `< 1 МБ`
  **96,88%**, `SaveGame(0)` **347–364 мс** (было ~655 мс). Без PGO на той же сборке: медиана 17 мс, p90/p95/p99
  20/21/24 мс, активный Core 1 15,93 мс/кадр (55,2% кадров ≤17 мс).
- **`3_The_Hunt_Part4.unr`**: устранён краш автосейва, стабильные **49–53 FPS** на 7 300+ кадрах.

**Проверено на macOS arm64:** CTest 14/14 (включая ASan+UBSan), `tests/test_recomp.py` 24/24, `recomp check`
12/12 и 70/70 оверрайдов (EN и RUS), полный `tests/difftest/run_all.sh` 12/12 (11 265 pass, 0 регрессий),
живые прогоны `1_Shreks_Swamp.unr` (5/5 сверок `SNX_*_CHECK=1`, A/B GPU shadow blur, `SNX_RENDER_THREAD=0`) и
`3_The_Hunt_Part4.unr`.

### Ускорено

- **Нативный `D3DDrv` поверх прямого C-интерфейса D3D8 и 1-проходное GPU-размытие теней**
  (`runtime/hle/d3d8_direct.h`, `runtime/hle/d3d8_{dev,ff,int}.{c,h}`, `runtime/overrides_engine.c`,
  `recomp/overrides.py`, тесты `d3d8_cs_test` и `perf_ovr_test`):
  - добавлен прямой C-интерфейс `d3d8_direct_*` поверх D3D8 Command Stream (минуя COM-трамплины и x86-стек), на
    него переведены нативные оверрайды `D3DDrv.dll!0x1281fe80` (`CommitState`, −2,3×), `D3DDrv.dll!0x12819eb0`
    (`SetMaterialPass`, −7,1×) и `D3DDrv.dll!0x12802100` (`ehvec_ctor`, −4×): доля `D3DDrv.dll` на Core 1 Switch
    упала на **59%** (4,52 → 1,86 мс/кадр); добавлена сверка `SNX_D3D_COMMIT_CHECK=1`;
  - 9-проходное размытие теней-проекторов `UShadowBitmapMaterial::Get` (`Engine.dll!0x121e0050`) заменено
    1-проходным 9-таповым GLSL-шейдером на Core 2 (`d3d8_direct_shadow_blur` → `x_shadow_blur`, экономит 8 вызовов
    отрисовки на тень, время теней на Core 1 −43%: 1,42 → 0,81 мс, нагрузка на Core 2 всего 0,35%; откат
    `SNX_GPU_SHADOW_BLUR=0`).
- **D3D8-уровневый Command Stream на Core 2 и zero-copy буферы** (`runtime/hle/{gl_cs,d3d8*,com}.{c,h}`,
  тест `tests/rt/d3d8_cs_test.c`):
  - весь `d3d8_ff.c` (формирование ключа с гранулярным `key_dirty`, кеш программ, сборка GLSL, матрицы, свет,
    отрисовка и `Present`) перенесён на Core 2 под `#define GL_CS_NO_WRAP`, на Core 1 осталась лёгкая теневая
    дедупликация `Set*` и отложенное освобождение ресурсов;
  - для динамических VB/IB (`USAGE_DYNAMIC`) введены кольцевые zero-copy слоты (`DYN_SLOTS=4`, без копирования
    вершин/индексов в кольцо на Core 1), а для однопоточных COM-объектов D3D8 убраны атомарные `AddRef`/`Release`;
  - поток команд `[cs]` в steady-state сократился с 4 160 до 1 838 команд и с 384 до 99 КБ/кадр (macOS); на
    Switch доля `d3d8_draw` на Core 1 упала с 5,05% до 0,20%, нагрузка перетекла на Core 2 (32,6% IDLE с PGO).
- **Ядро рекомпилятора, `RT_ICALL`, L1I и инструменты Switch** (`recomp/{emit,gen}.py`, `runtime/icall_pin.c`,
  `runtime/gen_rt.h`, `runtime/rt.c`, `runtime/abi.h`, `cmake/gen.cmake`, `CMakeLists.txt`,
  `tools/probe/hotorder.py`, `tools/pgo_fetch.py`, `tests/test_recomp.py`):
  - под `SNX_PIN` указатель `CPU *c` закреплён в регистре `x28` (`-ffixed-x28`, `SNX_C_PARAM`/`SNX_C_ARG`): число
    инструкций `mov x0, x28` в первых 128 КБ `.text` упало с 689 до 6 (−99,1%), `RT_RDTSC()` инлайнится в
    `mrs cntpct_el0` (`bl <rt_rdtsc>`: 382 → 0), а `RT_IC2` ужата до 32 КБ (4096 слотов, ровно L1D);
  - слияние x87-сравнений (`fcom*/ftst → fnstsw ax → test ah/sahf → jcc/setcc/cmovcc`) в прямые IEEE-754
    сравнения: инструкции NEON `cnt` в первых 192 КБ `.text` упали со 126 до 0 (−100%), по всему `.text` — с 3 469
    до 129 (−96,3%);
  - режим генерации `SNX_FPU_FLOAT32=1` с нативными `float f0..f7` для чистых f32-функций: число `fcvt` в первых
    192 КБ упало с 1 583 до 527 (−66,7%), `.text` суммарно уменьшился на ~980 КБ;
  - компактный `RT_ICALL` (8 инструкций inline с `add ..., asr #32`), пул pinned-обёрток `pin_wrap_000..3ff →
    rt_pin_call_native` в выделенных секциях `.text.rt_pin_call_native`/`.text.pin_wrap` для COM/HLE и прямой
    диспетчер `GNatives` (`rt_gnatives_cache[4096]`): доля `rt_icall_slow` на Switch упала с 1,69% до 0,70% self
    (с 14,24% до 0,95% incl);
  - `rt_icall_slow` вынесен в единую глобальную функцию в pinned-ABI (221 копия → 1 на `0x1a0`), а
    `rt_pin_enter` помещён в отдельную секцию `.text.rt_pin_enter` (`0x130` вместо `0xd6f52c`);
  - `tools/probe/hotorder.py` разделяет горячий код Core 1 (гость) и Core 2 (рендер/Mesa) в `build/hot_order.ld`
    и снимает суффиксы клонов GCC (`.part.N`/`.constprop.N`/`.isra.N`), обеспечив 31,62% L1I `<48 КБ` и 96,88%
    `<1 МБ` с PGO; в `tools/pgo_fetch.py` добавлены до 4 попыток с автопереподключением FTP, атомарная запись
    через `.part` и вывод прогресса;
  - добавлены `-fno-math-errno -fno-trapping-math` (вызовы `bl <sqrt>` на Switch: 350 → 6), атрибут `SNX_NO_JT`
    для `switch (t)` под `-freorder-blocks-and-partition` (3 190 `.cold`-символов / 1,41 МиБ вынесено PGO),
    инлайнинг константных `REP_MOVS`/`REP_STOS`, `-fvisibility=hidden` на Switch и выравнивание `rt_ic2` / `CPU`.
- **Нативные C/NEON-оверрайды и `FastLoad`** (`recomp/overrides.py`, `runtime/overrides_{engine,crt,core}.c`,
  `platform/platform.h`, `platform/switch/mem.c`, тест `tests/rt/perf_ovr_test.c`):
  - NEON-реализация CPU-скиннинга `MeshSkinVerts` (`Engine.dll!0x121ed630`, на Switch: 2,44% → 1,22%) и частиц
    `USpriteEmitter::FillVertexBuffer` (`Engine.dll!0x122039d0`, на Switch: 2,60% → 0,70–1,01%) со сверками
    `SNX_SKIN_CHECK=1` и `SNX_PARTICLE_CHECK=1`;
  - NEON-реализация `FConvexVolume::BoxCheck` / `SphereCheck` (`BoxCheck` на Switch: 2,22% → 1,90% Core 1);
  - нативный `msvcr70.dll!qsort` с быстрым 16-байтным introsort для сортировки мешей без вызовов гостя и общим
    путём с предрезолвом компаратора (3,34% → 0,86%);
  - нативные листья `Core.dll` (`appMemcmp`, `FBox::operator+=`, `FVector::SafeNormal`, `FVector::Normalize`:
    ~1,7% → 0,85%); добавлены режимы сверки `SNX_MATH_CHECK=1` и `SNX_QSORT_CHECK=1`;
  - кратковременный CPU boost `ApmCpuBoostMode_FastLoad` на Switch вокруг `SaveGame` со сбросом при выходе и
    ловушках: автосейв на болоте сократился с ~655 мс до **347–364 мс** (с PGO); фоновые файловые потоки
    закреплены на ядре 0 с пониженным приоритетом.
- **Оптимизации кольца, D3D8 и вибрации** (`runtime/hle/gl_cs.c`, `runtime/hle/d3d8_ff.c`, `runtime/hle/d3d8_res.c`,
  `runtime/game/rumble.c`):
  - поля кольца `gl_cs.c` разнесены по 64-байтным строкам кеша, обновление `g_tail` выполняется батчами по 32;
  - в `d3d8_ff.c` добавлены 4-элементный MRU-кеш `prog_find` (0,96% → 0,09%), пословный 64-битный `fnv` и
    асинхронный `glGetError`; в `d3d8_res.c` при `LOCK_DISCARD` с частичным диапазоном выполняется орфанинг +
    заливка только грязного диапазона;
  - в `rumble.c` увеличен кеш классов (256 → 2048 слотов) и введён инкрементальный обход объектов (1,15% → 0,07%).

### Исправлено

- **Фризы диалогов (300–450 мс) и сброса профиля на Switch** (`runtime/hle/kernel32_file.c`, `host/boot/prof.c`,
  `tests/rt/wfile_test.c`): `FIMG_MAX` увеличен до 128 МБ (фоновая подкачка `AllDialog.uax` 115,8 МБ в RAM),
  дефолт `SNX_FILE_CACHE_MB` поднят до 640 МБ, включён read-only кеш оверлейных `.int`/`.rus` с безопасной
  инвалидацией при записи/удалении; в `prof.c` добавлен буфер записи 256 КБ (`setvbuf`) и понижение приоритета
  потока `sampler` на Switch.
- **Constant folding слабых `ovr_orig_*` на Switch GCC** (`runtime/ovr_orig_weak.c`, `runtime/overrides_*.c`):
  13 слабых определений `= NULL` вынесены в отдельный TU, чтобы GCC под `-fvisibility=hidden` не выкидывал
  fallback-вызовы оригинальных функций.
- **Падение `hle_kernel32_WriteFile` на `3_The_Hunt_Part4`** (`runtime/hle/kernel32_file.c`, `host/boot/main.c`,
  `tests/rt/wfile_test.c`): устранена гонка `hle_kernel32_WriteFile`/`close_file_` с `flush_files()`, добавлены
  проверки ошибок `f_open`/`wb_flush_locked` и границ буфера `wbuf`; в `__libnx_exception_handler` граница
  гостевого окна исправлена с 4 ГБ на `RT_WINDOW` (1 ГБ).

## 0.2.0 — 2026-11-23

Консольный интерфейс и вибрация, рендер D3D8 с пост-проходом и кешем программ, тесты рантайма. Проверено в
портативе Switch (1280×720, полный режим памяти): меню 60 FPS, ролики 50–60 FPS, болото 43–60 FPS; легенда
кнопок, скрытие настроек ПК после загрузки уровня, вибрация при уроне и ударах, подсказка в applet-режиме.
Готовые игровые NRO по-прежнему не распространяются.

### Добавлено

- **Консольный интерфейс и Quick Menu** (`runtime/hle/overlay.c`, `runtime/game/menu.c`, `host/boot/input.c`):
  - кириллица (`U+0400..U+045F`, включая `Ё/ё`) и безопасный разбор UTF-8 в атласе `overlay.c`;
  - контекстная легенда кнопок Switch внизу справа страниц меню (EN/RU), без подложки — значки и текст с тенью,
    как в системном интерфейсе (серая плашка выделялась на чёрных полосах, особенно на OLED);
  - значки кнопок Switch на вкладке `GAME` (`Tab_OptionsGame`) и центрирование оставшихся элементов на вкладке
    `VIDEO` (`Tab_OptionsVideo`);
  - Quick Menu поверх игры и меню по `ZL+Plus` (`[Pad] ZL+Plus=QuickMenu` в `Snx.ini`): переключение
    `ShowFPS`, `MenuAspect4x3`, `InvertCameraY`, `CameraSpeed`, `MoveSpeed`, `DeadZone` и `Rumble` на лету
    с атомарным сохранением в `Snx.ini`;
  - поддержка экранной клавиатуры Switch (`swkbdShow`) при фокусе на `GUIEditBox` (`[проверить]` на консоли) и
    декодирование UTF-8 → UTF-16 BMP для `SDL_TEXTINPUT` на ПК;
  - вибрация (`[Pad] Rumble=True`, `hle_rumble_hook`; Switch — hid libnx, ПК — `SDL_GameControllerRumble`): импульс при
    уроне игроку и при гибели по здоровью пешки, при попадании героя по врагам и предметам по флагам
    `bWasHitInThisAttack` целей (`runtime/game/rumble.c`; на ПК у игры отдачи нет — раньше
    вибрация срабатывала только пробным импульсом в Quick Menu), в логе — геймпады и первые импульсы.
- **Рендер D3D8 → OpenGL** (`runtime/hle/d3d8*.c`):
  - пост-проход `Present` с гамма-коррекцией (`SetGammaRamp`/`GetGammaRamp`, LUT 256×1 `GL_RGB16`) и опциональным
    режимом 4:3-pillarbox для страниц меню на широком экране (`[Overlay] MenuAspect4x3=False` по умолчанию; при
    включении согласуются 3D-проекция камеры книги, координаты ввода и неискажённый оверлей в окне);
  - сохранение и фоновая предзагрузка пиксельных шейдеров `ps.1.x` в `SnxPrograms.bin` v2, динамический кеш
    программ (до 65536 с LRU-вытеснением) и опциональный кеш бинарников программ GL `SnxProgramBins.bin`
    (`glGetProgramBinary`/`glProgramBinary`, `[проверить]` на Switch/Mesa);
  - реализованы методы `CopyRects`, `UpdateTexture`, `GetFrontBuffer` и `StateBlocks` (`Begin`/`End`/`Apply`/
    `Capture`/`Delete`/`CreateStateBlock`).
- **Системный слой и Win32 HLE** (`platform/`, `host/boot/main.c`, `runtime/rt.c`, `runtime/hle/`):
  - хуки жизненного цикла Switch (`appletHook`: `OnFocusState`, `OnResume`, `OnOperationMode`, `OnExitRequest`)
    и обработка фокуса окна на ПК (`SDL_WINDOWEVENT_FOCUS_LOST`/`GAINED`): `WM_ACTIVATEAPP`, паузируемые
    монотонные часы гостя (`rt_guest_ticks_ns`, ограничение скачка после сна 500 мс) и пауза OpenAL
    (`openal_pause`, `[проверить]` на Switch);
  - подсказка при нехватке памяти в applet-режиме Switch — текстовой консолью libnx до запуска SDL
    (`rt_platform_preflight`, вывод прямо в устройство консоли — stdout уже перенаправлен в nxlink или лог); прежний
    `errorApplicationShow` в этом месте ронял Atmosphère;
  - корректный дренаж и остановка потока рендера (`cs_stop()`) и OpenAL (`openal_shutdown()`) при выходе;
  - реальное локальное время (`localtime_r`) в `GetLocalTime` и полная реализация `GetDateFormatA`/`GetTimeFormatA`;
  - атомарная запись конфигов (`config.c`, `input.c`) и реестра (`advapi32.c`) через `.tmp` + `rename()`.
- **Инфраструктура, рекомпилятор и тестирование:**
  - поддержка сборки на Linux (`CMakeLists.txt`, `platform/gl.h`, `runtime/vmem.c`, `runtime/rt.c`, CI-задача
    `linux-arm64` с `-DSNX_PIN=ON`, `[проверить]` на реальном Linux);
  - поиск зависимостей macOS без жёсткой привязки к `/opt/homebrew` и опция `-DSNX_SANITIZE=address;undefined`;
  - команда `recomp/main.py check --game <dir>` (проверка 12 модулей, выявление зашифрованного SafeDisc
    `Game.exe`, проверка всех 56 записей `overrides.py` и соседних каталогов ассетов);
  - параллельный запуск `recomp/main.py discover`/`gen` (`-j`/`--jobs`, побайтово детерминированный вывод) и
    экспериментальный флаг `SNX_FPU_SINGLE=1` (округление арифметики x87 к `float`);
  - 6 новых синтетических CTest-тестов (`vmem_test`, `heap_test`, `d3d8_ps_test`, `bink_test`, `config_test`,
    `camera_aspect_test` — всего 11 тестов в CTest) и 20 юнит-тестов рекомпилятора (`tests/test_recomp.py`);
  - скрипты `tools/test_maps.py` (автоматический прогон карт с проверкой `TRAP`/`TODO`/`GL error`/`ABI` и
    сравнением PNG по MSE/PSNR) и `tools/probe/crash.py` (разбор логов падений Switch).

### Ускорено

- **Куча, Bink, рендер и чтение архивов:**
  - slab-аллокатор 64 КБ в `runtime/heap.c` с возвратом пустых слабов в `vm_free`;
  - потоковое чтение файловых `.bik` в `runtime/hle/bink.c` (без загрузки целого ролика в ОЗУ) и NEON-конверсия
    YUV → RGB на ARM64 (`bink_video.c`, до 3,4× быстрее на macOS arm64);
  - гранулярные флаги состояния (`gl_dirty`, `gen_*`) и расчёт нормальной матрицы на CPU в `d3d8_ff.c`;
  - оптимизирован `overlay.c` (5 `glGetIntegerv` вместо 22, освобождение буфера атласа после заливки, статический
    батч без `malloc` на кадр);
  - нативный быстрый путь `FArchiveFileReader::Serialize` (`game.exe!0x10908610`, `ovr_launch_file_read`,
    сверка `SNX_AR_CHECK=1`).
- **Открытие файлов на Switch:** существование и тип файла берутся из кеша листингов каталогов, размер — одним
  запросом `GetSize`. Раньше каждое открытие существующего файла делало `stat` (пять-шесть запросов к сервисам,
  включая перевод метки времени), а `GetFileSize` — `fstat`.

### Исправлено

- **Подбор монет на бонусных уровнях** (`Beanstalk_bonus*`): скрипт игры при каждом подборе монет и предметов
  здоровья сохраняет конфиг контроллера героя (`SaveConfig`). Движок после этого перечитывает конфиг в умолчания
  всех 51 класса контроллеров, ищет их обходом всех объектов и переписывает `User.ini`, перед записью открывая его
  ради размера. Теперь перечитываются только классы, чьи секции ini изменились (3 из 51), подклассы берутся из
  списка, кеш ini читается без вызовов кода игры, размер только что записанного файла известен без открытия, а
  запись `User.ini` идёт в фоновом потоке. Switch, подборы с паузой 150 мс: 3,7–4,4 мс на монету (с одним пропуском
  перечитывания было 10–17 мс, кадр пропускался на каждой монете). macOS: 2,0 → 0,5 мс.
- **Безопасность парсеров и границ:** проверка усечённых токенов и комментариев в `d3d8_ps.c`, защита от
  переполнений и повреждённых пакетов в `bink.c`/`bink_audio.c`, `d3d8_res.c` (`CopyRects`), `d3d8_dev.c`
  (`SetGammaRamp`/`GetGammaRamp`) и `vmem.c`, а также чтение реестра (`advapi32.c`) без сброса кеша VFS.
- **Меню настроек после смены карты и режим 4:3 на Switch** (`runtime/game/menu.c`, `runtime/hle/overlay.c`,
  `runtime/hle/d3d8_ff.c`, `runtime/overrides_engine.c`, `runtime/overrides_core.c`):
  - сброс кеша классов меню (`g_cls[]`) при каждой `UObject::CollectGarbage` (`rt_gc_epoch`), определение
    `Tab_OptionsGame`/`Tab_OptionsVideo` (включая `Tab_InGameOptionsVideo`) прямо в кеше без задержки и без
    устаревающих указателей — скрытые настройки (`Resolution`/`ColorDepth`/`Renderer`/`btnApplyVideoChanges`) и
    раскладка геймпада больше не слетают после перехода в новую игру;
  - `btnApplyVideoChanges` убрана вместе с правой колонкой `Tab_OptionsVideo`, чтобы случайное нажатие Apply не
    сбрасывало разрешение на `640×480`;
  - оверлей порта (значки Switch, легенда меню, Quick Menu) перенесён в пост-проход `Present` прямо в окно
    (`FBO 0`, квадратные пиксели 1:1 без сжатия и без влияния гаммы игры);
  - `MenuAspect4x3` выключен по умолчанию (у страниц книги игры уже есть кинематографические полосы 12,5 % сверху
    и снизу), а при включении в Quick Menu `FCameraSceneNode::UpdateMatrices` переключается с Hor+ на честную
    4:3-проекцию без сплющивания 3D-книги и пустой области справа.

## 0.1.0 — 2026-11-18

Первая публичная версия исходников. **Shrek 2 для PC запускается и играется на настоящей Nintendo Switch.**
Выпуск содержит только код порта и инструменты; для сборки нужна собственная совместимая копия игры.
Готовые игровые NRO не распространяются.

### Что работает

- **Switch:** NRO через hbmenu в полном режиме памяти, 1280×720 в портативном режиме. Меню, первый уровень,
  катсцены, магазин, зелья, сохранения.
- **Производительность:** 38,0–38,8 кадр/с у точки сохранения в болоте при CPU 1020 МГц с локальным профилем PGO;
  34,2–35,3 кадр/с без PGO. Это замер одной сцены.
- **Звук и видео:** музыка Ogg Vorbis, звуки и диалоги Bink (собственный декодер Bink audio), ролики Bink
  через libavcodec, OpenAL.
- **Управление:** геймпад как джойстик DirectInput (стики, привязки `Joy*` в `User.ini`), крестовина по
  элементам меню, L/R по вкладкам, касания, значки кнопок Switch. Испорченные привязки в `User.ini`
  восстанавливаются при запуске.
- **Локализации:** английская версия и отдельная сборка «Шрек 2» из DLL локализации «Новый Диск».
- **macOS arm64:** меню, болото, звук и ролики; основная среда разработки и проверки.

### Из чего состоит порт

- **Рекомпилятор** (`recomp/`): поиск функций, анализ x86 и x87, генерация C для всех 12 нативных модулей
  игры. Дифф-тесты против Unicorn: в игровых модулях нет необъяснённых расхождений.
- **Рантайм** (`runtime/`): гостевая память (окно 1 ГБ на Switch), кучи, TEB/PEB, потоки, загрузчик и
  DllMain, `setjmp/longjmp`, исключения C++ и SEH гостя, нативные замены горячих функций.
- **HLE Win32 / DirectX:** реализованы все импорты игры — kernel32 с VFS и оверлеем, user32/gdi32, winmm,
  COM (ddraw, dinput8), `IDirect3DDevice8` поверх OpenGL в отдельном потоке рендера, binkw32, vorbisfile, OpenAL.
- **Платформа** (`platform/`, `host/`): SDL2/OpenGL, запуск на macOS и Switch, обработчик падений с
  адресом гостя и трассировкой стека.
- **Инструменты** (`tools/`): сборка, PGO, профилирование, разбор пакетов Unreal, заливка на Switch по FTP,
  проверка состава публикации.

### Известные ограничения

- Полное прохождение, загрузка сохранений и переходы между уровнями ещё не проверены.
- Фризы при первом появлении материалов и при сохранении (кадр сохранения — 0,77–0,79 с на Switch).
- D3D8 реализован не полностью; 2D-интерфейс растянут по ширине в 16:9; визуальной сверки с ПК не было.
- Управление после последних исправлений проверено на macOS, повторная ручная проверка на Switch нужна.
- Профиль PGO не входит в репозиторий: обычная сборка медленнее указанного замера.

Устройство порта, замеры и приоритеты — `AGENTS.md`.
