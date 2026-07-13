# AGENTS.md

## Cursor Cloud specific instructions

CasparCG Server (C++ broadcast playout). CMake root is **`src/`**. See `BUILDING.md` for the
standard flow; the notes below are the non-obvious caveats for building and running here.

- **Dependencies:** `sudo ./tools/linux/install-dependencies`, plus `libicu-dev libjpeg-dev
  libncurses-dev` (not covered by that script but needed to link).
- **HTML/CEF is egress-blocked.** The CEF package comes from the CasparCG launchpad PPA, which is
  unreachable here (connection reset). Build with **`-DENABLE_HTML=OFF`** to skip it.
- **Link workaround (Ubuntu 24.04):** the final `casparcg` executable fails to link because
  `libcaca` (pulled in by FFmpeg's `libavdevice`) has unresolved `ncursesw` symbols that the default
  link order does not satisfy. Fix by appending ncursesw at the end of the link line:
  **`-DCMAKE_CXX_STANDARD_LIBRARIES=-lncursesw`** (requires `libncurses-dev`). Also force GCC
  (`-DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++`); default `cc`/`c++` are clang-18.
  Full configure:
  ```
  cmake ../src -GNinja -DCMAKE_BUILD_TYPE=Release -DENABLE_HTML=OFF \
    -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ \
    -DCMAKE_CXX_STANDARD_LIBRARIES=-lncursesw
  cmake --build . && cmake --install . --prefix staging
  ```
- **It DOES run headless.** Despite the README's "OpenGL 4.5 GPU required" note, this VM provides
  **Mesa 25.2.8 software OpenGL 4.5** and a **virtual X display at `DISPLAY=:1`**, so the server
  starts and the `<screen />` consumer opens a real output window. Run:
  `cd build/staging && LD_LIBRARY_PATH=lib ./bin/casparcg casparcg.config`.
- **Control:** AMCP over TCP **5250**. E.g. `VERSION`, `INFO`, and playout like
  `PLAY 1-10 #FF0000FF` (commands are `\r\n`-terminated). The `system-audio` consumer logs a fatal
  stack trace on startup (no audio device) but the server continues and channels play out fine.
