# Blood `ui` Package (Vendored Runtime Snapshot)

- **Upstream**: `https://github.com/anomalyco/blood` (`pkg/ui`, tag `v0.0.22`)
- **License**: MIT (see `LICENSE` in this directory)
- **Reason**: In Blood `v0.0.22`, external `.Blood` packages are compiled with `-fno-gnu-inline-asm` on Linux ELF (`compiler/emit/native/compile.blood`), which rejects `UI_LINUX_DEP_LIB` (`__asm__(".section .deplibs,...")`) in `linux/ui_linux.h`. Including `ui` as a local workspace member keeps `blood` compilation 100% unmodified and clean on Linux, macOS, and Windows until upstream resolves the ELF external-package flag interaction.
