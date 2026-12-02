# Vendored libxkbcommon — provenance and the CactOS additions

This repository is the CactOS port of **libxkbcommon**: upstream's sources are
carried in place and the CactOS-specific work is a stack of commits on the `cact`
branch.

libxkbcommon is a lever of the **sway** port: wlroots' keyboard handling needs
`xkbcommon >= 1.8.0`.  Like the Mesa, wlroots and pixman ports, libxkbcommon
**keeps upstream's Meson build**, so the port answers Meson's probes for CactOS
instead of replacing the build.

| | |
|---|---|
| Upstream | <https://github.com/xkbcommon/libxkbcommon> |
| Ref | tag `xkbcommon-1.13.2` — commit `d1442aaa6b635551182e83c3b55037f4c118c962` |
| Vendored from | `git clone --depth 1 --branch xkbcommon-1.13.2` (shallow) |
| Branch | `cact` (the vendored tree + the Cact commits) |
| Sync tool | `./sync.sh` (cactsync, rebase onto a newer `xkbcommon-1.13.x` tag) |

## Files CactOS adds

| Path | Role |
|---|---|
| `configure.sh` | Generates the files below and runs `meson setup` with the port's pinned options |
| `cross/x86_64-cact-clang.ini.in` | Cross-file template (a machine file cannot compute the CactLibc path, so `configure.sh` substitutes it) |
| `build-support/cact-ld.in` | Linker wrapper: fixed base `0x30000000`, unversioned soname, `--version-script` dropped, host `-L`/`-lm` dropped |
| `cact/library.ld.in` | Link-script template (the base is substituted by `cact-ld`) |
| `pkg/xkbcommon/manifest` | The `.cpkg` package manifest |

`cross/x86_64-cact-clang.ini`, `build-support/bin/`, `build-meson/`,
`pkg/*/payload/` and `repo/` are build output and ignored.

## Edited upstream files

| File | Change |
|---|---|
| `meson.build` | A CactOS section is appended with the `stage`/`pkg` targets; nothing above it is touched |
| `.gitignore` | Created (upstream ships none) with the CactOS build output |

## Deliberate deviations from upstream

1. **The build system is upstream's.**  Upstream's `meson.build` /
   `meson_options.txt` are kept; the port supplies the environment and a pinned
   option set (X11, Wayland, xkbregistry, tools, docs, completions off).
2. **`host_machine.system` is `linux`.**  The POSIX probes (unistd.h, dirent.h,
   sys/mman.h, the function probes) are the Linux answers.  The host libc stays
   out through `-nostdlibinc` and the explicit `-isystem` path.
3. **`-nostdlibinc`** (the port compile discipline): a header CactLibc lacks is a
   hard error rather than a silent grab of the host's.
4. **Fixed base `0x30000000`.**  The loader maps every image at its link-time
   address (see CactLibc `ldso/ldso.h`); `0x30000000` is the free slab slot after
   pixman's `0x2F000000`.  The wrapper also forces the unversioned soname
   `libxkbcommon.so`.
5. **No symbol versioning.**  `cact-ld` drops upstream's `--version-script`: the
   CactOS loader does none, the public API is already split from internals by
   `gnu_symbol_visibility: hidden`, and dropping it keeps `.gnu.version*` out of
   the image.
6. **The XKB parser is generated on the build machine** by host `bison` (>= 3.6),
   exactly as upstream intends; the lexer is hand-written and the keywords table
   is committed, so no flex/gperf is needed.
7. **Honest link probes.**  Probes and the real link go through `cact-ld` with
   clibc.so passed by path, so a host glibc cannot answer a probe.

No upstream source file is edited; only the build and gitignore gain a section.

## Companion data

libxkbcommon reads its keymap rules from a compiled-in root
(`xkb-config-root`, default `/usr/share/X11/xkb`), supplied on a real system by
**xkeyboard-config**.  That data package is a separate brick — see
`PORTING-x86_64.md`.
