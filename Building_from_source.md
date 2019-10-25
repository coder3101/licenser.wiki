## Building from source

> C++ toolchain with support for `std::filesystem` and `C++17` is required to build licenser from source

Basic requirements regardless of any operating system is as follow:

- `git`
- `cmake` (version 3.12 or higher)

Before you run any of these commands it is required that you have all those above mentioned software properly installed and in your `PATH`

### Linux or MacOS

- Requirements 

  - `cmake` (build system generator)
  - `make` (any other that you make like such as `ninja`)
  - `git` (to clone the sources)
  - GCC or Clang or Apple Clang

  > If you want to use XCode toolchain. Make sure you use Apple Clang 11.0 or above with MacOS 10.15 Catalina or higher.

- Steps

  - Clone the repository into your preferred directory.

    - ```bash
      git clone https://github.com/coder3101/licenser.git
      ```

  - Clone the dependencies, We have dependencies as git submodules.

    - ```bash
      git submodule update --init --recursive
      ```

  - Generate the build system files. You can use any generator you want, we will use `make`. Also note that we will be making a `Release` build and with Unit tests Disabled. In case you want to build test binaries pass `-DENABLE_TEST=on` to `cmake` command below.

    - ```bash
      cd licenser
      mkdir build
      cd build
      cmake .. -G "Unix Makefiles" -DENABLE_TESTS=off
      ```

    - Now let's build it using our build-tool of choice, in this case `make`

    - ```bash
      make
      ```

    - If everything went fine. You will get `./build/licenser` and it is ready to be used. Congratulations.

### Windows

On windows we will use latest `MSVC` as our compiler.

> Visual Studio 2017or higher is required

- Get the sources and its dependencies

  - ```bash
    git clone https://github.com/coder3101/licenser.git
    ```

  - ```bash
    git submodule update --init --recursive
    ```

- Let's use CMake to Generate the Build-files for Visual Studio tool-chain.

  - ```bash
    cd licenser
    cmake -G "Visual Studio 17" -DENABLE_TESTS=Off .
    cmake --build . --config Release
    ```

  - The Last command in the above file can be replaced with direct `msbuild` if you have it.

  - ```powershell
    msbuild licenser.sln
    ```

- Locate the executable somewhere inside Release Directory.

