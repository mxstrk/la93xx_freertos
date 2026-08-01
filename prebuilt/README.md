# Prebuilt M4 firmware — self-hosted VSPA debug (test build)

Convenience build of branch `vspa-selfhosted-debug` (source commit `d9b3810`),
so the `LA9310_SW_CMD_VSPA_DBG` proxy can be tried without setting up the
toolchain. **This branch exists only to carry the binary — do not merge it;
the source branch is `vspa-selfhosted-debug`.**

| File | Size | SHA-256 |
|---|---|---|
| `la9310.bin` | 75356 | `745e2ff4a401be91235b156e07476f7fa3224cb08d3e2a35a90349dbe9215a5b` |
| `la9310.elf` | 704384 | `61765e13776e315f851c863b6c433214323894fb7ecb1dc7abe194ea472d0fd2` |

## How it was built

Ubuntu 24.04 container, Debian's `gcc-arm-none-eabi 13.2.1 20231009`
(`ARMGCC_DIR=/usr`), `LA9310_HOST_SW_UAPI` pointing at a checkout of
`nxp-qoriq/la93xx_host_sw`:

```
./build_release.sh -t sdr -b release -m pcie
```

which resolves to:

```
cmake -DCMAKE_TOOLCHAIN_FILE=./armgcc.cmake -G 'Unix Makefiles' \
      -DLA9310_HOST_SW_UAPI=<host_sw>/uapi -DFILE_NAME=la9310.bin \
      -DSDR_DFE=OFF -DBOARD_LIME_SDR_MICRO=OFF -DBOARD_SEEVE=OFF \
      -DBOARD_SDR=ON -DTURN_ON_STANDALONE_MODE=OFF -DCMAKE_BUILD_TYPE=release .
```

Build is clean (no warnings from `vspa_debug.c` / `sw_cmd_engine.c`; the only
linker warnings are newlib-nano's usual `_read`/`_write`/`_close not
implemented` notes), and `VspaDebugCommand` is present in `la9310.map` as
`.text.VspaDebugCommand`, i.e. it survived garbage collection.

## Read this before flashing

- **Never run on silicon.** It compiles and links; nothing more has been
  verified. Treat it as a starting point, not a release.
- **Target `-t sdr`.** Wrong image for a LimeSDR-Micro board — that one needs
  its own firmware repo (`LimeSDR-Micro_FW`, branch `vspa-selfhosted-debug`).
  For other targets (`nlm`, `sdr_nxp`, `sdr_dfe`, `seeve`) rebuild from source;
  the proxy is compiled into every target's source list.
- **Toolchain differs from NXP's.** NXP builds these images with their own
  `ARMGCC_DIR`; this used the distro cross-compiler. If in doubt, rebuild.
- Have a recovery path (working image + the means to reflash) before replacing
  a firmware that currently boots.
