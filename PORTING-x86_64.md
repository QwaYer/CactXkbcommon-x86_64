# План работ: CactXkbcommon x86_64 (порт libxkbcommon — ступень к sway)

Форк upstream `libxkbcommon`. Нужен wlroots'у: обработка клавиатуры требует
`xkbcommon >= 1.8.0`. Второй кирпич Фазы A (после pixman) из
`CactWlroots-x86_64/PORTING-x86_64.md`.

## Решения

1. **Версия — `xkbcommon-1.13.2`** (последний выпущенный тег; на хосте стоит он
   же). wlroots требует ≥1.8.
2. **Сборку оставляем апстримной** (meson), как в портах Mesa/wlroots/pixman.
3. **Только ядро библиотеки.** X11/Wayland/xkbregistry тянут зависимости,
   которых у CactOS нет (`xcb`, `wayland-client`+`wayland-protocols`, `libxml2`);
   tools/docs/completions — хостовые удобства. Опции:
   `-Denable-{x11,wayland,xkbregistry,tools,docs,bash-completion}=false`.
4. **База `0x30000000`** — свободный слот реестра (`ldso/ldso.h`) сразу за
   пиксмановским `0x2F000000`. Обёртка `cact-ld` принуждает базу и
   `-soname=libxkbcommon.so`.
5. **Версионный скрипт дропается** (обёрткой): у CactOS нет версионирования
   символов, а публичный API и так отделён `gnu_symbol_visibility: hidden`;
   так в образ не попадают секции `.gnu.version*`.
6. **Парсер XKB генерирует bison на хосте** (≥3.6). Лексер рукописный, таблица
   ключевых слов закоммичена — flex/gperf не нужны.

## Что сделано

- **Кросс-конфигурация:** `./configure.sh` проходит (features: tools/wayland/
  x11/docs — false).
- **Сборка:** `build-meson/libxkbcommon.so.0.13.2` — ELF64/DYN,
  `SONAME=libxkbcommon.so`, первый LOAD по `0x30000000`, `NEEDED=clibc.so`,
  секций `.gnu.version*` нет.
- **Стейдж:** в `LocalRepoCactOS-x86_64/lib` — `libxkbcommon.so` и
  `include/xkbcommon/{xkbcommon,xkbcommon-compat,xkbcommon-compose,xkbcommon-keysyms,xkbcommon-names}.h`.
- **Пакет:** `repo/libxkbcommon-1.13.2.cpkg` (6 файлов).

## Проверки

- `./configure.sh` — конфигурация без ошибок.
- `ninja -C build-meson libxkbcommon.so.0.13.2` — библиотека (тесты в
  libxkbcommon собираются **безусловно**, поэтому цель указана явно).
- `readelf -h/-d/-l/-S` — ELF64/DYN, SONAME, база `0x30000000`, без
  `.gnu.version*`.
- `ninja -C build-meson stage` / `pkg`.

## Открытые вопросы

- **Данные `xkeyboard-config`.** libxkbcommon читает правила из
  скомпилированного корня (`xkb-config-root`, по умолчанию `/usr/share/X11/xkb`);
  на CactOS данных нет. Это отдельный кирпич — `xkeyboard-config` (пакет данных)
  и решение, куда в образе ставить `/usr/share/X11/xkb`.
- **Тесты строятся безусловно** (нет опции `-Dtests`): собирать нужно явно цель
  `libxkbcommon.so.0.13.2`, а не `ninja` по умолчанию.
- Реестр баз в CactLibc `ldso/ldso.h` не тронут (там WIP пользователя); слот
  `0x30000000` вписать отдельно.
- Стейдж в LocalRepo не коммичен (там WIP пользователя).
