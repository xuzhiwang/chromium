# Agents

## Cursor Cloud specific instructions

This is the Chromium `src/` directory (circa revision 700955, V8 7.9.x era). It is a large C++ browser codebase using GN/Ninja as the build system.

### Python compatibility

This codebase was written for Python 2. The VM uses Python 3.8 (via `update-alternatives`) to avoid incompatibilities with Python 3.10+ (removed `imp` module, `collections.Mapping`, etc.). Several build scripts have been patched for Python 3 `bytes`/`str` issues:

- `build/config/linux/pkg-config.py` - `.decode('utf-8')` on `subprocess.check_output`
- `build/config/posix/sysroot_ld_path.py` - same
- `build/toolchain/gcc_solink_wrapper.py` - decode subprocess pipe output
- `mojo/public/tools/bindings/pylib/mojom/generate/translate.py` - wrap `map()` with `list()`
- `mojo/public/tools/bindings/pylib/mojom/generate/module.py` - `KeyError` -> `AttributeError` in property getter
- `mojo/public/tools/bindings/pylib/mojom/generate/generator.py` - encode str before writing bytes
- `mojo/public/tools/bindings/mojom_bindings_generator.py` - encode str for hashlib, decode file contents
- `mojo/public/tools/bindings/generators/mojom_cpp_generator.py` - `list()` for `map` objects, None-safe sort

### Directory layout

- `depot_tools` is at `/home/ubuntu/depot_tools` and is on PATH via `~/.bashrc`
- gclient config is at `/home/ubuntu/chromium/.gclient` (with `/workspace` symlinked as `src`)
- Chromium's clang is at `third_party/llvm-build/Release+Asserts/bin/`
- The bundled `libstdc++.so.6` was replaced with the system version to fix GLIBCXX_3.4.30 linker errors

### Build configuration

Default build args (in `out/Default/args.gn`):
```
is_debug=true
is_component_build=true
symbol_level=0
enable_nacl=false
use_jumbo_build=true
blink_symbol_level=0
treat_warnings_as_errors=false
```

### Key commands

- Generate build: `gn gen out/Default` (args are already set)
- Build a target: `autoninja -C out/Default <target>` (e.g. `base_unittests`, `url_unittests`)
- Run tests: `./out/Default/<test_binary>` with optional `--gtest_filter`
- Lint (header deps): `gn check out/Default //<component>`
- Format: `clang-format --style=file <file>`

### Known issues

- `gclient sync` requires excluding `src/third_party/devtools-node-modules` (repo no longer exists on the mirror). This is configured in `/home/ubuntu/chromium/.gclient` via `custom_deps`.
- `gclient runhooks` partially fails on `clang-format` download due to old CIPD/vpython dependencies. System `clang-format` is used as fallback.
- The `vpython` binary is a symlink to `vpython3` in depot_tools.
- `checkdeps.py` in `buildtools/` is Python 2 only and does not run. Use `gn check` instead.
