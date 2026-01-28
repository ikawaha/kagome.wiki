> [!IMPORTANT]
> This article is intended for users who want to *experiment with Kagome from Python*, not for production packaging. But feel free to edit or extend it as needed.

# Simple usage of `kagome` as C library from Python

[Kagome](https://github.com/ikawaha/kagome) can be compiled as a C shared library and used from Python via [FFI](https://en.wikipedia.org/wiki/Foreign_function_interface) (Foreign Function Interface).

In this article, we provide 2 files to ease setting up Kagome for Python (`libkagome`) and run via FFI.

* [For Docker users](#for-docker-users): A `Dockerfile` to create a Docker image with all necessary dependencies installed.
* [For non-Docker users](#for-non-docker-users): A shell script `setup_kagome_for_python.sh` to build Kagome as a C shared library and set up the Python FFI bindings.

> [!NOTE]
> These files are for convenience and are heavily based on the example in the [_examples/clib/](https://github.com/ikawaha/kagome/tree/v2/_examples/clib) directory of Kagome.
>
> For more details, please refer to them.

## For Docker Users

Save the following "`Dockerfile`" to an empty directory and build/run it with Docker.
The image builds Kagome as a C shared library and runs a small Python smoke test during the build process.

```bash
docker build -t kagome-python .
docker run --rm kagome-python
```

Once built, to swap the `main.py` file (entry point) and run your own script, mount the project directory to `/app/python/` as below:

```bash
docker run --rm -v .:/app/python kagome-python
```

### `Dockerfile`

```Dockerfile
# Fail-fast policy: always fetch the latest Kagome v2 source and image.
# Specify (fix) the version as needed for your use case.
#
# Last tested with:
#   Kagome v2 commit 9648d9b (2025-01-25)
#   GOLANG_VER=1.25.6
#   PYTHON_VER=3.14.2
ARG KAGOME_RAW_URL=https://raw.githubusercontent.com/ikawaha/kagome/refs/heads/v2
ARG GOLANG_VER=latest
ARG PYTHON_VER=latest

# -------------------------------------------------------------------------
# 1st stage: Build C archive and header file with Go
# -------------------------------------------------------------------------
FROM golang:${GOLANG_VER} AS go-build

ARG KAGOME_RAW_URL
ENV KAGOME_RAW_URL=${KAGOME_RAW_URL}

WORKDIR /app

# Initialize Go module and fetch dependencies
RUN \
    mkdir -p /app/go && \
    go mod init kagome/ffi/python_example && \
    go get github.com/ikawaha/kagome-dict/ipa && \
    go get github.com/ikawaha/kagome/v2 && \
    wget "${KAGOME_RAW_URL}/_examples/clib/go/main.go" -O /app/go/main.go && \
    wget "${KAGOME_RAW_URL}/_examples/clib/go/main_test.go" -O /app/go/main_test.go

# Download Go wrapper code and run unit tests
#
# The wrapper code provides functions to convert Kagome's Go types/structs
# to C types/structs, and implements memory management (init/free) functions
# for C consumers.
RUN \
    go mod tidy && \
    go test -race ./...

# Build the C archive (.a) and header (.h) files with the Go compiler
#
# ".a" is a static library archive containing all necessary code to execute
#   Kagome functions from C.
# ".h" is a header file for calling archive functions from C. Some what
#   like a table of contents.
RUN \
    mkdir -p /app/bin && \
    go build -buildmode=c-archive -o /app/bin/libkagome.a /app/go/main.go

# -------------------------------------------------------------------------
# 2nd stage: Build C shared library with C compiler
# -------------------------------------------------------------------------
FROM python:${PYTHON_VER} AS c-build

ARG KAGOME_RAW_URL
ENV KAGOME_RAW_URL=${KAGOME_RAW_URL}

# Copy C archive and header built in Go stage
COPY --from=go-build /app/bin/libkagome.a /app/bin/libkagome.a
COPY --from=go-build /app/bin/libkagome.h /app/bin/libkagome.h

# Download C wrapper code
#
# This C code exports only the necessary functions from the Go-built C archive
# as public symbols. (If you build a C shared library directly from Go, too
# many symbols are exported.)
# The wrapper ensures only the intended API is exposed.
RUN \
    mkdir -p /app/c_wrapper && \
    wget "${KAGOME_RAW_URL}/_examples/clib/c_wrapper/kagome_wrapper.c" -O /app/c_wrapper/kagome_wrapper.c && \
    wget "${KAGOME_RAW_URL}/_examples/clib/c_wrapper/kagome_wrapper.h" -O /app/c_wrapper/kagome_wrapper.h

# Build the C wrapper as a C shared library (.so) with the C compiler
#
# The .a and .h files are linked with the system C standard libraries for the
# Python environment, resulting in a highly compatible shared library.
# Here, `cc` is a symlink to `gcc`. The resulting file must be placed in the
# `bin/` directory one level above `libkagome.py`.
#
# Option descriptions:
# - `-fPIC`: Generate position-independent code for shared libraries
# - `-fvisibility=hidden`: Prevent unintended symbol exports
# - `-shared`: Produce a shared library
RUN \
    cc -fPIC \
    -fvisibility=hidden \
    -shared \
    /app/c_wrapper/kagome_wrapper.c /app/bin/libkagome.a \
    -o /app/bin/libkagome.so

# Download Python wrapper code (libkagome module)
#
# This Python code wraps the C shared library functions, converting C
# types/structs to Python classes/lists.
# Do NOT place .a, .h, .so files in the same directory as the Python code;
# use a separate directory and set PYTHONPATH, or place with main.py.
ENV PYTHONPATH=/app/lib
RUN \
    mkdir -p /app/lib && \
    wget "${KAGOME_RAW_URL}/_examples/clib/python3/libkagome.py" -O /app/lib/libkagome.py

# -------------------------------------------------------------------------
# Main stage: Run Python script
# -------------------------------------------------------------------------
FROM c-build AS final

ARG KAGOME_RAW_URL
ENV KAGOME_RAW_URL=${KAGOME_RAW_URL}

# Download and run the sample Python script using the libkagome module
RUN \
    mkdir -p /app/python && \
    wget "${KAGOME_RAW_URL}/_examples/clib/python3/main.py" -O /app/python/main.py && \

    # Run a quick test
    python /app/python/main.py

# By replacing/mounting this directory (/app/python), you can use kagome in any project
WORKDIR /app/python

CMD ["python", "main.py"]
```

## For Non-Docker Users

Save the following `bash` script in the working directory as "`setup_kagome_for_python.sh`", make it executable, and run it from your terminal.

```bash
chmod +x setup_kagome_for_python.sh
./setup_kagome_for_python.sh build
```

> [!IMPORTANT]
> On Windows, run this script from Git Bash or a similar Unix-like shell.

### `setup_kagome_for_python.sh`

```bash
#!/usr/bin/env bash
# =============================================================================
# Setup script to:
#
#   1) build Go/C artifacts (C archive and shared library) for Kagome
#   2) download Python wrapper and example script
#   3) run a smoke test of the Python example
#
# Basic usage:
#   ./setup_kagome_for_python.sh build     # build all components and run smoke test
#   ./setup_kagome_for_python.sh clean     # remove build artifacts
#   ./setup_kagome_for_python.sh clean_all # remove all files/dirs except this script
#   ./setup_kagome_for_python.sh help      # show help message
#
#   Once built, `main.py` and `libkagome.py` will be available in the `src` directory.
#   You can run the example script with:
#     $ python3 src/main.py
#
# Basic requirements:
#
#   * Permissions to execute this script (chmod +x setup_kagome_for_python.sh)
#   * bash shell
#   * Go 1.16+
#   * Python 3.6+
#   * C compiler (clang/gcc) installed and available in PATH
#   * curl command-line tool
#
# For Windows, use one of the following environments:
#
#   * Git for Windows（Git Bash）
#   * Or for advanced users: MSYS2/MinGW/WSL
#
#   Note: This script won't run on Windows Command Prompt or PowerShell.
# =============================================================================
set -euo pipefail

# -----------------------------------------------------------------------------
# Command help
# -----------------------------------------------------------------------------
help() {
    cat <<EOF
Usage: $(basename "$0") [COMMAND]

Commands:
    build       Clean, build Go/C/Python artifacts, and run smoke test
    clean       Remove build artifacts (leave minimal files to run Python example)
    clean_all   Remove all files/dirs except this script
    help        Show this help message

If no command is given, this help is shown.
EOF
}

# -----------------------------------------------------------------------------
# Constants
# -----------------------------------------------------------------------------
KAGOME_RAW_URL="https://raw.githubusercontent.com/ikawaha/kagome/refs/heads/v2"
GO_DIR="go"
BIN_DIR="bin"
C_WRAPPER_DIR="c_wrapper"
SRC_DIR="src"

# -----------------------------------------------------------------------------
# Clean up build artifacts (leave minimal files to run Python example)
# -----------------------------------------------------------------------------
# The shared library is kept so that Python users can continue running main.py
# without rebuilding Go/C artifacts.
clean() {
    echo "[clean] Removing build artifacts..."
    # Cleanup Go artifacts
    rm -rf "$GO_DIR"
    rm -f "go.mod" "go.sum"
    # Cleanup C wrapper artifacts
    rm -rf "$C_WRAPPER_DIR"
    rm -f "$BIN_DIR"/*.a "$BIN_DIR"/*.h
    # Optionally, remove empty dirs if needed
    find "$GO_DIR" "$C_WRAPPER_DIR" "$BIN_DIR" -type d -empty -delete 2>/dev/null || true
    echo "[clean] Done."
}

# -----------------------------------------------------------------------------
# Remove all the files in the current directory except this script
# -----------------------------------------------------------------------------
clean_all() {
    echo "[clean all] Removing all files and directories except this script..."

    local script_name
    script_name="$(basename -- "$0")"

    # Enable nullglob for safe wildcard expansion (works in bash, zsh)
    shopt -s nullglob 2>/dev/null || setopt null_glob 2>/dev/null || true
    for entry in ./*; do
        # Skip . and .. and the script itself
        [[ "$entry" == "." || "$entry" == ".." ]] && continue
        [ "$(basename -- "$entry")" = "$script_name" ] && continue
        rm -rf -- "$entry"
    done
    for entry in ./.[!.]* ./..?*; do
        # Skip . and .. and the script itself
        [[ "$entry" == "." || "$entry" == ".." ]] && continue
        [ "$(basename -- "$entry")" = "$script_name" ] && continue
        rm -rf -- "$entry"
    done

    echo "[clean all] Done."
}

# -----------------------------------------------------------------------------
# Build C archive and header file with Go Compiler (function)
# -----------------------------------------------------------------------------
build_go() {
    echo "[go] Downloading Go wrapper code..."
    curl -fsSL "${KAGOME_RAW_URL}/_examples/clib/go/main.go" -o "${GO_DIR}/main.go"
    curl -fsSL "${KAGOME_RAW_URL}/_examples/clib/go/main_test.go" -o "${GO_DIR}/main_test.go"

    echo "[go] Initializing Go module and getting dependencies..."
    #pushd "$GO_DIR" > /dev/null
    go mod init kagome/ffi/python_example
    go get github.com/ikawaha/kagome-dict/ipa
    go get github.com/ikawaha/kagome/v2
    go mod tidy
    go clean -testcache
    go test "$GO_DIR"/...
    #popd > /dev/null

    echo "[go] Building C archive and header..."
    go build -buildmode=c-archive -o "${BIN_DIR}/libkagome.a" "${GO_DIR}/main.go"
    test -f "${BIN_DIR}/libkagome.h"
}

# -----------------------------------------------------------------------------
# Build C shared library with C Compiler (function)
# -----------------------------------------------------------------------------
build_c() {
    if command -v clang >/dev/null 2>&1; then
        CC=clang
    elif command -v clang-cl >/dev/null 2>&1; then
        CC=clang-cl
    elif command -v gcc >/dev/null 2>&1; then
        CC=gcc
    else
        echo "C compiler not found (clang/clang-cl/gcc)" >&2
        exit 1
    fi

    echo "[info] Using C compiler: $CC"
    "$CC" --version || true

    echo "[c] Downloading C wrapper code..."
    curl -fsSL "${KAGOME_RAW_URL}/_examples/clib/c_wrapper/kagome_wrapper.c" \
        -o "${C_WRAPPER_DIR}/kagome_wrapper.c"
    curl -fsSL "${KAGOME_RAW_URL}/_examples/clib/c_wrapper/kagome_wrapper.h" \
        -o "${C_WRAPPER_DIR}/kagome_wrapper.h"

    GOOS="$(go env GOOS)"
    echo "[info] GOOS=${GOOS}"

    echo "[c] Building shared library..."
    case "$GOOS" in
        linux)
            cc -fPIC -fvisibility=hidden -shared \
                "${C_WRAPPER_DIR}/kagome_wrapper.c" "${BIN_DIR}/libkagome.a" \
                -o "${BIN_DIR}/libkagome.so"
            LIB_FILE="${BIN_DIR}/libkagome.so"
            ;;
        darwin)
            cc -dynamiclib -fPIC -fvisibility=hidden \
                "${C_WRAPPER_DIR}/kagome_wrapper.c" "${BIN_DIR}/libkagome.a" \
                -o "${BIN_DIR}/libkagome.dylib"
            LIB_FILE="${BIN_DIR}/libkagome.dylib"
            ;;
        windows)
            "$CC" -shared \
                "${C_WRAPPER_DIR}/kagome_wrapper.c" "${BIN_DIR}/libkagome.a" \
                -o "${BIN_DIR}/libkagome.dll"
            LIB_FILE="${BIN_DIR}/libkagome.dll"
            export LIB_FILE
            ;;
        *)
            echo "Unsupported GOOS: ${GOOS}" >&2
            exit 1
            ;;
    esac
}


# -----------------------------------------------------------------------------
# Build all components, download libkagome.py and main.py, and run smoke test
# -----------------------------------------------------------------------------
build() {
    clean_all
    mkdir -p "$GO_DIR" "$BIN_DIR" "$C_WRAPPER_DIR" "$SRC_DIR"

    build_go
    build_c

    echo "[py] Downloading 'libkagome' module (Python wrapper)..."
    curl -fsSL "${KAGOME_RAW_URL}/_examples/clib/python3/libkagome.py" -o "${SRC_DIR}/libkagome.py"

    echo "[py] Downloading Python example script..."
    curl -fsSL "${KAGOME_RAW_URL}/_examples/clib/python3/main.py" -o "${SRC_DIR}/main.py"

    echo "[py] Running smoke test..."
    if python3 "${SRC_DIR}/main.py"; then
        echo "[clean] Removing libkagome.a and libkagome.h after successful smoke test..."
        clean
    else
        echo "[error] Python smoke test failed." >&2
        exit 1
    fi
}


if [[ "${1:-}" == "clean" ]]; then
    clean
    exit $?
fi

if [[ "${1:-}" == "clean_all" || "${1:-}" == "reset" ]]; then
    clean_all
    exit $?
fi

if [[ "${1:-}" == "help" ]]; then
    help
    exit $?
fi

if [[ "${1:-}" == "build" ]]; then
    build
    exit $?
fi

help
exit 1
```
