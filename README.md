# C++ Action Workflows

[![CMake](https://github.com/aregtech/cpp-action-workflows/actions/workflows/cmake.yml/badge.svg?branch=main)](https://github.com/aregtech/cpp-action-workflows/actions/workflows/cmake.yml)
[![MSBuild](https://github.com/aregtech/cpp-action-workflows/actions/workflows/msbuild.yml/badge.svg?branch=main)](https://github.com/aregtech/cpp-action-workflows/actions/workflows/msbuild.yml)
[![Cygwin](https://github.com/aregtech/cpp-action-workflows/actions/workflows/cygwin.yml/badge.svg?branch=main)](https://github.com/aregtech/cpp-action-workflows/actions/workflows/cygwin.yml)

A playground of **GitHub Actions workflows** that build a real C++ project on Linux, macOS and Windows, with CMake, MSBuild and Cygwin.

---

## Table of Contents

- [Introduction](#introduction)
- [What Is Inside](#what-is-inside)
- [Workflows](#workflows)
- [Build Locally](#build-locally)
- [Demo Applications](#demo-applications)
- [License](#license)

---

## Introduction

While developing [Areg SDK](https://github.com/aregtech/areg-sdk/), I spent a lot of time looking for workflow actions to automate builds and tests. I've seen many examples and experiments, and finally decided to share mine with others. These workflows are not meant to be optimal, but I hope they are a good practice. Let's say, this is a kind of playground.

The project built here is the [areg-sdk-demo](https://github.com/aregtech/areg-sdk-demo) template: an independent project that uses Areg SDK **v2**, builds with **CMake** or with a **Microsoft Visual Studio** solution, generates code from service interface (`.siml`) and state machine (`.fsml`) documents, and has single-process and multi-process applications. So, it has enough complication.

Areg SDK is **not** a Git submodule: each build fetches it.

| Build | How Areg SDK is fetched |
|---|---|
| CMake | `FetchContent` in [CMakeLists.txt](./CMakeLists.txt); an installed Areg SDK package is used first if one is found |
| Visual Studio / MSBuild | the `areg-sdk` project of the solution ([thirdparty/areg-sdk.vcxproj](./thirdparty/areg-sdk.vcxproj)) clones it into `thirdparty/areg-sdk` and builds the framework |

---

## What Is Inside

```text
cpp-action-workflows/
├── .github/workflows/      ← the workflows
├── CMakeLists.txt          ← CMake: fetches Areg SDK, then adds the demos
├── areg-sdk-demo.sln       ← Visual Studio solution
├── msvc_setup.props        ← Visual Studio: where Areg SDK is, where it comes from, output folders
├── conf/msvc/              ← Visual Studio: project settings (a copy of Areg SDK's conf/msvc)
├── thirdparty/
│   ├── areg-sdk.vcxproj    ← Visual Studio: clones and builds Areg SDK
│   └── areg-sdk/           ← the clone (created by the build, ignored by Git)
└── demo/                   ← the demo applications
```

---

## Workflows

The workflows are in [.github/workflows](./.github/workflows/). Each runs on a push or a pull request to `main`, and can be started by hand (*Run workflow*). A newer run of the same branch cancels the older one.

| Workflow | Runner | Legs |
|---|---|---|
| [cmake.yml](./.github/workflows/cmake.yml) | Ubuntu, macOS, Windows | GCC and Clang on Linux, Apple Clang on macOS, MSVC and clang-cl on Windows; `shared` and `static` Areg library; with and without logs |
| [msbuild.yml](./.github/workflows/msbuild.yml) | Windows | The Visual Studio solution, `Win32` and `x64`, `Release` and `Debug`, with and without logs |
| [cygwin.yml](./.github/workflows/cygwin.yml) | Windows | Cygwin GCC; `shared` and `static` Areg library; with and without logs |

Techniques worth a look:

- 🧩 **Matrix builds** with one `name` per leg, and `fail-fast: false`, so one failing leg does not hide the others.
- ⚙️ **Compiler selection in one step**: `-T ClangCL` for clang-cl with the Visual Studio generator, `CMAKE_C_COMPILER` / `CMAKE_CXX_COMPILER` for the others.
- 🐧 **Cygwin on a Windows runner** through the reusable [setup-host](https://github.com/aregtech/areg-sdk/tree/master/.github/actions/setup-host) action of Areg SDK. It installs Cygwin without putting it first on `PATH`, so `shell: bash` steps keep running in Git bash, which accepts the CRLF line endings of the scripts that the runner writes.
- 🔒 `permissions: contents: read`, `concurrency` with `cancel-in-progress`, and `timeout-minutes` on every job.

---

## Build Locally

```bash
git clone https://github.com/aregtech/cpp-action-workflows.git
cd cpp-action-workflows
```

**CMake** (needs CMake 3.25+, a C++17 compiler, Git and Java 17+):

```bash
cmake -B ./build
cmake --build ./build -j
```

| Option | Default | Meaning |
|---|---|---|
| `AREG_SDK_GIT_TAG` | `master` | Branch or tag of Areg SDK to fetch, for example `v2.0.0` |
| `AREG_SDK_GIT_REPO` | GitHub `areg-sdk` | Repository to fetch from |
| `FETCHCONTENT_SOURCE_DIR_AREG` | — | Use a local Areg SDK tree, no download |
| `AREG_LIB_TYPE` | `shared` | `shared` or `static` `areg` library |
| `AREG_LOGGING` | `ON` | Compile with logging |

The binaries are written to `build/bin` (`build/bin/<Config>` with a multi-configuration generator such as Visual Studio).

**Visual Studio / MSBuild** (needs Visual Studio 2019+ with the C++ desktop workload, Git and Java 17+; the **MFC** component for `20_winchat`): open `areg-sdk-demo.sln` and build, or from a *Developer Command Prompt*:

```powershell
msbuild /m /p:Configuration=Release /p:Platform=x64 areg-sdk-demo.sln
```

| Property in `msvc_setup.props` | Default | Meaning |
|---|---|---|
| `AregSdkGitUrl` | `https://github.com/aregtech/areg-sdk.git` | Repository to clone; a local path works too |
| `AregSdkGitTag` | `master` | Branch or tag to clone |
| `AregSdkUpdate` | `0` | `1` pulls the latest commits into the existing clone |
| `AregLogs` | `1` | `0` compiles without logging |

The binaries are written to `product\build\windows-<toolset>-<arch>-<config>\bin`. To switch to another Areg SDK branch or tag, change `AregSdkGitTag` and delete `thirdparty\areg-sdk`: the next build clones it again.

More details about both builds are in the [areg-sdk-demo README](https://github.com/aregtech/areg-sdk-demo#readme).

---

## Demo Applications

The demos in [demo](./demo/) are adapted from the [Areg SDK examples](https://github.com/aregtech/areg-sdk/tree/master/examples). The ones marked 🚀 run in several processes and need the **Multi-Target Router** `mtrouter`, which is built together with them.

| Demo | Type | Shows |
|---|---|---|
| [01_minimalrpc](./demo/01_minimalrpc/) | 🧵 Multithreading | Minimal thread-to-thread RPC with auto-discovery |
| [02_minimalipc](./demo/02_minimalipc/) | 🚀 Multiprocessing | Minimal inter-process communication via `mtrouter` |
| [03_helloservice](./demo/03_helloservice/) | 🚀 Multiprocessing | One service in one thread, two threads or two processes |
| [07_logging](./demo/07_logging/) | 🧵 Multithreading | Method call tracing and message logging |
| [08_timer](./demo/08_timer/) | 🧵 Multithreading | One-shot, periodic and continuous timers |
| [13_locsvc](./demo/13_locsvc/) | 🧵 Multithreading | A local service provider and consumer in one process |
| [15_pubsvc](./demo/15_pubsvc/) | 🚀 Multiprocessing | A public service provider and consumer in separate processes |
| [19_pubfsm](./demo/19_pubfsm/) | 🚀 Multiprocessing | A generated finite state machine controlling a public service |
| [20_winchat](./demo/20_winchat/) | 🚀 Multiprocessing | A Windows MFC chat with fault-tolerant public services |
| [22_pubwatchdog](./demo/22_pubwatchdog/) | 🚀 Multiprocessing | The watchdog restarting a stuck service thread |
| [24_pubunblock](./demo/24_pubunblock/) | 🚀 Multiprocessing | Manually unblocking requests to answer them later |
| [26_pubsubmix](./demo/26_pubsubmix/) | 🚀 Multiprocessing | Publish / subscribe mixed across threads and processes |
| [28_stlsync](./demo/28_stlsync/) | 🧵 Multithreading | Areg synchronization events with STL threads |

---

## License

The files and sources in this repository are provided under the [MIT License](./LICENSE). They are offered without any warranty or restriction, allowing you the freedom to use them in any kind of project.
