# shadPS4 as the CPU-side iteration gate

Measured on ACNHRecomp (Animal Crossing: New Horizons 3.0.3 on PS4) on 2026-11-20, with
shadPS4 0.12.0 (ShadPs4Plus, rev `e43c7de5`). The method is generic: build the PS4 `eboot.bin`,
run it on the development PC, and let shadPS4 execute the guest x86-64 code with HLE system
libraries. A crash becomes a 15-second run instead of an upload, uninstall, install and launch.

Use this for the CPU half of a port: recompiler output, HLE/svc behaviour, threads, memory,
loader, file system, NVN object construction. It cannot prove the GPU half; see the table below.

## What it buys

- The guest is the **real PS4 eboot**: same clang, same `-march=btver2`, same kit runtime. This is
  not a PC build with the PS4 path compiled out.
- The fault is deterministic: the same guest RIP and the same bad address on every run.
- PS4 and host are both x86-64, so gdb sees the guest registers and memory at the fault. A crash
  can be placed in the generated function and inspected without console logs.
- The whole loop — edit, incremental build, run to the fault — fits in a minute or two.

## What it cannot validate

| Area | shadPS4 | Console |
|---|---|---|
| recompiled CPU code, HLE, svc, loader, FS | yes, this is the point | yes |
| NVN object construction / init calls | reaches device init, screen target, window textures | yes |
| Vulkan / RADV / GNM | **no** | yes |
| swapchain / VideoOut / presentation | **no** | yes |
| thread affinity and priorities | host scheduler, not the PS4's | yes |
| timing and frame pacing | host CPU, not Jaguar | yes |
| memory budget / fragmentation at 5 GB | host RAM | yes |
| Jaguar instruction behaviour | host CPU; still build `-march=btver2` | yes |

Observed on shadPS4 0.12.0 with ACNH:

```
nvn: nvnBootstrapLoader(nvnDeviceInitialize)
nvn: API 55.15
nvn: screen target 1920x1080 f1 fmt25
nvn: WindowAcquireTexture #1
nvn: window ...: 3 textures ... present interval 2
```

That is the CPU-side NVN graph working. There is still no GPU: `vkEnumeratePhysicalDevices`
returns `-3` and `libSceGnmDriver.sprx` is absent, so nothing draws. Do not read "NVN init
completed" as "the port renders".

With the guest-read fix in place (last section) the same run goes further, through
`nvnProgramInitialize` and `nvnProgramSetShadersExt` and the program's shader hashes, then dies on
an indirect branch about 5 s later:

```
[Debug] <Critical> signals.cpp:86 SignalHandler: Unreachable code!
Unhandled access violation in thread 'GAME_MainThread' at code address 0x1101b276: Read from address 0x1101b276
```

shadPS4 loads the eboot at `0x800000000`, so `0x1101b276` is the low 32 bits of a text pointer near
`0x81101b276`: a native function pointer that lost its upper half somewhere. shadPS4 cannot say
whether its own HLE dropped the bits or the port did; a run under gdb did not reproduce the fault
inside 140 s, and the console is the discriminator. Record the guest fault address before changing
anything.

## The loop

Keep the emulator tree and the console tree separate. The emulator's `/data` is
`$XDG_DATA_HOME/shadPS4/data`; point the guest's game directory there at the real game files with
symlinks. Never write console `/data` from the host tree.

```bash
EMU=/dev/shm/acnh25-emu          # emulator XDG tree
GAME=/tmp/acnh-gen               # generated game tree
BUILD=/tmp/acnh-ps4-build        # CMake/Ninja build tree (tmpfs)
SHAD=/path/to/shadps4

# per iteration: code only, no pkg
ACNH_VERSION=00.26 ACNH_GAME_DIR="$GAME" BUILD_DIR="$BUILD" JOBS=8 \
    ./ACNHRecomp/ps4/build.sh

# run to the fault (NO_BUILD=1 reuses the eboot)
NO_BUILD=1 ACNH_EMU_SECS=30 ./ACNHRecomp/ps4/emu-run.sh
```

The run command underneath is:

