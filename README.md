# experimental

A Bazel monorepo for experiments and learning projects that don't belong in
[MoonBase](https://github.com/muchq/MoonBase), in C++, Go, Java and Rust.

| Target | What |
|---|---|
| `//graphics/libs/trill` | Small SDL3 helper library |
| `//graphics/apps/mandelbrot` | Mandelbrot set explorer on SDL3 |
| `//graphics/apps/tubing` | SDL3 graphics demo |
| `//graphics/apps/raylib_example` | Hello-world raylib window |
| `//graphics/apps/sobel_cli` | Sobel edge detection, on the Java Imagine |
| `//graphics/libs/imagine`, `imagine_go` | Image processing in Java and Go |
| `//graphics/libs/tracy_go` | Ray tracer in Go |
| `graphics/libs/scraphics` | Ray tracer in Scala; not built |
| `//ai/libs/ncm`, `//ai/apps/ncm_cli` | Next-concept model training and inference in Rust |
| `//ai/libs/neuro` | Neural networks in Go, with MNIST examples |
| `//chat/...` | Yochat, a Netty chat server |
| `//games/libs/cards_java` | Card games in Java |
| `//games/libs/toyfish` | Toy chess engine in Go |
| `//leet/...` | C++ exercises and a C string splitter |
| `//platform/apis/example_grpc_go` | Sample gRPC service in Go |
| `//platform/libs/resilience4g`, `clock`, `mucks` | Go rate limiting, and what it needs |

```bash
bazel build //...
bazel test //...
bazel run //graphics/apps/mandelbrot
```

## Dependencies

- **Toolchain:** `llvm` from the BCR: a statically linked clang and, on Linux,
  a glibc 2.28 sysroot, so nothing installed on the host is needed or used.
- **SDL3:** the BCR `sdl3` module. Its X11, Wayland and ALSA headers come from
  BCR modules too; SDL loads those libraries at runtime by soname.
- **raylib:** not in the BCR. `//third_party:extensions.bzl` fetches the 5.5
  release and `//third_party:raylib.BUILD` builds it on the BCR `glfw` module,
  as raylib's own CMake does with `USE_EXTERNAL_GLFW=ON`. Nothing links libGL:
  OpenGL 3.3 goes through raylib's bundled glad via `glfwGetProcAddress`.
- **rules_bison patch:** glfw links xkbcommon, whose parser rules_bison
  generates with a helper that calls `getenv` without `<cstdlib>`, which
  LLVM 23's libc++ no longer includes transitively.

- **Go, Rust and Java:** pinned in `go.mod`, `Cargo.toml` and `MODULE.bazel`. After
  changing a Java artifact, run `REPIN=1 bazel run @maven//:pin`.

Machine-specific flags go in `.bazelrc.user`, which is gitignored.