```bash
ulimit -c 0
XDG_DATA_HOME="$EMU/data" XDG_CONFIG_HOME="$EMU/config" NX_HEADLESS=1 \
timeout 30 "$SHAD" --config-clean --config-global -g "$BUILD/acnh_eboot_eboot/eboot.bin"
```

- `--config-clean --config-global` keeps a per-tree config; otherwise shadPS4 reuses a stale one.
- `timeout` is the test window, not a crash detector. Exit `124` means the guest was still running.
- A guest fault is reported by shadPS4, then it raises `SIGTRAP`; the process exits `133`.
- `ulimit -c 0` avoids a multi-GB host core for a guest fault.
- `NX_HEADLESS=1` is the port's switch; emulator runs inherit **no other host environment**, so
  env-gated debug paths are inert there. Use runtime detection, not `getenv`, for anything that
  must also be active under shadPS4.

### The build tree needs real space

A configure on 2026-11-20, with the tmpfs holding the build tree down to ~1.5 GiB free, printed
`-- Generating done` and `-- Build files have been written to: /tmp/acnh-ps4-build` and wrote **no
`build.ninja`**. `cmake_install.cmake` and `CMakeFiles/TargetDirectories.txt` were left at 0 bytes:
the writes were failing with `EDQUOT`, and CMake 4.3.2 does not treat that as an error. `ninja` then
had an empty graph, so the next build was a quiet no-op and the stale `eboot.bin` stayed in place.
The same tree configured and built normally after ~350 MB was freed.

Guard both ends, as `ACNHRecomp/ps4/build.sh` now does: require ~1 GiB free on the build filesystem
before configuring (the 350 MB eboot link is the peak), and `test -f build.ninja` after. The
signature of a half-generated tree is a 0-byte `cmake_install.cmake` under a "successful"
configure. Do not debug the project's CMake files for this; check `df` first.

### Costs measured on ACNH

| Change | Rebuild | Run to fault |
|---|---:|---:|
| one runtime `.cpp` (loader, heap, kernel) | 30–60 s | ~15 s |
| one generated `code_XXXX.cpp` | 1–2 min | ~15 s |
| `runtime/include/nx/cpu.h` (all ~1,595 generated TUs) | ~23 min | ~15 s |

This decides the instrumentation strategy: put temporary probes in a runtime `.cpp` or in the
single generated TU you are chasing. A header-level store watch (`nx::st`) is the last resort
because it invalidates every generated object.

## Reading a guest fault

```
Unhandled access violation in thread 'Thread11' at code address 0x803b2c744: Read from address 0x28
```

The guest ELF base is `0x800000000`:

```
offset = 0x803b2c744 - 0x800000000 = 0x3b2c744
addr2line -f -C -e "$BUILD/acnh_eboot_eboot/acnh_eboot.oelf" 0x3b2c744
# main_037D8924
```

The same address is in `gen/main/table.cpp` as `{0x37d8924, main_037D8924}`, and the body is in
`gen/main/code_1234.cpp`. A frame pointer is not needed to name the function; the table is.

Under gdb:

- Stop at `SIGSEGV`. `info registers` gives the guest register file; the guest CPU struct is in
  `$rbx`, with `c.x[i]` at `$rbx + 8*i`. `x/32gx $rbx` shows the argument registers.
- Do **not** add `handle SIGTRAP pass`; the default stop is what catches the fault.
- No hardware breakpoints: `hbreak` reports "No hardware breakpoint support in the target".
- `ptrace_scope=1` blocks attaching from a second shell; start the process under gdb.
- There are no stored guest core dumps (`Storage: none`). If gdb cannot stop the fault, instrument
  the guest; a host core will not contain the guest state.

## Instrumentation that paid for itself

- `nx::log`/`stderr` from the port runtime, with the guest LR (`c.x[30]`) so a call can be tied to
  its generated call site.
- Temporary checkpoints in one generated function around the suspect call. In ACNH this proved
  that a factory returned a valid vtable, and that the **next** virtual call zeroed the object's
  first word — something the faulting instruction alone could not show.
- A `nx::call` trace in `runtime/src/loader.cpp` keyed on `c.x[30]`, printing the target, the
  return value and the first qwords of the result.
- A store watch in `nx::st` only when the store site is unknown. Remember the full rebuild cost.

## HLE gaps found (and their consequences)

These are shadPS4 0.12.0 stubs observed during the ACNH bring-up. Treat them as environment
properties, not as bugs to fix by changing the port's console path.

| Call | Observed behaviour | Consequence |
|---|---|---|
| `pthread_mutex_trylock` | returns `0` without taking the lock | dlmalloc's trylock fast path believes it holds the heap; two allocating threads corrupt it and abort. The kit's `ps4_trylock_is_real()` probe (trylock on a mutex this thread holds must fail) falls back to the blocking lock. |
| `sigaction`, `sigaltstack`, `sigemptyset` | stubs | a port cannot install its own `SIGSEGV`/guard-page handler; no mprotect watch without a raw syscall path |
| `pthread_attr_setstack` | stub | direct-stack thread creation is untestable here; the port needs a runtime gate |
| `pthread_equal` | returns `0` | any TLS/thread-identity logic that compares IDs sees "different" |
| `pthread_mutexattr_destroy`, `pthread_detach` | stubs | attribute/detach lifecycle is a no-op |
| `fcntl`, `unlink` | stubs | file-locking and cleanup paths silently do nothing |
| `sceKernelInstallExceptionHandler` | stub | the console's exception handler cannot be exercised |
| AF_UNIX sockets (Discord presence) | traps (`presence_thread` `SIGTRAP`) | disable the feature in the emulator's guest config, e.g. `[discord] enabled = 0` in `$XDG_DATA_HOME/shadPS4/data/<game>/config.ini`; do not change the code for this |
| `libSceGnmDriver.sprx` | absent | no GNM; `vkEnumeratePhysicalDevices` returns `-3` |

The heap probe is the important one: without it the emulator aborts in dlmalloc with "corruption"
after a few allocations, and the abort looks like a port bug. It is an emulator stub.

## Rules

1. If the fault is inside shadPS4 or an HLE stub, do not change the port to appease it. Work
   around it outside the console path, or detect the environment at runtime.
2. Emulator runs get no host environment. An env-gated workaround is inert there; it must be
   runtime-detectable or unconditionally safe.
3. Never claim a port works from shadPS4 alone. The CPU path can be clean while the console still
   fails at GPU/VideoOut. The console run is the only proof of the GPU half.
4. Keep the emulator's `/data` a separate tree of symlinks into the real game files. Do not
   install packages, delete game data, or rewrite console `/data` from the host.
5. Build with the PS4 ISA (`-march=btver2`). A newer host must not hide an illegal instruction.
6. Keep the eboot-only build and the console loop for anything shadPS4 cannot validate:
   `docs/ssd-friendly-iteration.md` and `docs/bring-up-and-iteration.md`.

## Checklist

1. shadPS4 runs the **eboot**, not a PC build; the log shows the port's build tag and data root.
2. Guest `/data` resolves through `$XDG_DATA_HOME/shadPS4/data`, and the game files are symlinks
   to the real tree, not copies.
3. A crash gives a guest `code address`; subtract `0x800000000` and resolve it in the oelf.
4. The fault is reproducible before any code change; keep the run log.
5. Instrument one TU at a time; keep a header change for when the store site is genuinely unknown.
6. After the CPU path is clean, package and verify on the console before calling it working.


## Never pread straight into guest memory

A 250-byte `nn::fs::ReadFile` into a guest buffer zeroed a live vtable 0x40 bytes
*before* the destination. The read itself was correct; the PS4 path called
`prefault()` first, which maps guest memory in 1 MiB chunks. That chunk was live
but its range bookkeeping said "unmapped", so `prefault` remapped it with
`MAP_FIXED` and `memset` the whole MiB, then `pread` wrote the file over the
destination. Everything else in the chunk, including the vtable, became zero.

Kernel `pread` must not write into guest memory. Read into a host buffer and
`memcpy` to the guest address. Do not `prefault()` a guest buffer that can
already hold live objects; map state can be stale when another path mapped the
chunk. The fix lives in `ACNHRecomp/runtime/src/platform_ps4.cpp` `read_at()`.
